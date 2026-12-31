# DEPLOY — YIV production runbook (v2.6)

How YIV is deployed and operated. The *why* is in `decisions/0023` (pipeline) and
`decisions/0008` (topology); the design is `docs/deployment.md`. This file is the
**operator's** walkthrough: the one-time setup the pipeline assumes, then the
ongoing flow and the runbook.

**Live:** SPA `https://yiv.toluwalase.me` · API `https://api-yiv.toluwalase.me`.

**Topology.** React SPA on **Cloudflare Pages**, Go API on **Render** (free),
Postgres on **Neon** (free), images in a private **AWS S3** bucket (presigned
URLs through the API). API, DB, and bucket all in **`eu-central-1` (Frankfurt)**.
The two hosts are subdomains of one registrable domain (`toluwalase.me`), so the
session cookie is first-party (`Domain=.toluwalase.me; Secure; SameSite=Lax`).

```
  Browser ──https──> yiv.toluwalase.me        (Cloudflare Pages: static dist/)
     │  fetch /api,/auth  (credentials: include, CORS)
     └──https──────────> api-yiv.toluwalase.me (Render: Go binary)
                                │
                                ├─ Postgres ──> Neon (sslmode=require, pooled)
                                └─ images ────> AWS S3 (private, presigned)
```

---

## 1. One-time setup

Do these once, in roughly this order. Nothing here is committed — secrets live
in the hosts' env stores and in GitHub Actions secrets.

### 1.1 Domain (Cloudflare DNS for `toluwalase.me`)

Two first-level subdomains (kept first-level so Cloudflare's **free Universal
SSL** covers them — a second-level `api.yiv.…` would need paid ACM; see
`decisions/0023`):

- `yiv` → the Cloudflare Pages project (added automatically when you attach the
  custom domain in Pages).
- `api-yiv` → the Render service (a CNAME to the Render-provided target, added
  when you attach the custom domain in Render).

### 1.2 Neon (Postgres)

1. Create a project in **eu-central-1**.
2. Copy the **pooled** connection string; ensure `?sslmode=require`.
3. That string is `DATABASE_URL` for Render (below). The API migrates on boot —
   no manual schema step.

### 1.3 AWS S3 (images)

1. Create a **private** bucket in `eu-central-1` (no public access, no static
   hosting — objects are served via presigned URLs through the API,
   `decisions/0011`).
2. Create an IAM user with `s3:GetObject`/`PutObject`/`DeleteObject` on that
   bucket; keep its access key + secret.
3. These become `S3_BUCKET`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`,
   `S3_REGION=eu-central-1`. **No** `S3_PUBLIC_BASE`.

### 1.4 GitHub OAuth app (production)

A **separate** app from local dev:

- Homepage: `https://yiv.toluwalase.me`
- Authorization callback: `https://api-yiv.toluwalase.me/auth/github/callback`
- Keep the Client ID + secret → `GITHUB_CLIENT_ID` / `GITHUB_CLIENT_SECRET`.

### 1.5 Render (API)

1. New **Blueprint** from the `yiv-server` repo — it reads `render.yaml` (web
   service, native Go build, region frankfurt, free plan, health check
   `/healthz`, `autoDeploy: false`).
