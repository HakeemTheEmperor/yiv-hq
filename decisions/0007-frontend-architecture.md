# 7. Front-end architecture

- **Status:** accepted
- **Date:** 2026-12-30
- **Repo:** yiv-app

## Context

v0's front end is a TypeScript SPA (`decisions/0003`). The specific libraries shape the repo's structure, so they're pinned here.

## Decision

- **Routing:** React Router.
- **API access:** a hand-written, namespaced **client SDK** at `src/sdk` wrapping every endpoint (`yiv.items.create(...)`, `yiv.roadmap.get(year)`, `yiv.auth.login()`, …). It is the single source of HTTP truth — base URL, `credentials: 'include'`, the typed models (from `docs/api-contract.md`), and error parsing (unwrap the `{ error }` envelope into a thrown `YivError`). Components never call `fetch`. Self-contained, extractable to a `yiv-sdk` package later.
- **Server state:** **TanStack Query** (React Query) layered **on top of** the SDK — query/mutation hooks call the SDK functions (`queryFn: () => yiv.roadmap.get(year)`, `mutationFn: yiv.items.move`), and own caching, optimistic updates, and invalidation. The SDK is transport; TanStack Query is state. They don't overlap.
- **Styling:** **CSS Modules** consuming the design tokens as CSS custom properties (`tokens.css`). No Tailwind, no CSS-in-JS — keeps the bespoke editorial look and the type/spacing scale explicit and token-driven.
- **Drag-reorder:** **dnd-kit** (accessible, keyboard support).
- **Dates:** native `input[type=date]`.

## Consequences

- Idiomatic, portfolio-strong stack; theming is free via the token vars; dnd-kit handles reorder a11y.
- Component styles live in `*.module.css` files that reference `var(--token)`; the design reference in `yiv-hq/design/reference/` is the source to port from.
- Data flow is one direction: components → TanStack Query hooks → the `yiv` SDK → the API. `yiv.auth.login()` is the one exception — it's a browser redirect (`window.location`), not a fetch.
- Cache invalidation lives in the mutation hooks (e.g. invalidate `['roadmap', year]` after a move/status/note).
