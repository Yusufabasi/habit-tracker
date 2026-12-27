# ADR 0004 — Recovery suggestions are proposals; the user approves every change

Status: accepted · Date: 2026-12-27

## Context
The product should help people resume after interruptions without lowering expectations behind
their back or rewriting history.

## Decision
- An interruption is 2+ consecutive missed occurrences for an active habit.
- The recovery engine stores a `RecoverySuggestion` with evidence (`supporting_data`) and proposed
  future changes (`proposed_changes`: a lighter schedule and/or a smaller restart target).
- Only **accept** applies changes. They take effect from tomorrow in the user's timezone.
- **Accept** never changes past occurrences, logs, or target snapshots of past occurrences.
- **Dismiss** records the decision. The same interruption is not proposed again. A new
  interruption may produce a new suggestion.
- Suggestions expire after 7 days and one proposed suggestion per habit is enforced by a partial
  unique constraint.

## Consequences
- Users stay in control. Analytics show whether accepted adjustments improve consistency.
