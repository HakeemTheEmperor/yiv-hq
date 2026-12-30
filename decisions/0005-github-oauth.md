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
