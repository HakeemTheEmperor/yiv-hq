# yiv-hq — read me first

This repo is the source of truth for YIV (a year-recorder: roadmap + records + year-end wrapped). The application code lives in sibling repos `yiv-server` (Go API) and `yiv-app` (React/Vite/TS SPA).

If you're picking up the build:

1. Read `skills/yiv-conventions/SKILL.md` — stack, data model, design rules.
2. Read `build/BUILD-ORDER.md` and the `build/p-NNN.md` step files — the total build order. Use the `next-task` skill to start the next unblocked step; `end-phase` to verify a phase. Each step ends with a ready-to-paste commit message.
3. Reference as you build: `docs/data-model.md` (schema + Go structs), `docs/api-contract.md` (exact request/response shapes), `docs/roadmap-module.md` (v0 spec), `docs/design-system.md`, and `design/` (`tokens.json`, plus `reference/` with the compiled `tokens.css`, component CSS, and the roadmap spread HTML — the design in-repo, since the live design artifacts can't be opened here).

Decisions are ADRs in `decisions/` (append-only). Keep `docs/data-model.md`, `diagrams/yiv-schema.drawio`, and `design/` in step with reality. **v2.6 is shipped**: the roadmap module (v0), the record side (v1 — a chronological journal of jobs / contributions / projects with image uploads and editions), **GitHub sync** (v1.5 — opt-in connect, then a per-edition "Sync {year}" that pulls your pull requests into the journal), **bulk operations** (v1.6 — multi-select on both surfaces: bulk delete with confirm + undo, set-status / re-theme for items, re-theme for records), the **wrapped** (v2 — `GET /api/wrapped` aggregates an edition on read into an animated year-end reveal: eight scenes, a stories controller, client-side card export; no schema change), the **brand mark** (v2.5 — the framed YIV wordmark and the oxblood framed-"Y" tile across the masthead, nameplate, wrapped, favicon, app icon, and PWA manifest; no schema change), and **deployment** (v2.6 — deployed at `yiv.toluwalase.me`: SPA on Cloudflare Pages, API on Render, Postgres on Neon, images in S3, gated by GitHub Actions CI + a manual-approval production deploy; `docs/DEPLOY.md`; no app features, no schema change). The CLI (v3) is deferred but designed for.
