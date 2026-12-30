# yiv-hq

The command center for **YIV** — a year-recorder that logs the work you do (jobs, open-source contributions, projects you build) and the roadmap that steers the year, then turns it into a year-end "wrapped".

This repo holds everything that isn't application code: decisions, docs, diagrams, the design reference, and Claude skills. The code lives in two sibling repos.

## The three repos

| Repo | What it is |
|---|---|
| `yiv-app` | Front end — a TypeScript SPA (React + Vite). The editorial roadmap UI. |
| `yiv-server` | Back end — a Go HTTP API. Hand-written SQL on Postgres via pgx, GitHub OAuth. |
| `yiv-hq` (this repo) | Decisions, docs, diagrams, design reference, skills. **Start here.** |

## Layout

- `decisions/` — Architecture Decision Records. Every significant call, with its context and trade-offs.
- `docs/` — product and technical docs: overview, data model, the roadmap-module spec, the wrapped spec, the GitHub-sync plan, the design-system reference.
- `diagrams/` — source diagrams (`yiv-schema.drawio`).
- `design/` — design tokens the app consumes, plus links to the live design system.
- `skills/` — Claude skills that encode YIV's conventions.

## Status

v0 scope is the **roadmap module only** — see `docs/roadmap-module.md`. The record side (jobs / contributions / projects), GitHub auto-sync, image uploads, and the wrapped are designed for but deferred; `docs/overview.md` has the staging.

## Design & mockups (live artifacts)

- Design system: https://claude.ai/artifact/5kGfbM17bDTMtTJM7EajCd
- Roadmap spread, desktop + mobile: https://claude.ai/artifact/3zmPmKukFJ6hzMF98ByTV6
