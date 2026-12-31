# 15. Attachment reorder — endpoint + dropzone sorting

- **Status:** accepted
- **Date:** 2026-12-31
- **Repo:** yiv-server + yiv-app
- **Supersedes:** the "image reorder is dropped" decision in `0014`

## Context

ADR `0014` dropped image reorder because the attachments API had no endpoint for
it. Reorder is what lets a user choose a record's **lead image** and the
sequence shown in the journal strip and the record card — worth keeping. The
only thing missing was a server route; `attachments.sort_order` already exists.

## Decision

- **Endpoint:** `POST /api/records/{id}/attachments/reorder` with
  `{ "orderedIds": ["uuid", …] }` → `200 { "attachments": [Attachment, …] }` in
  the new order. It mirrors the quarter-reorder flow
  (`POST /api/quarters/{q}/reorder`): `store.ReorderAttachments` renumbers
  `sort_order` to `0..n-1` with a single `unnest(...) with ordinality` update,
  and `AttachmentService.Reorder` enforces ownership and that `orderedIds` is a
  permutation of the record's current attachments (`400 validation` otherwise).
- **Not gated by the seal.** Like `POST`/`DELETE` of attachments, reorder is not
  blocked on a sealed edition — images are not the plan (`0013`). The SPA still
  hides image editing for sealed editions, so this is consistent and reachable
  only where editing is offered.
- **Front end:** the dropzone's thumbnail strip is **dnd-kit sortable**
  (horizontal), optimistic, resyncing from the endpoint's returned order and
  reverting on error. `yiv.attachments.reorder` + `useReorderAttachments` sit on
  the same SDK/hook pattern as the rest.

## Consequences

- `docs/api-contract.md`, `docs/design-system.md`, and
  `design/reference/components.css` are updated: the dropzone now lists reorder,
  and the "no reorder endpoint" note is replaced by the route.
- No schema or data-model change (`sort_order` already present; still assigned
  at upload time, now also rewritable).
- Built as step `p-505`, a follow-on inside Phase 5 after the `p-504` docs sync.
