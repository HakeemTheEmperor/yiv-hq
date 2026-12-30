# 13. Editions & the year model

- **Status:** accepted
- **Date:** 2026-12-30
- **Repo:** yiv-server, yiv-app

## Context

Each year is a YIV **edition** — one `roadmaps` row per user per year. We need to settle how far a user can move across years, how they create future or past editions, and whether a past edition can still change after its year ends. This underpins the year switcher (`decisions/0012`) and gives the wrapped a definite close.

## Decision

### Creation window (rolling, service-enforced)
- A user may **create** an edition for any year in `currentYear − 2 … currentYear + 10` — 2 back for backfill, 10 ahead for planning. Validated in the edition service, **not** the DB; `roadmaps.year` stays open-ended.
- **Viewing is uncapped:** any edition the user has ever created stays accessible, even once it ages past the back of the window. The window limits *creation*, not *access*.
- **Default landing:** the current year's edition, created on first sign-in.
- Backfill is a **standing floor** (`currentYear − 2`), not gated to the signup flow — simpler, and it also lets a user add a year they skipped.

### Edition lifecycle (soft freeze)
Derived from the clock; no stored flag required.
- **live** — the current year (and any future planning edition). Fully editable.
- **grace** — a closed year still within **30 days** of Jan 1. Still fully editable, so late entries and (v1.5) GitHub sync backfill land naturally.
- **sealed** — after the grace window. The **plan freezes**: `roadmap_items` and their `item_updates` become immutable (no add / edit / move / status / note / reorder / delete). **Records stay append-only** — new rows are allowed and are implicitly "added after close" (their `created_at` is later than the seal); existing pre-seal records aren't edited or deleted; GitHub sync may still upsert contributions. Nothing already recorded is rewritten.

A single `EditionState(year, now)` helper returns live | grace | sealed; every mutation path consults it.

### Picker UI (`decisions/0012`, mockup canvas)
- Carets `‹ ›` = quick prev/next across existing editions.
- Tapping the year opens the edition picker: your editions (sealed ones visibly marked), **Start &lt;nextYear&gt;** at the forward edge, **Add &lt;year&gt;** to backfill, and the reachable window shown as a footer.

## Consequences

- The honest-record identity holds: a sealed edition testifies to what was *planned* vs what was *done*, so the slip / correction marks mean something because history isn't rewritten. The wrapped becomes final at seal.
- **No schema change** — the window and lifecycle are service logic + validation. (A future `roadmaps.sealed_at timestamptz` could allow manual early-sealing if ever wanted; not built now.)
- Touches: `data-model.md` (editions lifecycle), `api-contract.md` (`/api/editions`, seal `409`), build `p-401` (edition service), `p-403` (endpoints + seal enforcement), `p-502` (switcher / picker). The ERD is unchanged — no new table.
