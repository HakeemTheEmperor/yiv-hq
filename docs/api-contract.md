# API contract (v0 — roadmap)

The exact HTTP contract between `yiv-app` and `yiv-server`, so each can be built independently. Endpoint list and rationale: `roadmap-module.md`; model fields: `data-model.md`.

## Conventions

- Base path: API under `/api/*`, auth under `/auth/*`.
- **JSON casing: camelCase** on the wire (Go maps `target_quarter` ↔ `targetQuarter`).
- **Auth:** a signed session cookie (`decisions/0005`, `0008`). Requests send `credentials: 'include'`. Unauthenticated `/api/*` → `401`.
- **CORS:** the API allows the app origin with `credentials: true` (dev via Vite proxy; prod via the app subdomain). See `decisions/0008`.
- **Errors:** non-2xx returns `{ "error": { "code": "string", "message": "string" } }`. Codes: `unauthorized`, `not_found`, `validation`, `forbidden`, `internal`.
- **Ownership:** every `/api/*` handler scopes to the session user; another user's resource → `404` (not `403`, to avoid leaking existence).

## Resource shapes

```jsonc
// Theme
{ "id": 1, "slug": "career", "name": "Career", "sortOrder": 1 }

// Update (timeline entry)
{ "id": "uuid", "kind": "note|status_change|quarter_change|date_change|edit",
  "body": "string", "fromValue": "3", "toValue": "4", "createdAt": "RFC3339" }

// Item
{ "id": "uuid", "title": "string", "description": "string",
  "theme": { "id": 1, "slug": "career", "name": "Career" },
  "status": "planned|in_progress|done|dropped",
  "targetQuarter": 1, "originalQuarter": 1, "targetDate": "2026-03-15",   // targetDate nullable
  "slipDelta": 0, "sortOrder": 0,
  "createdAt": "RFC3339", "updatedAt": "RFC3339",
  "updates": [ /* Update, newest last */ ] }
```

## Endpoints

```jsonc
GET /api/roadmap?year=2026
// 200 -> { "year": 2026,
//          "quarters": [ { "n": 1, "label": "Q1", "months": "January – March",
//                          "items": [ /* Item */ ] }, ... x4 ] }

GET /api/themes
// 200 -> { "themes": [ /* Theme, sorted */ ] }

POST /api/items
// body: { "title", "description?", "themeId", "targetQuarter", "targetDate?" }
// 201 -> Item   | 400 validation (themeId inactive, date outside quarter, bad quarter)
// On create originalQuarter == targetQuarter.

PATCH /api/items/{id}
// body: any of { "title?", "description?", "themeId?" }
// 200 -> Item   (field edits; records an "edit" update)

POST /api/items/{id}/move
// body: { "targetQuarter?", "targetDate?" }   (at least one)
// 200 -> Item   Writes quarter_change and/or date_change updates in one tx.

POST /api/items/{id}/status
// body: { "status": "planned|in_progress|done|dropped" }
// 200 -> Item   Writes a status_change update.

POST /api/items/{id}/notes
// body: { "body": "string" }
// 201 -> Update (kind "note")

GET /api/items/{id}/updates
// 200 -> { "updates": [ /* Update, chronological */ ] }

POST /api/quarters/{q}/reorder
// body: { "orderedIds": ["uuid", ...] }   (all items in quarter q of the current roadmap)
// 200 -> { "ok": true }   Renumbers sort_order to match.

DELETE /api/items/{id}
// 204

// Auth
GET  /auth/github/login      -> 302 to GitHub
GET  /auth/github/callback   -> sets session cookie, 302 to the app
POST /auth/logout            -> clears the cookie, 204
GET  /api/me                 -> 200 { "id", "githubLogin", "name", "avatarUrl" } | 401
```

## Validation rules (server-enforced)

- `targetQuarter` ∈ 1..4; `targetDate`, if set, falls in that quarter of the roadmap's year.
- `themeId` references an `is_active` theme.
- `reorder.orderedIds` must be exactly the current items of quarter `q` (no adds/drops).
