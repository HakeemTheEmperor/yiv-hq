---
name: yiv-conventions
description: YIV project conventions — the three repos, the stack, the roadmap data model, and the editorial design rules. Use when writing or reviewing code for yiv-app or yiv-server, or any YIV doc/decision.
---

# YIV conventions

YIV is a year-recorder: it logs work (jobs, open-source contributions, projects built) and the roadmap that steers the year, then produces a year-end "wrapped". Full docs live in `yiv-hq`.

## Repos

- `yiv-server` — Go HTTP API, **three layers** (web → service → store → models; `decisions/0009`). Postgres via **pgx, hand-written SQL** (no ORM). Store methods take a `DBTX`; services own transactions and declare narrow consumer-side `Store` interfaces; domain errors map to the `{ error }` envelope. GitHub OAuth; signed-cookie session.
- `yiv-app` — **React + Vite + TypeScript** SPA. A namespaced **`yiv` client SDK** (`src/sdk`) wraps every endpoint; **TanStack Query** hooks on top; **CSS Modules** over the design tokens; **dnd-kit** for reorder; **React Router**. Deployed on a separate host under the same parent domain as the API (`decisions/0008`).
- `yiv-hq` — decisions (`decisions/`), docs (`docs/`), diagrams, design tokens, skills. The source of truth.

## Data model (v0 = roadmap)

`users ──< roadmaps ──< roadmap_items ──< item_updates`, with `themes` classifying items (required, no cascade). Full schema: `yiv-hq/docs/data-model.md`. Key rules:

- One roadmap per user per year. Items have a required `theme_id` (one of 9 seeded themes), a `status` (planned/in_progress/done/dropped, manual), a `target_quarter` (1–4) and optional `target_date`, plus `original_quarter` for the slip.
- A move updates the item **and** inserts a change row in `item_updates` in one transaction; notes are `kind='note'` rows. This timeline is what the wrapped mines.
- IDs are Go `string`; cast `id::text` in selects and `$n::uuid` for id params.
- API contract: `docs/api-contract.md` (camelCase JSON, `{ error: { code, message } }` envelope).
- v1 (**shipped**): a unified `records` table (job/contribution/project, `details` JSONB) + `attachments`, a chronological **journal**, a two-surface shell (Roadmap | Journal) with a **year/edition switcher**, **editions** (live/grace/sealed — service logic over `roadmaps`, no new table), and blob storage (local dev / S3-compatible prod incl. R2, upload through the API with EXIF stripped). Records can link to a roadmap item (`roadmap_item_id`, the "fulfils" link). See `decisions/0010`–`0015` and `build/p-4xx`–`p-6xx`.

## Design rules

Editorial / almanac. Tokens: `yiv-hq/design/tokens.json`.

- Type: Fraunces (display) + Libre Franklin (text). Never a third family.
- One bold colour only: **oxblood** (`accent`). Everything else quiet ink on paper. Full light + dark.
- Signature: the **correction mark** — a slipped item strikes its old target and shows the new in oxblood.
- Status by **shape** (ring progression), never colour alone. Structure from rules and margins, not cards/shadows. Sentence case everywhere.

## Working style

- Record significant choices as an ADR in `yiv-hq/decisions/` (append-only; supersede, don't rewrite).
- Keep `docs/data-model.md`, `diagrams/yiv-schema.drawio`, and `design/tokens.json` in step with reality.
- v2.6 is shipped (roadmap + journal of records + image uploads + editions + GitHub sync: opt-in connect, per-edition "Sync {year}" pulling PRs into the journal + bulk operations: multi-select on both surfaces, bulk delete with confirm + undo, set-status / re-theme for items, re-theme for records + the wrapped: `GET /api/wrapped` aggregates an edition on read into an eight-scene animated year-end reveal with a client-side card export, no schema change — `decisions/0021`, `build/p-9xx` + the brand mark: the framed YIV wordmark and the oxblood framed-"Y" tile across masthead / nameplate / wrapped / favicon / app icon / PWA manifest, no schema change — `decisions/0022`, `build/p-10xx` + deployment: live at `yiv.toluwalase.me` on Cloudflare Pages (SPA) / Render (API) / Neon (Postgres) / S3 (images), GitHub Actions CI + a manual-approval production deploy, no app features or schema change — `decisions/0023`, `docs/DEPLOY.md`, `build/p-11xx`); the CLI (v3) is deferred but designed for.
