# GitHub sync (v1.5 spec)

**Status:** **Shipped** (v1.5) — built in `p-701`…`p-705`. The feature that turns YIV from a manual journal into something that fills itself — pulling your open-source pull-request trail from GitHub into the record side. Flow mechanics as built: `decisions/0019`. Scheduled sync and private contributions remain future (`docs/future.md`).

## Goal

Let a user pull their **open-source contributions** from GitHub into the journal as records, on demand, without re-typing them. Owned-project activity ("projects I build") is Tier 2, deferred.

## Model — records, not a new table

A synced contribution is a **`records` row**, not a separate table. The v1 records model (`decisions/0010`) was built for this and the plumbing already exists:

- `kind = 'contribution'`, `source = 'github'`.
- `details = { repo, prNumber, state }` (state: `open` | `merged` | `closed`).
- `occurred_on` = the PR's date (see the date rule below), so it binds to the edition of that year by the normal rule (`decisions/0013`).
- Dedup is the **partial unique index already in migration `0002`**: `(details->>'repo', details->>'prNumber') WHERE source='github' AND kind='contribution'`.

No schema change to the record side. The only new table is for the connection (below).

## Token & connection

v0 OAuth throws the access token away after fetching `/user` (`decisions/0005`). An on-demand sync still needs the token kept so the button works on return visits without re-authing each time.

- **Storage:** a dedicated **`github_connections`** table keyed by `user_id` — not a column on `users`, and not the deferred `users↔identities` refactor (which stays deferred; a connection row maps cleanly onto the GitHub identity when that lands).
- **Encryption:** the token is encrypted **app-side with AES-GCM** using a 32-byte key from env (`TOKEN_ENC_KEY`); the column holds ciphertext, decrypted in-process when a sync runs. Mirrors the `SESSION_SECRET` pattern; the key never touches SQL or logs. **Note:** it is a single static key with **no rotation in v1.5** — if it is lost or changed, every stored token becomes undecryptable and all users must reconnect. Acceptable for v1.5; a rotation story is future work.
- **Scope:** reading your **public** `contributionsCollection` needs an authenticated token but **no scope beyond the `read:user` v0 already requests** — so v1.5 needs no scope widening. Private contributions (opt-in, broader scope) are deferred.
- **Consent — opt-in:** sign-in stays tokenless as today. A **"Connect GitHub sync"** action runs OAuth once more with explicit intent and stores the token (so connecting is one extra GitHub round-trip beyond signing in — expected, given v0 discards the sign-in token). The token is only ever persisted when the user asks.
- **Lifecycle:** store `scopes`, `connected_at`, `last_synced_at`, `last_error`. The OAuth-App token is **long-lived — no refresh-token machinery** (a Tier 2 GitHub App would add that). A `401` from GitHub (user revoked, password change) marks the connection **needs-reconnect** and the UI surfaces "reconnect"; sync stops retrying blindly. **Disconnect** deletes the row and best-effort revokes the token at GitHub.

## Trigger & scope — a manual, per-edition button

**No nightly scheduler in v1.5.** Sync runs when the user clicks **"Sync {year} from GitHub"** on the edition they're viewing.

- **Per-edition:** one sync for the viewed year's date range — a single logical pull, **paginated as needed**, since a prolific year returns more PRs than one GraphQL page (`contributionsCollection` covers ~1 year per query). Backfilling an older year = switch to that edition and sync it. No editions are auto-created by sync — you sync a year you're already viewing (which exists).
- **Reusable service:** the sync logic is a `SyncService.SyncYear(userID, year)` the button calls; a future scheduled trigger (nightly / on-login) is the *same* function with a different caller — a drop-in, no rework.
- **Cooldown + feedback:** a per-user debounce (≈60s minimum between syncs) so a mashed button can't hammer the API; the UI shows **"Last synced …"**. A sync returns a summary: `{ added, updated, skipped }`.

## What gets synced

**Merged and open pull requests only** (`pullRequestContributions`). PRs are the real OSS trail, match the PR-keyed dedup index, and map cleanly to `{repo, prNumber, state}`. PR *reviews*, issues, and commits are noisier, need a different dedup key, and are deferred.

