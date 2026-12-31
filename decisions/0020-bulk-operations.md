# 20. Bulk operations (v1.6)

- **Status:** accepted
- **Date:** 2026-12-31
- **Repo:** yiv-server, yiv-app

## Context

Cleaning up or re-tagging a year one item at a time is slow — especially deleting a lot. v1.6 adds multi-select bulk actions on the roadmap and the journal. Spec: `docs/bulk-operations.md`.

## Decision

- **Surfaces/actions:** items — bulk delete, set-status, re-theme; records — bulk delete, re-theme. **No bulk add** (deferred — a different input-style interaction).
- **Selection:** a select-mode with checkboxes + a sticky action bar; **select-all = all matching** the current view (filters/quarter); a selection is scoped to **one edition + one surface**, cleared on switch.
- **Delete safety: confirm + undo toast** with a deferred hard delete. **No soft-delete / Trash / `deleted_at` — no schema change.** (Soft-delete was considered and rejected for v1.6 as too heavy — a `deleted_at` touches every list query; the undo toast covers the misclick, which is the real risk.)
- **Sealed editions:** bulk ops **skip** sealed rows and report (partial success for delete).
- **Synced records:** **no exclusion list**; delete is allowed and the confirm **warns** that synced PRs return on the next sync (`decisions/0017`). A "don't re-import" exclusion is deferred.
- **Attachments:** bulk record-delete collects storage keys, deletes rows in one tx (attachment rows cascade), then **best-effort** deletes blobs.
- **Transactions:** delete = **partial success**; mutations (set-status, re-theme) = **all-or-nothing**.
- **API:** per-operation bulk endpoints; `{ done, skipped: [{ id, reason }] }`; `ids` xor `filter`.

## Consequences

- No schema change and no new table — v1.6 is endpoints + a frontend select-mode over existing data.
- Bulk delete is **not sticky for synced records** (accepted; warned). If that becomes a nuisance, a future exclusion table (`decisions/0017` note) makes such deletes stick.
- Build: Phase 8 — `p-801` (backend bulk endpoints), `p-802` (frontend select-mode + undo-toast delete), `p-803` (docs sync).
