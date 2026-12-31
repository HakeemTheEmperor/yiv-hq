# Deployment — CI/CD & hosting (v2.6)

**Status: shipped** (Phase 11, `build/p-1101`–`p-1104`), with **no divergence from
`decisions/0023`**. As built: CI on both repos (`ci.yml` — server `build/vet/test`
against a Postgres service, app `ci/build/lint`), a gated production deploy
(`yiv-server/.github/workflows/deploy.yml` → Render deploy hook, behind a
manual-approval `production` environment), the Render blueprint
(`yiv-server/render.yaml`), the `$PORT` bind (`config.go`), the SPA's `VITE_API_URL`
base + Cloudflare Pages `_redirects`, and the operator walkthrough + runbook in
`docs/DEPLOY.md`. One naming note: the SDK's prod base-URL env is `VITE_API_URL`
(an earlier draft used `VITE_API_BASE_URL`; renamed to match this spec). No app
feature and no schema change — the ERD, data model, and API contract are unchanged.

How YIV ships: the hosting realization of the ADR-0008 topology, the CI/CD pipelines, and the deploy docs. Rationale: `decisions/0023` (this slice) + `decisions/0008` (topology). **No app features** — this is ops config (in the repos) + docs. The one small code change is the SPA's API base URL (below).

## Hosts

| Piece | Host | Notes |
|---|---|---|
| **API** (`yiv-server`) | **Render** (free) | Native Go build (no Dockerfile): build `go build -o bin/yiv ./cmd/yiv`, start `./bin/yiv`. Migrations run on boot. **Free plan** — spins down after ~15 min idle (≈50s cold start on the next hit); accepted. Must bind Render's **`$PORT`** (see below). |
| **Postgres** | **Neon** (free) | `DATABASE_URL` with `sslmode=require`; use the **pooled** connection string. Free tier auto-suspends (first query after idle is slow). |
| **SPA** (`yiv-app`) | **Cloudflare Pages** | Static `dist/`; build `npm run build`, SPA fallback to `index.html`. |
| **Images** | **AWS S3** | `STORAGE_BACKEND=s3`, `S3_REGION=eu-central-1`, `S3_ENDPOINT` empty. **Private bucket, served via presigned URLs** through the API (`decisions/0011`) — no public bucket, no `S3_PUBLIC_BASE`. |

**Region:** API, Postgres, and the bucket all in **`eu-central-1` (Frankfurt)** — nearest to Lagos, and co-locating the API + DB avoids a cross-region round-trip on every query.

**Render `$PORT`:** the server reads `YIV_ADDR` (default `:8080`), but Render injects a dynamic `$PORT` and routes to it. The server must honor `PORT` (falling back to `YIV_ADDR`) or the first deploy fails the health check — folded into `p-1102`.

## Domains & the browser↔API wiring

