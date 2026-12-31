# Bulk operations (v1.6 spec)

**Status:** **shipped** (v1.6) — the slice after v1.5, before v2. Select many items or records and act on them at once, so cleaning up or re-tagging a year isn't a one-by-one slog. Rationale: `decisions/0020`; endpoints in `docs/api-contract.md` → "Bulk operations (v1.6)"; built in `p-801` (backend), `p-802` (frontend). The build followed `decisions/0020` as written — no new ADR.

## Goal

Multi-select on both surfaces — the roadmap and the journal — with a small set of bulk actions, chief among them delete. **No new tables, no schema change** — v1.6 is endpoints + a frontend select-mode over existing data.

## Surfaces & actions

- Roadmap **items**: bulk **delete**, **set status**, **re-theme**.
- Journal **records**: bulk **delete**, **re-theme**.
- No bulk **add** in v1.6 — it's a different, input-style interaction; deferred.

## Selection model

- A **select mode** toggled on a surface: checkboxes appear on item rows / record cards, and a sticky **action bar** shows the count and the actions ("N selected · Delete · … · Clear").
- **Select all** selects everything **matching the current view** — the active filters (journal: kind/theme; roadmap: the quarter) — not just what's on screen, so "delete all synced contributions in 2025" is one gesture.
- A selection is always scoped to **one edition (year) and one surface** — never across years or across roadmap/journal. Switching edition or surface clears it.

## Delete — confirm + undo, no soft-delete

- Deleting is **confirm-then-deferred**: a confirm names the count (and any caveats below), then the delete runs behind an **undo toast** (~10s). Undo cancels before anything is sent; letting the toast expire commits a **hard delete**. No `deleted_at`, no Trash, no schema change.
- **Partial success:** a bulk delete reports what it couldn't do rather than failing whole — `{ done, skipped: [{ id, reason }] }`.

## Edges

- **Sealed editions:** items/records in a sealed year can't be mutated (`decisions/0013`). A bulk op spanning a sealed year **skips** those and reports it ("32 deleted, 5 skipped — sealed"); it never fails the whole batch on their account.
- **Synced records reappear:** a github-source contribution deleted here is re-added by the next sync of that year (it's derived from GitHub — `decisions/0017`). v1.6 does **not** add an exclusion/tombstone; instead the confirm **warns** when the selection contains synced records ("12 of these are GitHub-synced and will return on the next sync of 2025"). Delete is sticky only for manual records, or years you're done syncing.
- **Attachment blobs:** bulk-deleting records cleans up image files, not just rows. The op **collects the storage keys** of all attachments on the selected records first, deletes the record rows in one transaction (the `attachments` rows cascade), then **best-effort deletes the blob objects**. A failed blob delete is non-fatal — an orphaned file is harmless, never a dangling row. (Same pattern as single-record delete, over a set.)

## Transactions

- **Delete:** partial success — skip sealed/invalid, report them, delete the rest.
- **Mutations (set-status, re-theme):** **all-or-nothing** — validate the whole selection (ownership, active theme, not sealed) and apply in one transaction, or reject with the reason.

## API surface (v1.6)

Per-operation bulk endpoints. A selection is a list of `ids`, or a `filter` for delete-all-matching (both scoped to the user + the viewed year).

```
POST /api/items/bulk-delete    { ids?: [], filter?: { quarter?, themeId?, status? } }  -> { done, skipped[] }
POST /api/items/bulk-status    { ids: [], status }                                     -> { done, skipped[] }  (all-or-nothing)
POST /api/items/bulk-theme     { ids: [], themeId }                                     -> { done, skipped[] }  (all-or-nothing)
POST /api/records/bulk-delete  { ids?: [], filter?: { kind?, themeId?, source? } }      -> { done, skipped[] }
POST /api/records/bulk-theme   { ids: [], themeId }                                     -> { done, skipped[] }  (all-or-nothing)
```

- `ids` **xor** `filter` — `filter` is the "select all matching" path.
- Mutations return `409 sealed` if any selected row is in a sealed edition (all-or-nothing); delete skips sealed rows and lists them in `skipped`.

## Not in v1.6

Bulk **add** (paste / multi-row); a **Trash / soft-delete** model; a **sync-exclusion** list that makes deleted synced PRs stay gone. All deferred — see `docs/future.md` / `decisions/0017`.
