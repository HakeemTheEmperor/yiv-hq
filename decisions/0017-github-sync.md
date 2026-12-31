# 17. GitHub sync — records-based, opt-in, manual per-edition

- **Status:** accepted
- **Date:** 2026-12-31
- **Repo:** yiv-server, yiv-app

## Context

v1.5 auto-populates the open-source trail from GitHub. The original note (`docs/github-sync.md`, written pre-v1) assumed a new `contributions` table and a nightly scheduler. The shipped v1 records model (`decisions/0010`) changed both premises, so this records the decisions as they actually stand. Token storage is `decisions/0018`.

## Decision

- **Records, not a new table.** A synced contribution is a `records` row: `kind='contribution'`, `source='github'`, `details={repo,prNumber,state}`, `occurred_on` = the PR date. Dedup is the **partial unique index already in migration `0002`** (`(details->>'repo', details->>'prNumber') where source='github' and kind='contribution'`). No record-side schema change.
- **Source:** GitHub GraphQL `contributionsCollection` (not the Events API, which is capped at ~90 days / 300 events). **Pull requests only** for v1.5 (merged + open); reviews, issues, and commits deferred.
- **Trigger:** a manual **"Sync {year}"** button, **per-edition** — one paginated pull for the viewed year. **No scheduler in v1.5**; the logic is a reusable `SyncYear(userID, year)` service so a nightly/on-login trigger is a later drop-in. Per-user cooldown (~60s); "last synced" shown.
- **`occurred_on`:** the **created** date for an open PR, the **merge** date for a merged one.
- **Re-sync** refreshes the **GitHub-owned fields** (`title`, `url`, `details.state`, `occurred_on`) and **preserves the user's additions** (`description`, `theme`, the fulfils link, attachments). Additive/upsert only — **never deletes**; a PR that closes unmerged has its `state` refreshed to `closed`, not removed.
- **Coexistence:** sync touches only its own `github`-source rows, never a manual one; no auto-merge. Synced rows show a **"synced" marker** keyed off `source` (no schema change).
- **Sealed editions:** a synced record is an **append**, allowed on a sealed year (`decisions/0013`).
- **Deferred:** private contributions, scheduled sync, and the Tier 2 GitHub App + webhooks.

## Consequences

- The record side was built sync-ready, so v1.5 adds only the connection table (`decisions/0018`), the sync service, its API, and the frontend button + marker.
- Per-edition + manual keeps the GraphQL rate budget low and removes scheduler / token-liveness complexity, at the cost of the "fills itself" feel — a later scheduled trigger restores it, reusing `SyncYear`.
- Spec: `docs/github-sync.md`. Build: Phase 7 (`p-701`…`p-705`).
