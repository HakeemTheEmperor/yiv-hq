# 2. Three-repo structure

- **Status:** accepted
- **Date:** 2026-12-30

## Context

YIV has a front end, a back end, and a growing body of non-code material (decisions, docs, diagrams, design, skills). Mixing them in one repo muddies ownership and makes the history noisy.

## Decision

Three sibling repositories under a `yiv/` parent:

- `yiv-app` — the TypeScript SPA front end.
- `yiv-server` — the Go API back end.
- `yiv-hq` — decisions, docs, diagrams, design reference, skills.

## Consequences

- Each code repo has a clean, single-language history and its own CI later.
- `yiv-hq` is the entry point: it links out to the code repos and holds the shared truth (schema diagram, data-model doc, design tokens).
- Cost: cross-repo changes (e.g. a schema change touching both server and app) span two or three repos. Acceptable at this size; revisit if coordination gets painful (a monorepo is the fallback).

## Alternatives considered

- **Monorepo.** Simpler cross-cutting changes, but heavier tooling and a mixed-language history for a solo v0. Deferred.
