# 3. Stack: Go API + React/Vite/TS SPA, hand-written SQL via pgx

- **Status:** accepted
- **Date:** 2026-12-30

## Context

v0 must stand up fast, but YIV also doubles as a portfolio piece for Big-Tech / backend roles, so the stack should show real engineering depth, not just velocity.

## Decision

- **Back end:** Go HTTP API. Postgres accessed with **hand-written SQL via `pgx`** — no ORM, no query codegen.
- **Front end:** **TypeScript SPA** on **React + Vite**, consuming the Go API over JSON.
- The two talk JSON; the SPA holds the editorial UI and the design system.

## Consequences

- Demonstrates Go depth (the thing that's rarer and more valued) plus full-stack range.
- `pgx` + hand-written SQL keeps the queries legible and interview-ready; the cost is writing scan code by hand (mitigated by keeping ID columns as `text` via `::text` casts so no UUID-scanning dependency is needed).
- A separate SPA means an API contract to maintain and CORS/session handling across origins — accepted for the portfolio benefit.

## Alternatives considered

- **Unified Next.js (TS everywhere).** Fastest to ship, but a more ordinary CV story and under-uses the Go strength.
- **Server-rendered Go + templ/HTMX.** Least JavaScript and very fast, but fights the animated/editorial ambitions and the eventual wrapped.
- **sqlc / GORM.** sqlc is clean but adds a codegen step; GORM hides the SQL and reads as a weaker backend signal. Hand-written pgx chosen deliberately.
