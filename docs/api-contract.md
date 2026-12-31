# API contract (v0 roadmap + v1 records)

The exact HTTP contract between `yiv-app` and `yiv-server`, so each can be built independently. The v0 roadmap endpoints are below; the v1 editions, records, and attachments endpoints are in the later sections. Endpoint list and rationale: `roadmap-module.md`; model fields: `data-model.md`.

## Conventions

- Base path: API under `/api/*`, auth under `/auth/*`.
- **JSON casing: camelCase** on the wire (Go maps `target_quarter` ↔ `targetQuarter`).
- **Auth:** a signed session cookie (`decisions/0005`, `0008`). Requests send `credentials: 'include'`. Unauthenticated `/api/*` → `401`.
- **CORS:** the API allows the app origin with `credentials: true` (dev via Vite proxy; prod via the app subdomain). See `decisions/0008`.
- **Errors:** non-2xx returns `{ "error": { "code": "string", "message": "string" } }`. Codes: `unauthorized`, `not_found`, `validation`, `forbidden`, `conflict`, `sealed`, `internal`.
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

## Editions (v1)

An edition is one year; the year switcher reads these (`decisions/0013`).

```jsonc
GET /api/editions
// 200 -> { "editions": [ { "year": 2026, "state": "live|grace|sealed", "current": true }, ... ],
//          "window": { "min": 2024, "max": 2036 } }   // min = currentYear-2, max = currentYear+10

POST /api/editions
// body: { "year": 2027 }
// 201 -> { "year": 2027, "state": "live", "current": false }
//        | 400 validation (year outside the window) | 409 { code: "conflict" } (already exists)
```

**Sealing.** Mutating a **sealed** edition's plan → `409 { "error": { "code": "sealed" } }`. Applies to `POST /api/items`, `PATCH /api/items/{id}`, `/move`, `/status`, `/notes`, `/reorder`, `DELETE /api/items/{id}`. Records stay **append-only** on a sealed edition: `POST /api/records` is allowed; `PATCH` / `DELETE` of a pre-seal record → `409 sealed`. `GET /api/roadmap?year=` and `GET /api/records?year=` require an existing edition (else `404`).

## Records & attachments (v1)

Same conventions (camelCase, cookie auth, `{ error }` envelope). `details` is a free-form object echoed as-is per kind.

```jsonc
// Record
{ "id": "uuid", "kind": "job|contribution|project",
  "title": "string", "description": "string",
  "theme": { "id": 2, "slug": "open-source", "name": "Open source" } | null,
  "url": "https://…" | null,
  "occurredOn": "2026-05-09", "endedOn": null,
  "source": "manual|github",
  "roadmapItemId": "uuid" | null,
  "details": { },
  "attachments": [ /* Attachment */ ],
  "createdAt": "RFC3339", "updatedAt": "RFC3339" }

// Attachment
{ "id": "uuid", "recordId": "uuid", "url": "/api/attachments/uuid",
  "contentType": "image/jpeg", "byteSize": 12345, "width": 1600, "height": 1200, "sortOrder": 0 }
```

```jsonc
GET    /api/records?year=2026&kind=&themeId=
// 200 -> { "records": [ /* Record, occurredOn desc */ ] }

POST   /api/records
// body: { "kind", "title", "description?", "themeId?", "url?",
//         "occurredOn", "endedOn?", "roadmapItemId?", "details?" }
// 201 -> Record | 400 validation (bad kind, missing title/occurredOn,
//                 endedOn before occurredOn, roadmapItemId not owned or a
//                 different year, theme inactive)
// Binds to the edition of occurredOn's year (auto-created if within the window).

PATCH  /api/records/{id}        // partial update -> 200 Record   | 409 sealed (pre-seal record)
DELETE /api/records/{id}        // 204 (cascades attachments + their blobs) | 409 sealed

POST   /api/records/{id}/attachments
// multipart/form-data: file=<image>  (JPEG/PNG/WebP, ≤10 MB, ≤12 per record; EXIF stripped)
// 201 -> Attachment
GET    /api/attachments/{id}    // dev: serves bytes; prod: 302 -> presigned S3/R2 URL
DELETE /api/attachments/{id}    // 204

POST   /api/records/{id}/attachments/reorder
// body: { "orderedIds": ["uuid", …] }  (a permutation of the record's attachments)
// 200 -> { "attachments": [ /* Attachment, new order */ ] }
//        | 400 validation (ids not an exact permutation) | 404 not_found
```

`sortOrder` is assigned at upload time (append order) and rewritten by the reorder endpoint; images always render in ascending `sortOrder`. Like upload/delete, reorder is **not** gated by the seal (`decisions/0015`).
