---
name: yiv-conventions
description: YIV project conventions — the three repos, the stack, the roadmap data model, and the editorial design rules. Use when writing or reviewing code for yiv-app or yiv-server, or any YIV doc/decision.
---

# YIV conventions

YIV is a year-recorder: it logs work (jobs, open-source contributions, projects built) and the roadmap that steers the year, then produces a year-end "wrapped". Full docs live in `yiv-hq`.

## Repos

- `yiv-server` — Go HTTP API. Postgres via **pgx with hand-written SQL** (no ORM, no codegen). GitHub OAuth; sessions as a signed HMAC cookie.
- `yiv-app` — TypeScript SPA on **React + Vite**, consuming the Go API over JSON. Holds the editorial UI and the design system.
- `yiv-hq` — decisions (`decisions/`), docs (`docs/`), diagrams, design tokens, skills. The source of truth.

## Data model (v0 = roadmap)

`users ──< roadmaps ──< roadmap_items ──< item_updates`, with `themes` classifying items (required, no cascade). Full schema: `yiv-hq/docs/data-model.md`. Key rules:

- One roadmap per user per year. Items have a required `theme_id` (one of 8 seeded themes), a `status` (planned/in_progress/done/dropped, manual), a `target_quarter` (1–4) and optional `target_date`, plus `original_quarter` for the slip.
- A move updates the item **and** inserts a change row in `item_updates` in one transaction; notes are `kind='note'` rows. This timeline is what the wrapped mines.
- IDs are Go `string`; cast `id::text` in selects and `$n::uuid` for id params.

## Design rules

Editorial / almanac. Tokens: `yiv-hq/design/tokens.json`.

- Type: Fraunces (display) + Libre Franklin (text). Never a third family.
- One bold colour only: **oxblood** (`accent`). Everything else quiet ink on paper. Full light + dark.
- Signature: the **correction mark** — a slipped item strikes its old target and shows the new in oxblood.
- Status by **shape** (ring progression), never colour alone. Structure from rules and margins, not cards/shadows. Sentence case everywhere.

## Working style

- Record significant choices as an ADR in `yiv-hq/decisions/` (append-only; supersede, don't rewrite).
- Keep `docs/data-model.md`, `diagrams/yiv-schema.drawio`, and `design/tokens.json` in step with reality.
- v0 is the roadmap module only; records, GitHub sync, image uploads, and the wrapped are deferred but designed for.
