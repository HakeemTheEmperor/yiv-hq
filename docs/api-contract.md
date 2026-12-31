# API contract (v0 roadmap + v1 records + v1.5 GitHub sync + v1.6 bulk ops + v2 wrapped)

The exact HTTP contract between `yiv-app` and `yiv-server`, so each can be built independently. The v0 roadmap endpoints are below; the v1 editions, records, and attachments endpoints, the v1.5 GitHub-sync endpoints, the v1.6 bulk-operation endpoints, and the v2 wrapped endpoint are in the later sections. Endpoint list and rationale: `roadmap-module.md`; model fields: `data-model.md`.

## Conventions

- Base path: API under `/api/*`, auth under `/auth/*`.
- **JSON casing: camelCase** on the wire (Go maps `target_quarter` ↔ `targetQuarter`).
- **Auth:** a signed session cookie (`decisions/0005`, `0008`). Requests send `credentials: 'include'`. Unauthenticated `/api/*` → `401`.
- **CORS:** the API allows the app origin with `credentials: true` (dev via Vite proxy; prod via the app subdomain). See `decisions/0008`.
- **Errors:** non-2xx returns `{ "error": { "code": "string", "message": "string" } }`. Codes: `unauthorized`, `not_found`, `validation`, `forbidden`, `conflict`, `sealed`, `needs_reconnect`, `cooldown`, `internal`.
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

## GitHub sync (v1.5)

Opt-in, per-edition contribution sync (`decisions/0017`, `0018`; flow `0019`). Same conventions (camelCase, cookie auth, `{ error }` envelope). All four require a session.

```jsonc
// Connection
{ "connected": true, "scopes": "read:user", "githubLogin": "octocat",
  "lastSyncedAt": "RFC3339" | null,
  "status": "disconnected|connected|needs_reconnect" }
```

```jsonc
GET    /api/github/connection
// 200 -> Connection   (connected:false + status:"disconnected" when none)

POST   /api/github/connect
// 200 -> { "authorizeUrl": "https://github.com/login/oauth/authorize?..." }
// The SPA navigates there; GitHub returns to /auth/github/callback, which
// stores the token (connect is distinguished from sign-in by a state cookie —
// decisions/0019). No scope widening beyond read:user.

DELETE /api/github/connection
// 204   disconnect (delete the row, best-effort revoke at GitHub); idempotent

POST   /api/github/sync
// body: { "year": 2027 }   (the viewed edition; must already exist)
// 200 -> { "added": 1, "updated": 2, "skipped": 5 }
//        | 404 not_found (no such edition) | 409 needs_reconnect (not connected,
//          or GitHub rejected the token) | 429 cooldown (synced too recently)
```

Sync pulls the year's **merged + open pull requests** and upserts them as `source='github'` records, dedup by `(repo, prNumber)`: refresh GitHub-owned fields, preserve the user's additions, never delete, never touch manual rows (`data-model.md` → v1.5; `decisions/0017`). A `60s` per-user cooldown guards the rate; a GitHub `401` marks the connection needs-reconnect.

## Bulk operations (v1.6)

Per-operation bulk endpoints over the existing item/record data — **no schema change** (`decisions/0020`; spec `docs/bulk-operations.md`). Same conventions; all require a session. A selection is a list of `ids` **xor** a `filter` ("select all matching"), both scoped to the user and the viewed year.

```jsonc
// Result (every bulk endpoint)
{ "done": 32, "skipped": [ { "id": "uuid", "reason": "sealed" } ] }
```

```jsonc
POST /api/items/bulk-delete
// body: { "ids": ["uuid", ...] }  XOR  { "filter": { "quarter"?, "themeId"?, "status"? }, "year"? }
// 200 -> Result   (partial success: rows in a sealed edition are skipped + reported)

POST /api/items/bulk-status
// body: { "ids": ["uuid", ...], "status": "planned|in_progress|done|dropped" }
// 200 -> Result   (all-or-nothing)

POST /api/items/bulk-theme
// body: { "ids": ["uuid", ...], "themeId": 3 }
// 200 -> Result   (all-or-nothing)

POST /api/records/bulk-delete
// body: { "ids": ["uuid", ...] }  XOR  { "filter": { "kind"?, "themeId"?, "source"? }, "year"? }
// 200 -> Result   (partial success; attachment blobs are best-effort cleaned up)

POST /api/records/bulk-theme
// body: { "ids": ["uuid", ...], "themeId": 3 }
// 200 -> Result   (all-or-nothing)
```

