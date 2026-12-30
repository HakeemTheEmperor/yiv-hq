# 4. Roadmap data model

- **Status:** accepted
- **Date:** 2026-12-30
- **Detail:** full schema in `docs/data-model.md`; diagram in `diagrams/yiv-schema.drawio`.

## Context

The roadmap is v0. It must support planning a year, editing it as the year goes, and — crucially — recording when a plan *changed*, because that delta is the raw material for the year-end wrapped.

## Decisions

- **Per-year roadmaps.** One `roadmaps` row per user per year. YIV is inherently per-year and the wrapped is per-year.
- **Quarterly placement with an optional date.** Items carry a required `target_quarter` (1–4) and an optional `target_date` for finer "ship by" precision. Quarter is the primary handle; the date refines within it.
- **Themes are required and come from a seeded table.** A global `themes` lookup, seeded with eight: Career, Open source, Side project, Craft, Learning, Health, Finances, YIV. `roadmap_items.theme_id` is `NOT NULL`. Fixed vocabulary keeps the set learnable and the wrapped's grouping clean; the table (vs a Go constant) gives integrity and ordering and makes a ninth theme a one-row insert.
- **Slip recorded two ways.** `original_quarter` + `target_quarter` on the item give the correction mark cheaply (`original != target`), with no join. The full history (multiple moves, date changes, status changes, notes) lives in `item_updates` as a per-item timeline — the durable record the wrapped mines.
- **Manual ordering.** `sort_order` integer per item, drag-reordered within a quarter. Renumber-on-drop for v0; fractional indexing is the scalable upgrade.
- **Status is manual** (`planned` / `in_progress` / `done` / `dropped`), text + `CHECK` (not a PG enum, which is painful to alter). Done/dropped items stay in place in their quarter.
- **UUID primary keys** (`gen_random_uuid()`); theme ids are small integers.

## Slip rendering

Direction-aware: a **forward** slip (later quarter) shows the oxblood correction mark; a **pull-in** (earlier) shows a quieter, positive marker. Data supports both via `sign(target_quarter - original_quarter)`; a single mark for any move is the acceptable 24h cut.

## Consequences

- The correction mark and quarter grouping are O(1) reads off the item row.
- `item_updates` is dual-purpose (notes **and** change log), so moving an item is "update the item row + insert a change row" in one transaction.
- Images, the three record types, and GitHub-sourced contributions all hang off the same `user → year` spine later without changing these tables.
