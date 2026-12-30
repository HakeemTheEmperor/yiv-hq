# 6. Editorial design direction + mini design system

- **Status:** accepted
- **Date:** 2026-12-30
- **Live:** design system https://claude.ai/artifact/5kGfbM17bDTMtTJM7EajCd · tokens mirrored in `design/tokens.json`.

## Context

The app must be visually distinctive — "not generic AI slop or a dashboard." A committed aesthetic decided up front is what prevents the templated look, regardless of build speed.

## Decision

An **editorial / almanac** direction:

- **Type:** a high-contrast display serif (**Fraunces**) for moments — the year, quarter numerals, item titles — against a quiet grotesque (**Libre Franklin**) for everything else.
- **Palette:** warm newsprint paper, warm ink, and a single disciplined accent — **oxblood** (not the terracotta-on-cream AI default). Full **light and dark** themes.
- **Signature motif:** the **editorial correction mark** — a slipped item shows its old target struck through with the new target in oxblood, like a proof mark. This is also how the planned-vs-actual delta reads.
- **Status by shape, not colour alone** (ring progression), for accessibility.
- **Structure from rules and margins**, not cards and shadows. Sharp edges by default.

A **mini design system** (tokens for light+dark, responsive type/spacing, six components, a brand book) is the source of truth; `yiv-app` builds against it.

## Consequences

- One coherent look across every screen; the mockup and system are consistent by construction.
- `design/tokens.json` is the machine-readable mirror the app consumes — keep it in sync with the live artifact.
