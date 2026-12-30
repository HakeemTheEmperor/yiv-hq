# 5. Authentication via GitHub OAuth

- **Status:** accepted
- **Date:** 2026-12-30

## Context

YIV needs an identity. GitHub is the natural one — the user base is developers, and the eventual GitHub sync needs a GitHub token anyway.

## Decision

- **GitHub OAuth from v0** (not single-user). Registered as a GitHub **OAuth App** (client id + secret), standard web flow: redirect → code exchange → fetch `/user`.
- **Sessions** via a signed (HMAC) cookie carrying the user id — no server session store for v0.
- Scopes kept minimal for v0 (`read:user`). The broader scopes needed for contribution sync are added when that feature lands.

## Consequences

- Multi-user-ready immediately; sign-in doubles as identity.
- An OAuth App (not yet a GitHub App) is enough for sign-in and later read-only `contributionsCollection` sync. The **GitHub App + webhooks** path (for real-time updates on repos the user owns) is deferred — see `docs/github-sync.md`.
- Secrets (`GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET`, `SESSION_SECRET`) live in env, never in the repo.

## Alternatives considered

- **Single-user, no login for v0.** Faster, but we'd rebuild auth for sync anyway, and it blocks ever sharing. Rejected.

## Amendment — 2026-12-30: identity decoupled from provider (deferred target)

GitHub-only is a deliberate choice, not a lock-in. **Deferred — not built in v1**; v1 stays on v0's `users.github_id`. This records the **agreed target shape** for when email / Google sign-in is added, so doing so is additive rather than a rewrite:

- `users` holds **profile only** (no `github_id`); a new `identities` table holds **one row per sign-in method** (`provider`, `provider_uid`, `email`), linked to a user.
- **Linking by verified email:** a new sign-in whose verified email matches an existing identity attaches to that user rather than creating a second account.
- **GitHub stays first-class** — its identity carries the token used for v1.5 contribution sync.

Target schema: `docs/data-model.md` → "Future — identity model (deferred)". Why GitHub-only stays reasonable for the current dev-focused scope: coverage is ~100% in the target audience and one grant yields identity + the sync token; the trade-off is GitHub-dependent account recovery and a dev-only audience ceiling, revisited if either becomes a problem. **No second provider, and no schema change, in v1.**
