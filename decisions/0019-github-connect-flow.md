# 19. GitHub connect flow — shared callback, POST returns authorize URL

- **Status:** accepted
- **Date:** 2026-12-31
- **Repo:** yiv-server + yiv-app
- **Concretizes:** the connect/sync surface of `0017`/`0018` as built in `p-701`…`p-704`

## Context

`0017`/`0018` decided an opt-in connect that re-runs OAuth to capture the token,
listing `POST /api/github/connect` as "starts the OAuth connect". How a POST from
the SPA becomes a top-level browser redirect to GitHub, and how GitHub's callback
is told "this is a connect, store the token" vs "this is sign-in", are
implementation choices the ADRs left open. This records them.

## Decision

- **`POST /api/github/connect` returns `{ authorizeUrl }` (200).** The SPA then
  sets `window.location.href = authorizeUrl` — a POST under the session can't
  itself be a cross-site browser redirect, and the SPA wants a top-level
  navigation. The endpoint also sets a short-lived `yiv_connect_state` cookie.
- **One registered OAuth callback, multiplexed by state cookie.** The connect
  flow reuses the existing `GET /auth/github/callback` (a GitHub OAuth app
  registers one callback URL). The callback branches: a present `yiv_connect_state`
  cookie → the connect path (capture the token, store the connection, keep the
  current session); otherwise the sign-in path. Both are single-use state.
- **No scope widening.** Connect reuses `read:user` (`0018`); the connect
  authorize URL is the same as sign-in's but for the distinguishing cookie.
- **`GITHUB_GRAPHQL_ENDPOINT` override.** The sync client's GraphQL endpoint is
  configurable (empty = GitHub's default), for GitHub Enterprise and for pointing
  a test at a stub. A small addition beyond `0017`.
- **`skipped` in the sync summary** counts GitHub PRs whose synced record already
  matched (a no-op re-sync), distinct from `added`/`updated`.
- **`github_connections.github_login` is `NOT NULL`** as built (the spec sketch in
  `docs/github-sync.md` had it nullable); the connected account is always known at
  connect time.

## Consequences

- No new route beyond the four in `0017`'s surface; the callback stays single.
- `docs/github-sync.md` and `docs/api-contract.md` document the shipped shapes
  (`{ connected, scopes, githubLogin, lastSyncedAt, status }`, `409 needs_reconnect`,
  `429 cooldown`); `0017`/`0018` stand as the underlying decisions.
