# Task Plan — Habit Tracker (Adaptive Habit System)

## Goal
Turn the product/technical design into a working, tested first increment: product decisions,
architecture plan, backend MVP (habits, scheduling, tracking, analytics, momentum, recovery,
reflections, reminders) and an automated Pytest suite.

## Current Phase
Phase 4 — Verify (run migrations + full test suite + Django check)

## Phases
### Phase 1 — Brainstorm and decide — Status: complete
- [x] Inspect workspace and toolchain (Python 3.14, Node 22, Docker, PostgreSQL client)
- [x] Settle the three product decisions (direction, audience, identity)
- [x] Define MVP scope and deferrals
- [x] Write product decisions, system design, ADRs, test plan

### Phase 2 — Backend foundation — Status: in_progress
- [x] Project layout, settings, env template, Docker Compose, CI workflow
- [x] Models: accounts, profiles, habits, tracking, analytics, recovery, reflections, reminders
- [x] Migrations + seeded habit categories

### Phase 3 — Services and API — Status: in_progress
- [ ] Scheduling engine, completion engine, momentum, analytics, recovery, insights
- [ ] REST API: auth, habits, tracking, analytics, recovery, reflections, reminders, coach insights

### Phase 4 — Tests and verification — Status: pending
- [ ] Pytest suite for services, API, permissions, idempotency
- [ ] Run migrations, `manage.py check`, and full test suite

### Phase 5 — Next increment (not in this turn) — Status: pending
- [ ] Next.js PWA (Today, Habits, Insights, Journal) + Playwright E2E
- [ ] Celery worker/beat delivery for reminders (FCM), Postgres parity run
- [ ] AI coach provider (Phase 5 of the product roadmap)

## Decisions Made
| Decision | Choice |
|---|---|
| Product direction | B — intelligent adaptive habit management system (focused, not an all-in-one suite) |
| Target audience | University students and early-career young professionals (18–30) |
| Product identity | A + B — calm, minimal interface backed by transparent behavioural analytics |
| Streaks | Secondary and opt-in; consistency + momentum are the primary metrics |
| AI | Not in MVP; deterministic insight engine first, provider interface for Phase 5 |
| Database for local tests | SQLite; PostgreSQL supported via `DATABASE_URL` (Docker Compose) |
| History protection | Schedule versioning with effective dates + soft delete (archive), never rewrite past occurrences |
| Recovery | Suggestions only; applied only after user accepts; future dates only |

## Next Step
Run migrations and the test suite; fix any failures.

## Errors Encountered
| Error | Attempt | Resolution |
|---|---|---|
| `psql` probe hung (auth prompt) | 1 | Do not use local system PostgreSQL; use SQLite for local/dev tests and Postgres via Docker Compose |
