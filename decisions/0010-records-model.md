# 10. Records model (v1) — one unified table

- **Status:** accepted
- **Date:** 2026-12-30
- **Repo:** yiv-server
- **Detail:** `docs/data-model.md` (v1 section); diagram in `diagrams/yiv-schema.drawio`.

## Context

v1 records what actually happened — jobs, open-source contributions, projects built — and must present it as **one chronological journal** and feed the eventual wrapped. The three kinds share most fields and differ in a few.

## Decision

- **One `records` table** with a `kind` (`job` | `contribution` | `project`), the shared fields as real columns, and a small `details` JSONB for kind-specific extras (`{ company }`, `{ repo, prNumber, state }`, `{ stack, demoUrl }`).
- Hung off **`roadmap_id`** (the user+year spine), like items.
- **`occurred_on`** (date) is the journal's sort key; **`ended_on`** only for ranges.
- **`theme_id`** optional on records (a tag/filter, not required as on items).
- **`roadmap_item_id`** nullable — the record "fulfils" a plan. The bridge to the wrapped (planned → did).
- **`source`** (`manual` | `github`) plus a **partial unique index** on `(details->>'repo', details->>'prNumber') where source='github' and kind='contribution'`, so v1.5 GitHub sync upserts idempotently with no new migration.
- **`attachments`** table (images) keyed to a record: `storage_key`, `content_type`, `byte_size`, `width/height`, `sort_order`; cascades on record delete.

## Consequences

- One timeline, one set of endpoints parameterised by kind, trivial to union for the wrapped.
- JSONB holds only the odd fields; everything the journal and wrapped iterate stays typed columns.
- Sync (v1.5) writes `github` contribution records into the same table.
- Does not touch the v0 roadmap tables.

## Alternatives considered

- **Three tables** — cleaner per-type constraints, but the journal and wrapped would union three sources everywhere. Rejected for a single-timeline product.
