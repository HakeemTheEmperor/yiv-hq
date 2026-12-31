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

**v2.6 is shipped**: the **roadmap module** (v0 — see `docs/roadmap-module.md`), the **record side** (v1 — a chronological journal of jobs / contributions / projects with image uploads, editions, and the record→roadmap "fulfils" link), **GitHub sync** (v1.5 — opt-in connect, then a per-edition "Sync {year}" that pulls your merged/open pull requests into the journal; see `docs/github-sync.md`), **bulk operations** (v1.6 — multi-select on the roadmap and journal: bulk delete with a confirm + undo toast, set-status / re-theme for items, re-theme for records; see `docs/bulk-operations.md`), the **wrapped** (v2 — `GET /api/wrapped` aggregates an edition on read into an animated, phone-first year-end reveal: eight scenes, a stories controller, and a client-side card image export, no schema change; see `docs/wrapped-spec.md`), the **brand mark** (v2.5 — the framed YIV wordmark on the masthead / nameplate / wrapped and the oxblood framed-"Y" tile as favicon, app icon, and PWA manifest, no schema change; see `docs/brand.md`), and **deployment** (v2.6 — live at `yiv.toluwalase.me`: SPA on Cloudflare Pages, API on Render, Postgres on Neon, images in S3, gated by GitHub Actions CI + a manual-approval production deploy; see `docs/DEPLOY.md`). The CLI (v3) is next but deferred; `docs/overview.md` has the staging.

## Design & mockups (live artifacts)

- Design system: https://claude.ai/artifact/5kGfbM17bDTMtTJM7EajCd
- Roadmap spread, desktop + mobile: https://claude.ai/artifact/3zmPmKukFJ6hzMF98ByTV6
