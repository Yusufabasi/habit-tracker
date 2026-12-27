# ADR 0001 — Modular monolith with API-first Django backend

Status: accepted · Date: 2026-12-27

## Context
The product is a small-team habit system with relational data, heavy business rules, and two
future clients (web PWA now, Flutter later). Microservices, Kubernetes and event streaming add
cost with no current benefit.

## Decision
- One deployable Django modular monolith with separate domain apps and a `services/` layer.
- REST API is the only contract for clients. Clients never compute streaks, eligibility,
  momentum or completion percentages.
- Django + DRF + PostgreSQL + Redis/Celery; Next.js PWA as the first client.

## Consequences
- One transaction can cover an occurrence and its log.
- Tests can target services directly and the API through HTTP.
- If scale demands it later, a module can be split out along its app boundary.
