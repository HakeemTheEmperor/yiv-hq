# 16. Add Faith as a ninth theme

- **Status:** accepted
- **Date:** 2026-12-31
- **Repo:** yiv-server
- **Amends:** the theme vocabulary in `0004` (eight themes → nine)

## Context

The theme vocabulary seeded in `0004` had eight entries (Career, Open source,
Side project, Craft, Learning, Health, Finances, YIV). A user recording a year's
work asked for **Faith** — work and growth in a faith/spiritual life — which none
of the eight covered. `0004` explicitly anticipated this: the themes table (vs a
Go constant) exists so "a ninth theme is a one-row insert."

## Decision

- Add a ninth theme: `id 9`, slug `faith`, name **Faith**, `sort_order 9`, via a
  new migration (`migrations/0003_faith_theme.sql`), idempotent through
  `on conflict (id) do nothing`.
- No code change: themes are read from the table (`GET /api/themes`) and
  referenced by `theme_id`; nothing hard-codes the count.

## Consequences

- The vocabulary is now nine themes. Living docs that stated "eight"/"8"
  (`docs/roadmap-module.md`, `skills/yiv-conventions/SKILL.md`) are updated;
  `0004` is append-only and keeps its original text (this ADR amends it).
- Fixed as a v1 follow-up bug/gap surfaced in use, outside the `p-NNN` build
  order (which is complete through `p-602`).
