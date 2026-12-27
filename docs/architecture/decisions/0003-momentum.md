# ADR 0003 — Momentum is a transparent weighted consistency score

Status: accepted · Date: 2026-12-27

## Context
A streak resets to zero after one miss and hides real progress. Users need a signal that shows
direction (improving or declining) without pretending to be a psychological measure.

## Decision
Momentum uses eligible scheduled occurrences only (excused excluded, pending future excluded;
skipped counts as not completed):

```
score_frac = (0.50 × last_7_rate + 0.30 × previous_7_rate + 0.20 × last_30_rate)
             ÷ sum of weights of windows that have at least one eligible occurrence
score = score_frac × 100   (null when no window has eligible occurrences)
```

- Last 7 days: today − 6 … today.
- Previous 7 days: today − 13 … today − 7.
- Last 30 days: today − 29 … today.
- Windows without eligible occurrences are dropped and remaining weights are renormalised.
- Status: compare last 7 and previous 7 when both have eligible occurrences:
  difference ≤ −10 points → `declining`; ≥ +10 points → `improving`; otherwise `steady`.
  Without both windows: `steady` if a score exists, else `insufficient_data`.
- The API returns the raw rates, counts, weights and an explanation string with the score.

## Consequences
- One missed day lowers momentum slightly; it never resets progress.
- Users can audit the calculation. It is presented as a product metric, not a validated scale.
