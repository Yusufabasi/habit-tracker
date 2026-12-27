# ADR 0002 — Habit definition, occurrence and log are separate; schedules are versioned

Status: accepted · Date: 2026-12-27

## Context
A habit is a plan. Each scheduled date is an opportunity. Each user action is a record.
Changing a schedule must not rewrite what the user was asked to do in the past. Deleting a habit
must not erase history.

## Decision
- `Habit` (definition) → `HabitSchedule` (versioned) → `HabitOccurrence` (one per habit per local
  date, unique) → `HabitLog` (one per occurrence, updated in place).
- Schedules have `effective_from` / `effective_until`. Replacing a schedule closes the old version
  the day before the new effective date. Past occurrences keep their `schedule` reference.
- Occurrences snapshot `target_value` and `minimum_value` when generated, so later target edits do
  not change past obligations.
- `DELETE /habits/{id}/` archives the habit. No API hard-deletes habits.
- Completing an occurrence writes the log and the status in one transaction.

## Consequences
- History and analytics survive schedule edits and habit archiving.
- Future pending occurrences are regenerated after a schedule change; tracked ones stay.
- Multiple windows per day are not supported in this increment (unique per date).
