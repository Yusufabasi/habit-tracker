# Test Plan

Date: 2026-12-27

## Tools
- **Pytest + pytest-django** for services and API tests (backend).
- **time-machine** freezes the clock to 2026-03-10 09:00 UTC for every test, so dates and timezone
  boundaries are deterministic.
- SQLite in-memory for local/CI-fast tests. The same suite runs on PostgreSQL with `DATABASE_URL`.
- **Playwright** for the Next.js PWA in the next increment (not in this turn).

Run from `apps/backend`:

```bash
pytest                       # full suite
pytest tests/test_momentum.py
```

## Test layers

| Layer | What it proves |
|---|---|
| Model tests | Constraints: unique occurrence per habit/date, target ordering, valid schedules, non-overlapping versions |
| Service unit tests | Scheduling patterns, completion classification, momentum maths, analytics, recovery, insights |
| API tests | Auth lifecycle, validation, status codes, pagination, filters, error shape, idempotency |
| Security tests | Cross-user isolation on every resource; unauthenticated access is rejected |
| Task tests | Celery tasks generate occurrences and mark misses for all users |

## Required scenarios

### Authentication
- Register with email + password; duplicate email rejected; weak password rejected; timezone
  validated; username auto-generated when missing.
- Login returns access + refresh + user. Refresh rotates and blacklists the old token.
- Logout blacklists the refresh token. `/auth/me/` requires a token.
- Auth endpoints are throttled.

### Habits and schedules
- Create all habit types; binary/scheduled habits reject numeric targets; numeric habits require
  a standard target; target ordering validated for build and reduce.
- Weekly schedule needs days; monthly needs a day; interval must be ≥ 1; custom daily schedules
  need an interval above 1 (or are normalised); end must not precede start.
- Invalid timezone → 400. End date before start date → 400.
- Pause removes future pending occurrences; resume regenerates; archive keeps history.
- Schedule edit closes the old version, keeps completed records, replaces only untracked pending
  occurrences. A completed occurrence today pushes the new version to tomorrow.
- Overlapping schedule versions are rejected at model level.

### Scheduling engine
- Daily, weekly, every-2-weeks, monthly (including day 31 clamp), custom every N days.
- Respects start/end dates, pause, archive, effective dates, user timezone.
- Rolling 14-day window; no duplicates when called twice; target snapshot copied.
- Scheduled start/end datetimes are stored in UTC from the user's local time.
- Timezone boundary: a UTC−11 user and a UTC+14 user have different local "today".

### Completion engine
- Binary complete → completed, one log, 100%.
- Numeric build: below minimum → partial; at minimum → completed/minimum; at standard →
  completed/full; at stretch → completed/stretch. Quick complete records standard.
- Numeric reduce: within stretch/standard/minimum completed; above the ceiling → partial.
- Percentage is computed by the server and calculated from snapshots, not client input.
- Repeat complete is idempotent (same log id, one row); new value corrects the same log.
- Skip / excuse / undo transitions; undo deletes the log and returns to pending.
- Negative or non-numeric values rejected; partial rejected for binary habits.
- Completing a missed occurrence late is allowed.
- Transaction atomicity: a log failure leaves occurrence status unchanged.

### Tracking API
- Today endpoint lists only today's occurrences in the user's timezone with summary + momentum.
- Filters on history: habit, status, date range. Pagination works.
- Overdue pending occurrences appear as missed.
- Double-tap complete creates one log.
- Error shape is consistent (`error.status`, `error.message`, `error.fields`).

### Momentum and analytics
- Exact formula check with known counts (3/7, 6/7, 18/30).
- Weight renormalisation when a window is empty; null with no data.
- Excused excluded; skipped counted as not completed; future pending excluded; unscheduled days
  do not lower rates.
- Trend thresholds: −10 points → declining, +10 → improving, else steady.
- Completion rate, 7/30-day consistency, best weekday, target achievement, abandonment risk
  levels and factors.
- Recovery stats: interruptions need 2+ misses; recovery time and 7-day recovery window.
- Overview, per-habit, consistency, momentum and weekly report endpoints.

### Recovery
- No suggestion for one miss, excused breaks, paused habit, archived habit.
- Suggestion after 2+ consecutive misses with evidence and proposed changes.
- Only one open suggestion per habit; dismiss blocks repeat for the same run; new run creates new
  suggestion; accept is idempotent and from tomorrow only; dismiss after accept fails.
- Accept applies lighter schedule and/or restart target; past occurrences, logs and snapshots
  untouched; target snapshots of future pending occurrences updated.
- Suggestions expire; recovery per-habit endpoint; cross-user 404.

### Insights
- Declining/improving consistency rules with exact numbers; weekend gap; target gap; recovery
  difficulty; abandonment risk. Insights store supporting data, expire, and regenerate.
- Coach insights endpoint returns rule-based insights and can refresh.

### Reflections and reminders
- CRUD, own-habit linkage only (foreign habit rejected), mood/energy range validation,
  filters, pagination, cross-user 404.
- Reminders: CRUD, duplicate prevention, own habit only, archived habit rejected.

### Security
- Unauthenticated requests get 401 on all private endpoints.
- User B cannot read, edit, delete or act on user A's habits, occurrences, analytics, recovery
  suggestions, reflections or reminders (404), and cannot link A's habit to a reflection/reminder.
