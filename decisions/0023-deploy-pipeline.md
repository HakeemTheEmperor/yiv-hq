# 23. Deploy pipeline & hosting (v2.6)

- **Status:** accepted
- **Date:** 2026-12-31
- **Repo:** yiv-server, yiv-app (+ `.github/` CI/CD, `yiv-hq` docs)

## Context

YIV shipped v0–v2.5 but was never deployed — "Deploy target TBD" in both READMEs. v2.6 picks the hosts and builds the CI/CD + deploy docs, realizing the ADR-0008 topology. Spec: `docs/deployment.md`.

## Decision

- **Hosts:** **Render** (Go API, native build, **free** plan — idle spin-down / cold start accepted), **Neon** (Postgres, `sslmode=require`, pooled), **Cloudflare Pages** (static SPA), **AWS S3** (images, **private bucket + presigned URLs**, `decisions/0011`) — all in **`eu-central-1` (Frankfurt)**, nearest to Lagos, with the API + DB co-located.
- **API binds Render's `$PORT`** (falling back to `YIV_ADDR`) — the one code change, in `p-1102`; otherwise the first deploy fails the health check.
- **Domains:** `yiv.toluwalase.me` (SPA) + `api-yiv.toluwalase.me` (API) — subdomains of one registrable domain, so the signed-cookie session stays first-party (`Domain=.toluwalase.me; Secure; SameSite=Lax`).
- **Browser↔API — CORS across the subdomains** (ADR-0008 primary), not a proxy: the API allows `APP_ORIGIN` with credentials; the SPA SDK gains a prod **API base URL** (`VITE_API_URL`), dev keeping the Vite proxy. Chosen over a Cloudflare Pages proxy Function (simpler Pages deploy; the one small code change).
- **CI (GitHub Actions):** on PR + push to `main` — `yiv-server` `build`/`vet`/`test` with a **Postgres service container** (runs the gated integration tests); `yiv-app` `ci`/`build`/`lint`. S3 stays out of CI.
- **CD — prod only:** API deploys on `main` after CI, via a GitHub Actions job behind a **`production` Environment (manual approval)** calling Render's **deploy hook**; the SPA auto-builds on Cloudflare Pages' git integration. Migrations run **on boot** (embedded) — safe for a **single instance**; >1 needs an advisory lock (noted, deferred).
- **Observability — lean:** structured logs + `/healthz` health check + uptime ping; Sentry optional. Metrics/tracing deferred.
- **`TOKEN_ENC_KEY`** is added to the documented prod env (the README omitted it — a v1.5 regression in the docs).

## Consequences

- No app features and no schema change; config lives in the repos (`.github/workflows/`, `render.yaml`, Pages config) and the one SDK base-URL env.
- A single registrable domain is required (owned: `toluwalase.me`). The cookie is sent to all `*.toluwalase.me`; nesting the API as `api.yiv.toluwalase.me` would scope it to YIV only, but that is a second-level subdomain Cloudflare's **free Universal SSL does not cover** (needs paid ACM, or Render served DNS-only) — so the first-level sibling `api-yiv.toluwalase.me` is kept with `COOKIE_DOMAIN=.toluwalase.me`.
- Staging, container images, and autoscaling are deferred follow-ons on the same pipeline.
- Build: Phase 11 — `p-1101` (CI), `p-1102` (API deploy + CD), `p-1103` (SPA deploy + CORS/base-URL), `p-1104` (docs: `DEPLOY.md` + runbook + README fixes + sync).
