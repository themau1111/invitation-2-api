# Invitation 2 API — Agent Guide

## Scope

This is the deployed Vercel API for the second wedding invitation: token- and code-based RSVP, guest administration, CSV export, and seating. Its contracts are shared with the frontend in `../invitation-2`, which also owns the Supabase migrations; do not add endpoints or database access until their data ownership, authorization, and abuse controls are defined.

## Read on demand

- `docs/project-overview.md`: repository scope and boundaries.
- `docs/architecture.md`: service boundary and ownership.
- `docs/progress.md`: durable decisions, deployments, and pending work.
- `docs/plan.md`: implementation order and acceptance conditions.
- `docs/api.md`: API conventions, validation, and operations.
- `docs/supabase.md`: only for database work.
- `docs/security.md`: before adding endpoints, mail, secrets, logging, or deployment.

## Rules

1. The browser must never receive privileged credentials.
2. Every public mutation needs schema validation, rate limiting, clear error handling, and an authorization decision.
3. Do not send mail, mutate Supabase, deploy, or import production data without explicit authorization.
4. Keep migrations versioned and RLS as the default boundary for data access.
5. Record durable decisions and completed milestones in `docs/progress.md`.