2. Set the dashboard env (the `sync: false` keys in `render.yaml`, plus the
   literal ones are already applied):
   - `DATABASE_URL` (Neon pooled, `sslmode=require`)
   - `SESSION_SECRET` — `openssl rand -hex 32`
   - **`TOKEN_ENC_KEY`** — `openssl rand -base64 32` (AES-256-GCM key for GitHub
     token encryption, `decisions/0018`; **without it connect/sync fails**)
   - `GITHUB_CLIENT_ID` / `GITHUB_CLIENT_SECRET` (prod OAuth app)
   - `S3_BUCKET`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`
   - (already literal in `render.yaml`: `YIV_BASE_URL`, `APP_ORIGIN`,
     `COOKIE_DOMAIN`, `STORAGE_BACKEND=s3`, `S3_REGION`)
   Render injects `$PORT`; the server binds it (falls back to `YIV_ADDR`).
3. Attach the custom domain `api-yiv.toluwalase.me` (TLS auto).
4. Copy the service's **Deploy Hook** URL.

### 1.6 Cloudflare Pages (SPA)

1. New Pages project from the `yiv-app` repo — build `npm run build`, output
   `dist/`. The `public/_redirects` (`/* /index.html 200`) gives the SPA
   fallback for deep links.
2. Build env var: **`VITE_API_URL=https://api-yiv.toluwalase.me`** (inlined into
   the bundle at build time; empty in dev keeps the Vite proxy).
3. Attach the custom domain `yiv.toluwalase.me` (TLS auto).

### 1.7 GitHub Actions — CD gate

In the **`yiv-server`** repo:

- **Secret** `RENDER_DEPLOY_HOOK` = the Render deploy-hook URL from 1.5.
- **Environment** `production` with **required reviewers** (you) — this is the
  manual-approval gate `deploy.yml` waits on.

### 1.8 Branch protection (both repos)

Protect `main`; require the **CI** check (`build-test` for the server,
`build-lint` for the app) to pass before merge. CI (`ci.yml`) runs on every PR.

---

## 2. The ongoing flow

1. Work on a branch → open a PR. **CI** runs (`go build/vet/test` against a
   Postgres service; `npm ci/build/lint`).
2. Merge to `main` once CI is green.
3. **SPA:** Cloudflare Pages auto-builds `main` and deploys `dist/`.
4. **API:** `deploy.yml` fires on the CI workflow completing successfully on
   `main`, then **waits for your approval** on the `production` environment.
   Approve → it POSTs the Render deploy hook → Render builds the binary and
   deploys; **migrations apply on boot** (idempotent).

> Single instance (free plan). Boot-time migration is safe for one instance; if
> you ever scale to >1, add a Postgres advisory lock around the migrate step
> first (`decisions/0023`).

### Prod smoke test (after a deploy touching auth/storage)

1. `curl https://api-yiv.toluwalase.me/healthz` → `ok`.
2. Load `https://yiv.toluwalase.me`; hard-refresh a deep link (e.g. `/journal`)
   — it should resolve (SPA fallback).
3. **Sign in with GitHub** — confirms the callback, the cookie
   `Domain`/`Secure`/`SameSite`, and CORS.
4. Create a record **with an image** — confirms the S3 path (CI never exercises
   it).
5. **Connect GitHub + Sync {year}** — confirms `TOKEN_ENC_KEY`.
6. Open the **wrapped**.

---

## 3. Runbook

**Deploy** — merge to `main`, approve the `production` job. (Manual re-deploy:
re-run `deploy.yml`, or click Deploy in Render.)

**Roll back** — in Render, open the service's **Events/Deploys** and
**Redeploy** a previous successful build. (The SPA: re-deploy a prior Pages
deployment, or revert the commit and let Pages rebuild.) Watch for schema: a
roll back does **not** reverse a migration — migrations are additive, so an older
binary runs against the newer schema; avoid rolling back across a destructive
migration.

**Rotate a secret** — set the new value in Render's env (or the GitHub secret for
`RENDER_DEPLOY_HOOK`) and redeploy. **Caution:** rotating **`TOKEN_ENC_KEY`**
makes every stored GitHub token undecryptable — users must reconnect GitHub
(single static key, no rotation scheme in v1.5). Rotating `SESSION_SECRET` logs
everyone out.

**Check health** — `GET /healthz` (Render's health check + an external uptime
ping). Render's logs are structured request logs. First hit after idle is a
~50s cold start (free plan) — expected, not an incident.

**If sign-in breaks** — check, in order: the prod OAuth app's callback URL;
`APP_ORIGIN` exactly matches the SPA origin (CORS reflects only an exact match);
`YIV_BASE_URL` is `https://` (so `Secure` cookies are set); `COOKIE_DOMAIN` is
`.toluwalase.me`. A CORS or cookie error shows in the browser console.

**If connect/sync breaks** — almost always `TOKEN_ENC_KEY` missing or changed
(`409 needs_reconnect` after a rotation → users reconnect).

---

## 4. Out of scope (v2.6)

Staging environment, container images, autoscaling, metrics/tracing dashboards,
blue-green/canary. All deferred follow-ons on the same pipeline (`decisions/0023`).
