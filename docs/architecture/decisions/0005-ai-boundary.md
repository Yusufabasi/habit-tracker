# ADR 0005 — Deterministic logic first; AI is an optional later layer

Status: accepted · Date: 2026-12-27

## Context
LLMs are useful for explanation and conversation, but they must not calculate statistics or
modify habit records. The product must stay useful without any AI provider.

## Decision
- All statistics, eligibility, momentum, recovery detection and recommendations are computed in
  Python/SQL.
- This increment ships a rule-based `insight_engine` that produces `HabitInsight` rows from
  recorded data (observation + recommendation + supporting numbers). No LLM is called.
- Phase 5 adds a provider-independent `AIProvider` interface (chat, insights, weekly review)
  behind `integrations/ai/`. The LLM receives only the minimal computed context. AI output is
  validated before display and never writes habit data. Journal content is sent only with
  explicit user permission.

## Consequences
- No API keys are needed for the MVP. Core features never depend on an external provider.