- **Insert:** a newly-seen PR becomes a record — `title` from the PR, `url` to it, `occurred_on` per the date rule below, `theme` unset (the user can tag it).
- **`occurred_on` date rule:** the **created** date for an **open** PR, the **merge** date for a **merged** one — "when it landed." It is a GitHub-owned field, so it is refreshed on re-sync (below).
- **Re-sync refreshes the GitHub-owned fields and never clobbers user work:** on conflict with an existing synced row, the GitHub-derived fields — `title`, `url`, `details.state`, and `occurred_on` — are refreshed from GitHub; the user's own additions — `description`, `theme`, the "fulfils" link, and any **attachments** — are left untouched. So an open PR that later merges flips to `state='merged'` *and* its `occurred_on` moves from the created date to the merge date, while anything the user added to that record survives.
- **Closed without merging:** a previously-synced PR that later closes unmerged has its `state` refreshed to `closed`, not removed.
- **Never deletes:** sync is additive/upsert only. A PR that disappears from GitHub or ages out of range keeps its record (you may have added images or a note).
- **Sealed editions:** a synced record is an **append**, which is allowed even on a sealed year (`decisions/0013`) — so syncing a past, sealed edition still works.

## Coexistence — manual vs synced

The dedup index only guards `source='github'` rows, which gives a clean rule: **sync creates/updates only its own `github`-source records and never touches a manually-entered one.**

- If a user hand-logged a PR that sync also finds, both rows exist (manual + synced). No auto-merge — manual rows may carry no `repo`/`prNumber`, so matching is fuzzy and risky.
- Synced records carry a visible **"synced" marker** in the journal (keyed off `source='github'`, no schema change) so the user can spot and remove a redundant manual entry themselves.

## API surface (v1.5)

As shipped (exact shapes in `docs/api-contract.md` → GitHub sync; flow in `decisions/0019`):

```
GET    /api/github/connection  -> { connected, scopes, githubLogin, lastSyncedAt, status }
                                  status: disconnected | connected | needs_reconnect
POST   /api/github/connect     -> { authorizeUrl }  (the SPA navigates there; the shared
                                  /auth/github/callback stores the token, told apart from
                                  sign-in by a connect-state cookie)
DELETE /api/github/connection  -> 204  disconnect (delete token, best-effort revoke)
POST   /api/github/sync        -> body { year }; runs SyncYear; 200 { added, updated, skipped }
                                  | 404 not_found (no such edition) | 409 needs_reconnect | 429 cooldown
```

- **`skipped`** counts PRs whose synced record already matched (a no-op re-sync).
- **`GITHUB_GRAPHQL_ENDPOINT`** overrides the GraphQL endpoint (GitHub Enterprise / tests); empty uses GitHub's default.

## Schema addition

As built in migration `0004_github_connections.sql` (`github_login` is `NOT NULL` — the account is known at connect time):

```sql
create table github_connections (
    user_id        uuid        primary key references users(id) on delete cascade,
    token_enc      bytea       not null,          -- AES-256-GCM ciphertext (nonce prepended)
    scopes         text        not null default '',
    github_login   text        not null,          -- the connected account, for display
    last_synced_at timestamptz,
    last_error     text,                           -- last failure; non-null ⇒ needs-reconnect
    connected_at   timestamptz not null default now()
);
```

The record side (`records`, `attachments`) is unchanged — it was built sync-ready.

## Caveats

- **Private contributions** only appear with the user's "include private contributions" setting and broader scope — deferred to a later opt-in.
- The **Events API is the wrong source** (~90-day / 300-event cap). `contributionsCollection` (GraphQL) is correct, and its ~1-year-per-query range is what makes sync per-edition.
- Commit-level detail from repos the user isn't a member of is limited; public PRs (the OSS trail) are fully available.

## Tier 2 — GitHub App + webhooks (deferred)

For repos the user **owns** ("projects I build"), a GitHub App with webhooks gives real-time push/release updates — and would introduce expiring user tokens + refresh handling. More setup; out of v1.5.
