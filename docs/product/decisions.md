# Product Decisions

Date: 2026-12-27

## 1. The three decisions

| Question | Decision | Why |
|---|---|---|
| Product direction | **B — intelligent adaptive habit management system** | It gives a clear difference from ordinary trackers without the weight of a full personal-development suite (option C). |
| Target audience | **University students and early-career young professionals (18–30)** | Their routines are recurring and understandable (classes, work, exams), so patterns are visible early. |
| Product identity | **A + B — calm, minimal interface backed by serious, transparent analytics** | The daily screen stays light. The depth appears only when the user opens Insights. |

## 2. Product principles

1. **Consistency over perfection.** One missed day does not reset progress. Momentum and rolling
   consistency show the real trend.
2. **Adaptability over rigidity.** Habits have minimum, standard and stretch targets. Schedules can
   change with effective dates. Rest and pause are first-class states.
3. **Understanding over tracking.** Analytics explain what happened. Suggestions are proposals,
   not automatic changes.

## 3. MVP scope (first release)

| Feature | In MVP | Notes |
|---|---|---|
| Email + password authentication (JWT) | Yes | Access 15 min, refresh 7 days, rotation + blacklist |
| Habits (7 types, build/reduce direction) | Yes | Binary, quantitative, duration, frequency, negative, scheduled, milestone |
| Flexible schedules | Yes | Daily, weekly (chosen days, every N weeks), monthly, custom (every N days) |
| Schedule versioning | Yes | Effective dates; history is never rewritten |
| Three target levels | Yes | Minimum counts as success; actual value is kept |
| Occurrence generation | Yes | Rolling 14-day window, timezone-aware, duplicate-safe |
| Today API + history | Yes | Daily list, complete, partial, skip, excuse, undo |
| Analytics | Yes | Completion rate, 7/30-day consistency, weekday performance, target achievement, recovery stats, abandonment risk |
| Momentum | Yes | Transparent weighted formula (ADR 0003) |
| Recovery suggestions | Yes | Detected after 2+ consecutive misses; accept or dismiss |
| Deterministic insights | Yes | Rule-based observations; no LLM |
| Reflections (journal) | Yes, basic | Text, mood 1–5, energy 1–5, optional habit link |
| Reminders | Yes, CRUD | Delivery via push is Phase 4 |
| Push notifications (FCM) | Later | Needs Celery worker + device tokens |
| AI coach chat / weekly AI review | Later | Phase 5; provider-independent interface |
| Social accountability | Later | No public leaderboards |
| Wearables / voice / widgets | Later | Needs mobile work |
| Flutter app | Later | PWA first |

## 4. Deliberate non-goals for now

- No public leaderboards or competitive scoring.
- No LLM in the request path of core tracking or analytics.
- No automatic target reduction after misses. The user approves every adjustment.
- No "streak reset to zero" as the main progress signal. Streaks are optional and off by default.
- Momentum is a product metric. The app shows the inputs and formula. It is not a psychological test.

## 5. Success metrics

- **Activation:** new users who create at least one habit and log one action in the first day.
- **Day 7 / Day 30 retention.**
- **Habit completion rate:** completed ÷ eligible scheduled occurrences.
- **Successful recovery rate:** interruptions (2+ consecutive misses) followed by a completion
  within 7 days ÷ all interruptions.
- **Median recovery time:** days from the last miss in an interruption to the next completion.
- **Notification effectiveness** and **weekly review engagement** (once those features ship).

## 6. Scope of this increment (backend-first)

This increment delivers the backend MVP and its test suite. A Next.js PWA that consumes this API
is the next increment. The API is designed for that PWA and a later Flutter client.