- **Delete** is partial success: it deletes the mutable rows and lists the ones it skipped (`reason:"sealed"`); it deletes `source='github'` rows too (they re-appear on the next sync — the app warns first). Record delete collects attachment storage keys first, deletes rows in one transaction (attachments cascade), then best-effort deletes the blobs.
- **Mutations** (set-status, re-theme) are all-or-nothing: a selected row that is not the user's → `403 forbidden`; any row in a sealed edition → `409 sealed`; nothing is written.

## The wrapped (v2)

One read-only endpoint aggregates an edition's records + roadmap into the year-end reveal — **computed on read, no snapshot, no schema change** (`decisions/0021`; spec `docs/wrapped-spec.md`). Same conventions; requires a session. The server decides every scene's `visible` flag and the content state; the client holds no threshold logic.

```jsonc
GET /api/wrapped?year=2026
// ?year= defaults to the current edition; an explicit year that names an
// edition the user never created → 404 not_found; a non-numeric year → 400.
// 200 ->
{
  "year": 2026,
  "editionState": "live",        // live | grace | sealed
  "contentState": "full",        // full | quieter | nothing | future
  "scenes": [                     // omitted for the future / nothing states
    { "id": "cover",    "visible": true, "data": { "year": 2026, "label": "so far" } },
    { "id": "headline", "visible": true, "data": { "moments": 41 } },
    { "id": "themes",   "visible": true, "data": { "top": [ { "slug": "open-source", "name": "Open source", "pct": 34 } ] } },
    { "id": "plan",     "visible": true, "data": { "planned": 12, "done": 8, "completion": 0.67, "slipped": 3, "pulledIn": 1, "netDrift": 2, "dropped": 0 } },
    { "id": "oss",      "visible": true, "data": { "prs": 19, "repos": 7, "topRepo": "django/django" } },
    { "id": "built",    "visible": true, "data": { "projects": 3, "roles": 1, "chips": ["open-source", "developer tooling"] } },
    { "id": "rhythm",   "visible": true, "data": { "months": [3,5,12,0,0,0,0,0,0,0,0,0], "loudest": "March", "quarter": 1 } },
    { "id": "card",     "visible": true, "data": { "done": 8, "prs": 19, "projects": 3, "moments": 41, "topTheme": "Open source" } }
  ]
}
// future -> { "year": 2027, "editionState": "live", "contentState": "future",
//            "message": "2027 hasn't happened yet." }     (no scenes)
// nothing -> { ..., "contentState": "nothing", "message": "Nothing logged …" } (no scenes)
```

- `scenes` is always the full ordered set (`cover`→`card`) with each tagged `visible`; the client renders only the visible ones. Visibility rules: headline needs `moments ≥ WRAPPED_MIN_RECORDS`; themes needs ≥2 tagged themes; plan needs roadmap items; oss needs a GitHub connection **and** ≥1 merged PR; built needs ≥1 project or role; rhythm needs records in ≥3 distinct months; cover + card are always visible.
- `contentState`: `full` when `moments ≥ WRAPPED_FULL_MIN_RECORDS (12)` across `≥ WRAPPED_FULL_MIN_THEMES (2)` themes; `quieter` when at least one content scene is visible but below that bar; `nothing` when none is; `future` for a year ahead of the current one. Thresholds are server env config (defaults in parentheses).
- `rhythm.data.months` is a **12-element array**, January→December, of record counts.
- A record's theme is `coalesce(records.theme_id, fulfilled_item.theme_id)` via the `roadmapItemId` "fulfils" link; untagged records fold into a hidden "other" that still counts toward the theme shares' denominator.
- Share is a **client-side PNG export** of the card scene; there is no public shareable URL and no server upload in v2.
