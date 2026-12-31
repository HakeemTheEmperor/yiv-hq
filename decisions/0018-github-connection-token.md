# 18. GitHub connection & token storage

- **Status:** accepted
- **Date:** 2026-12-31
- **Repo:** yiv-server

## Context

Unattended-capable sync (`decisions/0017`) needs the GitHub OAuth token kept — v0 discards it after sign-in (`decisions/0005`). Where it lives and how it's protected is a credential decision.

## Decision

- **A dedicated `github_connections` table** keyed by `user_id` (one GitHub account per user): `token_enc`, `scopes`, `github_login`, `last_synced_at`, `last_error`, `connected_at`. **Not** a column on `users`, and **not** the deferred `users↔identities` refactor — a connection row maps cleanly onto the GitHub identity when that eventually lands.
- **Encryption:** the token is encrypted **app-side with AES-GCM** using a 32-byte key from env (`TOKEN_ENC_KEY`), nonce prepended, stored as `bytea`; decrypted in-process at sync time. Mirrors the `SESSION_SECRET` pattern; the key never touches SQL or logs. It is a **single static key with no rotation in v1.5** — if it is lost or changed, every stored token becomes undecryptable and all users must reconnect (rotation is future work).
- **Scope:** `read:user` (already requested at sign-in) suffices for public `contributionsCollection` — **no widening for v1.5**. Private contributions are a future opt-in with broader scope.
- **Consent — opt-in:** sign-in stays tokenless; a **"Connect GitHub sync"** action re-runs OAuth to capture and store the token (one extra round-trip). **Disconnect** deletes the row and best-effort revokes the token at GitHub.
- **Lifecycle:** a `401` from GitHub marks the connection **needs-reconnect** (surfaced in the UI); sync stops retrying. The OAuth-App token is **long-lived — no refresh-token machinery** (a Tier 2 GitHub App would add that).

## Consequences

- One new table, a small `crypto` helper (Seal/Open), and one new required env var (`TOKEN_ENC_KEY`).
- Forward-compatible with the identities split without doing it now.
- The schema is mirrored into `docs/data-model.md` and the ERD at the Phase 7 docs sync (`p-705`).
