# Findings

## Workspace
- `/home/yusuf/habit-tracker` was empty except `.freebuff`.
- Python 3.14.4, pip 25.1.1, Node 22.24, npm 10.9, Docker 29.1 + Compose 2.40, Bun 1.4.2.
- Local PostgreSQL 18 listens on 5432, but `psql` hung on auth. Docker shows containers from
  other projects (`novelforge-pg`, `wadadia-*`) — do not touch them.
- No `redis-server` binary locally; Celery is configured and eager by default for dev/tests.

## Installed backend packages (in `.venv`)
- Django 6.1.4, djangorestframework 3.18.3, djangorestframework-simplejwt 5.5.1,
  django-cors-headers 4.9.0, drf-spectacular 0.30.0, celery 5.7.0, redis 8.2.1,
  psycopg 3.3.11 (binary), pytest 9.2.0, pytest-django 4.14.0, time-machine 3.6.0.

## Product decisions taken (from section 20 of the design)
1. Direction: **B** — intelligent adaptive habit management system.
2. Audience: **students and young professionals** (A + B).
3. Identity: **calm minimal interface + serious transparent analytics** (A + B).
- Streaks stay available but are secondary and off by default.
- MVP excludes AI coach, social accountability, wearables, Flutter.

## Architecture notes
- Modular monolith under `apps/backend`; Next.js PWA (`apps/web`) comes in the next increment.
- Three independent layers: Habit (definition) → HabitOccurrence (scheduled opportunity) →
  HabitLog (actual action). Schedules are versioned by effective dates.
- Completion is idempotent by design: one log per occurrence; repeated calls update the same log.
- Momentum = 0.50 × last 7 days + 0.30 × previous 7 days + 0.20 × last 30 days, using
  eligible (scheduled) occurrences only; weights are renormalised when a window has no eligible
  occurrences. Excused occurrences are excluded from eligible counts; skipped count as not completed.
- Minimum target counts as a successful occurrence; actual value is kept. Below minimum = partial.
- Reduce-direction habits treat targets as upper limits (smaller is better).
- Recovery needs 2+ consecutive missed occurrences; it proposes changes, and only an explicit
  accept applies them, starting tomorrow. Past records are never rewritten.
- Lazy rollover: analytics/recovery mark past pending occurrences as missed before computing.
