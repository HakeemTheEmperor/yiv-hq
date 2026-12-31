# 14. v1 front end — deltas from ADR 0012 as built

- **Status:** accepted
- **Date:** 2026-12-31
- **Repo:** yiv-app
- **Supersedes:** the image-reorder part of `0012`

## Context

ADR `0012` designed the v1 front end before the Phase 4 backend was finalised.
Building Phase 5 (steps `p-501`–`p-503`) surfaced one place where the design
assumed a capability the shipped API (`0011`, `p-402`/`p-403`) does not provide.

## Decision

- **Image reorder is dropped.** `0012` listed "previews, reorder, and delete in
  the record form". The attachments API exposes only `POST
  /api/records/{id}/attachments`, `GET /api/attachments/{id}`, and `DELETE
  /api/attachments/{id}` — there is **no reorder endpoint**, and `0011` never
  specified one. The dropzone therefore ships **drag-and-drop upload, per-file
  progress, previews, and delete**, but not reorder. Images keep their upload
  order (`attachments.sortOrder`, ascending). Adding a reorder endpoint is
  deferred; if it is wanted, it belongs in the records backend (a new
  `/attachments` order route + an api-contract entry), not the SPA.
- **Everything else in `0012` was built as designed:** the two-surface shell
  (masthead on desktop; sticky strip + scrolling nameplate + paper label-only
  bottom bar on mobile), the edition switcher with `‹ ›` carets and the edition
  picker over `/api/editions` (switch / start-next / backfill within the
  `window`; a sealed edition is read-only), the reverse-chron journal grouped by
  month with kind + theme filters, the record card with an inline image strip
  (click → a dependency-free modal) and the "fulfilled a roadmap entry" link,
  and the record form with the kind-specific `details` and the "fulfils" picker.

## Consequences

- The record form's edit mode disables `kind`, `occurredOn`, and the roadmap
  link, matching the API (`UpdateRecordInput` cannot change them — the contract,
  not a UI choice).
- `docs/design-system.md` and `design/reference/` describe the dropzone without
  reorder; `docs/api-contract.md` notes attachments have no reorder route.
- No data-model or schema change: `attachments.sort_order` already exists and is
  assigned at upload time.
