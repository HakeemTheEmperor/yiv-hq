# YIV — overview

## The problem

At the end of a year it's hard to remember everything you did. YIV fixes that by letting you record things *as they happen* and planning the year alongside — so December isn't an archaeology dig.

## What it holds

1. **Records of work** — jobs you work on, open-source projects you contribute to, projects you build.
2. **A roadmap** — the year planned in advance and *edited as it goes*: items move, slip, get done or dropped, and accumulate dated notes.
3. **A year-end "wrapped"** — the whole record turned into something worth looking back on.

## Staging

YIV is built in slices so each is usable on its own.

| Slice | Scope | Status |
|---|---|---|
| **v0** | The **roadmap module**: plan the year by quarter, add/edit/move items, log updates, see slips. | **Shipped** |
| **v1** | The **record side**: a chronological **journal** of jobs / contributions / projects with image uploads, a year/**edition** switcher scoping both surfaces, and the record→roadmap "fulfils" link. | **Shipped** |
| **v1.5** | **GitHub sync**: opt-in connect, then a per-edition "Sync {year}" that pulls your merged/open pull requests into the journal as contribution records. | **Shipped** (`docs/github-sync.md`) |
| **v1.6** | **Bulk operations**: multi-select on the roadmap and journal — bulk delete (confirm + undo toast), set-status / re-theme for items, re-theme for records. | **Shipped** (`docs/bulk-operations.md`) |
| **v2** | The **wrapped**: the animated, live year-end reveal (eight scenes, stories controller, client-side card export), computed from the record + roadmap on read — no schema change. | **Shipped** (`docs/wrapped-spec.md`, `decisions/0021`) |
| **v2.5** | The **brand mark**: the YIV wordmark (Fraunces + oxblood crop-frame) and the app icon / favicon (framed "Y" tile), applied across the masthead, favicon, and the wrapped cover + card — no schema change. | **Shipped** (`docs/brand.md`, `decisions/0022`) |
| **v2.6** | **Deployment**: CI/CD (GitHub Actions) + hosting — Render (API) / Neon (Postgres) / Cloudflare Pages (SPA) / S3, at `yiv.toluwalase.me`. Ops + docs, no app features. | **Shipped** (`docs/deployment.md`, `docs/DEPLOY.md`, `decisions/0023`) |
| v3 | A **CLI** (git × GitHub model): fast terminal capture — `yiv roadmap add`, `yiv journal add`, new editions — against the same API. | Idea, deferred (`docs/future.md`) |

v0–v1.6 ship the *recorder* — the roadmap, the journal, GitHub sync that fills the open-source trail, and the bulk clean-up/re-tag tools over both surfaces. **v2 (the wrapped) is shipped** — `GET /api/wrapped` aggregates an edition on read into the reveal, which runs live year-round as a "so far" preview and graduates into the final wrapped when an edition seals. **v2.5 (the brand mark) is shipped** — the framed YIV wordmark on the masthead / nameplate / wrapped, and the oxblood framed-"Y" tile as favicon, app icon, and PWA manifest (`docs/brand.md`). **v2.6 (deployment) is shipped** — YIV is deployed at `yiv.toluwalase.me` (SPA on Cloudflare Pages, API on Render, Postgres on Neon, images in S3), gated by GitHub Actions CI with a manual-approval production deploy (`docs/deployment.md`, `docs/DEPLOY.md`); v3 (the CLI) remains deferred. Scheduled sync and private contributions remain future work (`docs/github-sync.md`, `docs/future.md`).

## The pieces

- `yiv-server` — Go API (pgx + Postgres, GitHub OAuth).
- `yiv-app` — TypeScript SPA (React + Vite), the editorial UI.
- `yiv-hq` — this repo: decisions, docs, diagrams, design, skills.

See `docs/roadmap-module.md` for the v0 spec, `docs/data-model.md` for the schema, and the `decisions/` folder for the *why* behind each major call.
