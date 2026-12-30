# YIV build order

The **total** build order across `yiv-server` and `yiv-app`, as numbered steps grouped into phases. Each step is a file `build/p-<NNN>.md`. The hundreds digit is the phase: `p-0xx` = phase 0, `p-1xx` = phase 1, and so on.

## Status convention

Every step file carries a `**Status:**` line — one of `todo`, `in-progress`, `done`. That line is the single source of truth for progress. The `next-task` skill advances it; the `end-phase` skill verifies a phase against the real repos.

Each step file also ends with a `## Commit` section — a ready-to-paste commit message outlining what that step does. `next-task` surfaces it when the step finishes.

## Phases & steps

### Phase 0 — Foundations
- `p-001` — Scaffold yiv-server (Go)
- `p-002` — Schema, migrations & seed
- `p-003` — Scaffold yiv-app (React + Vite + TS) + tokens → CSS

### Phase 1 — Backend API
- `p-101` — Domain models + pgx store
- `p-102` — GitHub OAuth + sessions
- `p-103` — HTTP handlers + routes

### Phase 2 — Frontend
- `p-201` — API client + auth flow
- `p-202` — Design-system components (React)
- `p-203` — Roadmap view (read)
- `p-204` — Interactions (add / edit / move / notes / reorder)

### Phase 3 — Ship
- `p-301` — States, responsive, light/dark, run & deploy

## How to use

- **"next task"** → the `next-task` skill (`skills/next-task/`) finds the first step whose dependencies are `done` and starts it.
- **"end phase N"** → the `end-phase` skill (`skills/end-phase/`) checks every step in phase N actually passes its acceptance checks, not just its Status line.

## Progress log

- **2026-12-30 — Phase 0 (Foundations) complete.** Verified against the real
  repos: `yiv-server` `go build`/`go vet` clean and `GET /healthz` → 200
  (p-001); migrations run against Postgres creating all 5 tables + seeding 8
  themes, idempotent on re-run (p-002); `yiv-app` `npm run build` clean,
  `tokens.json` compiles to `tokens.css` with paper background, Fraunces
  `.t-year` heading, and a dark override (p-003). Next: `p-101`.
- **2026-12-30 — Phase 1 (Backend API) complete.** Verified against the real
  repo: `go build`/`go vet` clean; unit tests pass (fake-store `Move` → slip +
  quarter_change, p-101; OAuth callback creates a user, session set/get, tamper
  rejected, logout clears, p-102); integration smoke round-trips
  user→roadmap→item→update grouped by quarter against Postgres (p-101); and a
  live server exercises every API endpoint (p-103) — unauthenticated `/api/*` →
  401, create/list/move(slip+quarter_change)/note/reorder return the documented
  camelCase shapes, bad themeId → 400 validation, missing item → 404 not_found,
  CORS preflight for the app origin. Next: `p-201`.
- **2026-12-30 — Phase 2 (Frontend) complete.** Verified against the real repo:
  `npm run build` (tsc + Vite) clean; the `yiv` SDK covers every API-contract
  endpoint with `YivError` + credentialed fetch (p-201); all six design-system
  components present, token-driven, both theme palettes bundled (p-202); and a
  live run through the Vite dev proxy confirms the flow — unauthenticated
  `/api/me` → 401, `/auth/github/login` → 302 to GitHub, the roadmap renders
  grouped-by-quarter from `/api/roadmap` with the correction mark on a slip
  (p-203), and drag-reorder persists across a refetch (p-204). (No browser tool
  in this environment, so component pixels/drag were verified via build + the
  data-layer behaviours, not screenshots.) Next: `p-301`.
