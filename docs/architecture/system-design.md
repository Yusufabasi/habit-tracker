# System Design — Adaptive Habit System

Date: 2026-12-27

## 1. Architecture

Modular monolith, API-first. The Django backend owns every rule (scheduling, eligibility,
completion, momentum, recovery, analytics). Clients only display and send user actions.

```text
Client (Next.js PWA, later Flutter)
        │ HTTPS / JSON (JWT)
        ▼
Django REST API  (apps/backend)
  ├── apps/accounts    users, auth, profile preferences
  ├── apps/habits      Habit, HabitCategory, HabitSchedule
  ├── apps/tracking    HabitOccurrence, HabitLog
  ├── apps/analytics   HabitInsight (rule-based observations)
  ├── apps/recovery    RecoverySuggestion
  ├── apps/reflections Reflection
  └── apps/reminders   Reminder
        │
  services/            pure business logic, unit-tested
  ├── habit_scheduler.py   occurrence generation, pause/resume/archive, schedule revision
  ├── completion_service.py completion, partial, skip, excuse, undo
  ├── momentum_calculator.py
  ├── analytics_engine.py
  ├── recovery_engine.py
  ├── insight_engine.py
  └── time_utils.py
        │
  PostgreSQL (SQLite for local tests) + Redis/Celery (async tasks)
```

Why a monolith: one team, one deploy, shared transactions. Celery is used only for scheduled
background work (occurrence generation, missed marking, later reminders). Ordinary writes run in
the request transaction.

## 2. Stack

| Layer | Choice |
|---|---|
| API | Django 6.1 + Django REST Framework 3.18 |
| Auth | SimpleJWT (access 15 min, refresh 7 days, rotation, blacklist) |
| DB | PostgreSQL 16 in Docker; SQLite for local/test runs |
| Queue | Celery + Redis (eager in dev/tests; worker + beat in Compose) |
| Docs | drf-spectacular OpenAPI at `/api/schema/`, Swagger at `/api/docs/` |
| Frontend (next increment) | Next.js + TypeScript, Tailwind CSS, shadcn/ui, TanStack Query, Zustand, Recharts |
| Tests | Pytest + pytest-django (backend), Playwright (frontend, next increment) |

## 3. Data model

```text
User ──1:1── UserProfile
 │
 ├──< Habit ──< HabitSchedule          (versioned by effective_from / effective_until)
 │       │
 │       └──< HabitOccurrence ──1:1── HabitLog
 │
 ├──< Reflection (habit nullable)
 ├──< Reminder ──> Habit
 ├──< HabitInsight (habit nullable)
 └──< RecoverySuggestion ──> Habit
```

Key rules:

- **Habit** = definition (type, direction, targets, status, start/end dates).
  `DELETE /habits/{id}/` archives; it never erases history.
- **HabitSchedule** = a version of the schedule. Changing the schedule closes the old version at
  `new_effective_from - 1` and creates a new row. Past occurrences keep pointing to their version.
- **HabitOccurrence** = one opportunity to act on a local calendar date. Unique
  `(habit, scheduled_date)`. It snapshots `target_value` and `minimum_value` at generation time.
- **HabitLog** = the recorded action for an occurrence (one-to-one). Corrections update the log.
  `actual_value` and `percentage` are computed on the server.
- **Statuses:** `pending`, `completed`, `partial`, `missed`, `skipped`, `excused`.
- All primary keys are UUIDs. Every query for user data is filtered by `user` or `habit__user`.

## 4. Scheduling engine

- Occurrences are generated for a rolling window of 14 days from "today" in the user's timezone.
- A date gets an occurrence when an applicable schedule version matches it:
  - `daily`: every day.
  - `weekly`: `days_of_week` (0 = Monday) and every `interval` weeks, anchored on the week of
    `effective_from`.
  - `monthly`: `day_of_month` (clamps to the last day of shorter months), every `interval` months.
  - `custom`: every `interval` days from `effective_from`.
- Generation is idempotent: `bulk_create(ignore_conflicts=True)` plus the unique constraint.
- `pause`: removes pending occurrences from today onward; no new ones until resume.
- `resume`: active again; generates from today onward.
- `archive`: same cleanup; history stays.
- `replace_schedule(habit, data, effective_from)`: protects completed records on or after the
  effective date by moving the effective date to the next day. Deletes only untracked future
  pending occurrences and regenerates.
- One occurrence per habit per local day. Multiple windows per day are deferred.

## 5. Completion engine

- **Binary habits** (no targets): complete / skip / excuse / undo. No partial values.
- **Numeric build habits** (`standard_target` set, direction `build`): actual ≥ stretch → `stretch`;
  ≥ standard → `full`; ≥ minimum (or standard when no minimum) → `minimum`; below minimum →
  `partial`. Completed or minimum both set status `completed`; below minimum sets `partial`.
- **Reduce habits** (direction `reduce`): targets are upper limits. actual ≤ stretch → `stretch`;
  ≤ standard → `full`; ≤ minimum → `minimum`; above minimum → `partial`.
- `percentage` = actual ÷ standard × 100 (capped at 100) for build; 100 when within the limit for
  reduce, else standard ÷ actual × 100. Rounded to 1 decimal.
- `complete` without `actual_value` records the standard target.
- Repeat calls update the same log (same id). A double tap never creates a second record.
- Every action runs in `transaction.atomic()` with `select_for_update()` on the occurrence.