- **SPA:** `yiv.toluwalase.me` · **API:** `api-yiv.toluwalase.me` — both subdomains of `toluwalase.me`, so the session cookie is **first-party** (same registrable domain).
- **Wiring — CORS across the subdomains** (ADR-0008's primary path, chosen over a Cloudflare Pages proxy Function — simpler Pages deploy):
  - API sets the session cookie `HttpOnly; Secure; SameSite=Lax; Domain=.toluwalase.me`. Because the two hosts are **same-site** (shared eTLD+1), the Lax cookie is sent on the SPA→API fetch.
  - API CORS allows `APP_ORIGIN=https://yiv.toluwalase.me` with `credentials: true` (already in the server config).
  - **One SPA change:** the SDK currently calls relative `/api`. Add a prod **API base URL** (`VITE_API_URL=https://api-yiv.toluwalase.me`); dev leaves it empty and keeps the Vite proxy. This is the only code touched this slice.
- **GitHub OAuth (prod app):** callback `https://api-yiv.toluwalase.me/auth/github/callback`, homepage `https://yiv.toluwalase.me`.

> **Cookie-scope note:** `Domain=.toluwalase.me` means the session cookie is also sent to *every* `*.toluwalase.me` (your portfolio included). Nesting the API as `api.yiv.toluwalase.me` would scope it to `yiv.toluwalase.me` — **but that's a second-level subdomain, which Cloudflare's free Universal SSL does not cover** (apex + first-level only; nesting needs paid Advanced Certificate Manager, or the API served DNS-only so Render's own Let's Encrypt cert covers it). So **keep the first-level `api-yiv.toluwalase.me`** (free SSL) with `COOKIE_DOMAIN=.toluwalase.me` — the wide-ish cookie scope is an acceptable trade on a personal domain.

## CI (GitHub Actions, on PR + push to `main`)

- **`yiv-server`:** `go build ./...`, `go vet ./...`, `go test ./...` with a **Postgres service container** so the gated integration tests run in CI. The S3 path stays out of CI (no secrets), as the README notes.
- **`yiv-app`:** `npm ci`, `npm run build` (tsc + Vite), `npm run lint`.
- Go module + npm caching; fail the PR on any error.

## CD (prod-only to start)

- **API → Render:** a gated **deploy workflow** — on push to `main`, after CI passes, a GitHub Actions job (behind a `production` **GitHub Environment** requiring manual approval) calls Render's **deploy hook**. Render builds the binary and deploys; migrations apply on boot.
- **SPA → Cloudflare Pages:** Pages' native git integration auto-builds `main` (its own build + deploy). (Can be folded into the gated workflow via `wrangler pages deploy` later if you want one pipeline.)
- **Migrations on boot** are safe for a **single API instance**. If you ever scale to >1, boot-time migration can race — add a Postgres advisory lock around the migrate step then. Documented as a constraint.
- **Environments:** prod only now; a **staging** env (which also serves as the wrapped's "hosted test environment") is an easy follow-on — same pipeline, a second Render service + Pages branch.

## Secrets & prod env

GitHub Actions secrets hold the **Render deploy hook / API key** (for CD). The app's runtime env lives in **Render's env store** + **Cloudflare Pages build vars**:

- `DATABASE_URL` (Neon, `sslmode=require`), `SESSION_SECRET`
- `GITHUB_CLIENT_ID` / `GITHUB_CLIENT_SECRET` (prod OAuth app)
- `YIV_BASE_URL=https://api-yiv.toluwalase.me`, `APP_ORIGIN=https://yiv.toluwalase.me`, `COOKIE_DOMAIN=.toluwalase.me`
- **`TOKEN_ENC_KEY`** — AES-256-GCM key for GitHub-token encryption (`decisions/0018`). **Missing from the server README's prod-env list** (predates v1.5) — add it, or connect/sync fails. Generate with `openssl rand -base64 32`.
- `STORAGE_BACKEND=s3`, `S3_BUCKET`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `S3_REGION=eu-central-1` (private bucket — **no** `S3_PUBLIC_BASE`)
- Cloudflare Pages build var: `VITE_API_URL=https://api-yiv.toluwalase.me`

## Observability (lean)

Structured request logs; `GET /healthz` wired as Render's health check; an external uptime ping. Optional Sentry for errors. Metrics/tracing/dashboards deferred.

## Prod smoke (the real test, in DEPLOY.md)

DNS + HTTPS on both → **GitHub sign-in** (confirms callback + cookie `Domain`/`Secure`/`SameSite` + CORS) → create a record with an **image** (confirms the S3 path, which CI never exercises) → **connect GitHub + sync** (confirms `TOKEN_ENC_KEY`) → open the **wrapped**.

## Out of scope (v2.6)

Staging env, container images, autoscaling, metrics/tracing dashboards, blue-green/canary — all deferred.

## Build

Phase 11 (`build/BUILD-ORDER.md`): `p-1101` (CI workflows, both repos), `p-1102` (API deploy — Render blueprint + gated CD workflow + prod env), `p-1103` (SPA deploy — Cloudflare Pages + the API-base-URL env + CORS/cookie config), `p-1104` (docs — `DEPLOY.md` + runbook + README fixes + overview sync).
