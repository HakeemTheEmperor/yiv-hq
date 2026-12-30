# 8. Deployment & auth topology

- **Status:** accepted
- **Date:** 2026-12-30

## Context

The SPA and the API deploy to **separate hosts** (SPA on a static host like Vercel/Netlify; the Go API separately). That makes the browser talk to the API cross-origin, which affects CORS and — because auth is a cookie (`decisions/0005`) — cookie behaviour. Cross-*site* cookies (`SameSite=None`) are increasingly unreliable as browsers phase out third-party cookies, so the topology has to keep the session cookie **first-party**.

## Decision

- **Prod:** deploy the SPA and API under the **same parent domain** as subdomains — e.g. `app.yiv.app` and `api.yiv.app`. Same registrable domain ⇒ the session cookie is first-party. Cookie: `HttpOnly; Secure; SameSite=Lax; Domain=.yiv.app`. CORS allows the app origin with `credentials`.
- **Dev:** the Vite dev server **proxies** `/api` and `/auth` to the Go server (`http://localhost:8080`), so the browser sees one origin and `SameSite=Lax` works locally.
- **Fallback** (only if the two must live on unrelated domains, e.g. `*.vercel.app` + `*.fly.dev`): third-party cookies won't hold, so switch to **token auth** — the API issues a session token the SPA sends as `Authorization: Bearer <token>`. Prefer the subdomain approach; this is the escape hatch.

## Consequences

- Keeps the simple signed-cookie session viable across hosts.
- Requires owning a domain for prod, and CORS config in both dev (proxy) and prod (allow the app subdomain, `credentials: true`).
- The API sets cookies with the prod `Domain`/`SameSite`/`Secure` from config, relaxed in dev. Documented in `docs/api-contract.md`.