## 6. Analytics definitions

**Eligible occurrence:** status in `completed`, `partial`, `missed`, `skipped` with the scheduled
date inside the window. `excused` is excluded (rest / illness). `pending` (today or future) is
excluded. Overdue pending occurrences are lazily marked `missed` before analytics run.

- **Completion rate** = completed ÷ eligible (partial does not count as completed).
- **Weekly consistency** = completion rate over the last 7 local days (today − 6 … today).
- **Monthly consistency** = completion rate over the last 30 local days.
- **Momentum** — ADR 0003.
- **Best performing day** = weekday with the highest completion rate (ties: more eligible, then
  earlier weekday in the week).
- **Target achievement** = sum(actual values of logs) ÷ sum(target values of those occurrences).
  Null for binary habits.
- **Interruption** = run of 2 or more consecutive `missed` occurrences for a habit.
  Skipped/excused/completed/partial break a run.
- **Recovery time** = days from the last missed date of an interruption to the next completed
  occurrence. **Recovered** = a completion within 7 days after the interruption.
- **Successful recovery rate** = recovered interruptions ÷ all interruptions.
- **Abandonment risk** — transparent score (0–100), from recent completion rate, momentum trend,
  days since last log, and tail missed run. Level: `< 30` low, `30–59` medium, `≥ 60` high.
  The API returns the contributing factors.

## 7. Recovery engine

1. Before reading, overdue pending occurrences become `missed`.
2. For each active habit, find the trailing run of missed occurrences (the latest non-pending
   occurrences). If it has 2+ misses, the habit is interrupted.
3. A suggestion is created unless one already exists for the same interruption run
   (`supporting_data.run_start`). Every suggestion has `supporting_data` (the evidence) and
   `proposed_changes`.
4. Proposed changes:
   - `schedule`: when the schedule runs on more than 3 days per week, pick the user's best 3
     weekdays by historical completion rate (ties: more completions, then weekday order).
   - `standard_target`: a smaller restart target. Build numeric: distinct minimum, else half of
     the standard (if standard ≥ 2). Reduce numeric: distinct minimum (higher limit), else double
     the standard.
5. **Accept** applies changes starting tomorrow (user's local date): new schedule version,
   updated `standard_target` on the habit, and updated target snapshots on future untracked
   occurrences. **Dismiss** stores the decision. Neither changes any past occurrence or log.
6. Suggestions expire after 7 days. A new interruption can produce a new suggestion.

## 8. Insight engine (non-AI fallback)

Rules over real data only. Each insight states the observation, gives an optional recommendation,
and stores its supporting numbers:

- consistency falling or improving (recent 7 vs previous 7 by ≥ 10 points),
- weekday vs weekend gap of ≥ 25 points (each side needs ≥ 2 eligible occurrences),
- target achievement below 70% with ≥ 5 values recorded,
- 2+ interruptions with a recovery rate below 50%,
- high abandonment risk.

Insights expire after 7 days and are regenerated on demand.

## 9. API (v1)

Auth: `POST /auth/register/`, `POST /auth/login/`, `POST /auth/refresh/`, `POST /auth/logout/`,
`GET|PATCH /auth/me/`, `GET|PATCH /profile/`.
Habits: `GET|POST /habits/`, `GET|PATCH|DELETE /habits/{id}/`, `POST /habits/{id}/pause/`,
`POST /habits/{id}/resume/`, `GET /categories/`.
Tracking: `GET /occurrences/today/`, `GET /occurrences/`, `POST /occurrences/{id}/complete/`,
`.../partial/`, `.../skip/`, `.../excuse/`, `.../undo/`.
Analytics: `GET /analytics/overview/`, `/analytics/habits/{id}/`, `/analytics/consistency/`,
`/analytics/momentum/`, `/analytics/weekly-report/`.
Recovery: `GET /recovery/suggestions/`, `GET /recovery/habits/{id}/`,
`POST /recovery/suggestions/{id}/accept/`, `.../dismiss/`.
Coach (rule-based until Phase 5): `GET /coach/insights/` (`?refresh=true`).
Reflections: `GET|POST /reflections/`, `GET|PATCH|DELETE /reflections/{id}/`.
Reminders: `GET|POST /reminders/`, `GET|PATCH|DELETE /reminders/{id}/`.

Conventions: JWT bearer auth; paginated lists (`page`, `page_size` ≤ 100); UUID ids; errors use
one shape: `{"error": {"status": 400, "message": "...", "fields": {...}}}`; user data is scoped to
the requester and foreign ids return 404. Unimplemented endpoints are not registered.

## 10. Security and privacy

- Passwords hashed by Django (`set_password`, default hasher). JWT refresh rotation + blacklist.
- Every queryset is filtered by the authenticated user. Foreign resources return 404.
- Cross-user access tests cover habits, occurrences, analytics, recovery, reflections, reminders.
- Throttling: anonymous 60/min, users 1000/hour, auth endpoints 10/min (configurable by env).
- HTTPS termination at Caddy in production. Secrets only from env vars.
- No journal content leaves the system in this increment (AI features are not enabled).
- CORS allow-list from env (default `http://localhost:3000`).

## 11. Deployment (target)

Docker Compose: `backend` (Gunicorn), `postgres`, `redis`, `celery-worker`, `celery-beat`, later
`frontend` and `caddy`. Single VPS is enough. CI runs Pytest against PostgreSQL.
