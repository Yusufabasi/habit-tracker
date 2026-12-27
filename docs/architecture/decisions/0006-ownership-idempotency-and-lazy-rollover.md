# ADR 0006 — Ownership scoping, idempotent completion and lazy rollover

Status: accepted · Date: 2026-12-27

## Context
Habit data is personal. Double taps and retries are common on mobile networks. Scheduled jobs
may run late, but analytics must still be correct when a user opens the app.

## Decision
- Every queryset and service entry point scopes data to the authenticated user. Foreign resource
  ids return 404 (not 403) to avoid leaking existence. Automated cross-user tests cover every
  resource.
- Completion endpoints are idempotent by state: one log per occurrence. Repeating the same call
  returns the same state and never creates a duplicate record; a different value corrects the log.
- Overdue pending occurrences are marked `missed` lazily before analytics/recovery reads, and also
  by a scheduled Celery task. `scheduled_date < today` in the user's timezone is overdue.
- API errors use one shape: `{"error": {"status", "message", "fields"?}}`.

## Consequences
- Correct numbers even when Celery beat is not running locally.
- Read endpoints for analytics/recovery can write `missed` statuses (bounded, idempotent update).
