# Roadmap module (v0 spec)

The one slice we build first. UI reference: the editorial roadmap spread — https://claude.ai/artifact/3zmPmKukFJ6hzMF98ByTV6

## What it does

Plan a year as a roadmap and edit it as the year goes. The year reads as an editorial spread: quarters as sections, items as entries, dated notes in the margin, and a correction mark when a plan moves.

## Concepts

- **Year / roadmap** — one per user per year. v0 shows the current year.
- **Quarter** — Q1–Q4, the primary placement. Each is a section with a big numeral and its months.
- **Item** — title, description, a required **theme** (one of nine), a **status**, a target quarter, an optional target date, and a manual sort position.
- **Status** — `planned` → `in_progress` → `done`, or `dropped`. Manual. Encoded by ring **shape** (open → part-filled → filled) plus a status word.
- **Update** — a dated note you add as the year goes (marginalia), or an automatic change-log entry when something moves.
- **Slip / correction** — when `target_quarter` differs from `original_quarter`, show the correction mark (struck old → new in oxblood for a forward slip; a quieter marker for a pull-in).

## Themes (seeded, fixed)

Career · Open source · Side project · Craft · Learning · Health · Finances · YIV · Faith

## Interactions

- Add / edit / delete an item.
- Move an item to another quarter (records a `quarter_change`), or change its date / status (records the matching change).
- Add a dated note to an item.
- **Drag-reorder** items within a quarter (renumber `sort_order` on drop).

## API sketch (Go server → JSON)

Exact request/response shapes, status codes, and the error envelope: `docs/api-contract.md`.

```
GET    /api/roadmap?year=YYYY         current user's roadmap, items grouped by quarter, with themes
GET    /api/themes                    the nine themes
POST   /api/items                     create { title, description, theme_id, target_quarter, target_date? }
PATCH  /api/items/{id}                edit fields
POST   /api/items/{id}/move           { target_quarter?, target_date? }  → updates + change row
POST   /api/items/{id}/status         { status }                        → updates + change row
POST   /api/items/{id}/notes          { body }                          → note row
GET    /api/items/{id}/updates        the item's timeline
POST   /api/quarters/{q}/reorder      { ordered_ids: [...] }
DELETE /api/items/{id}

GET    /auth/github/login
GET    /auth/github/callback
POST   /auth/logout
```

## Out of v0

Records (jobs / contributions / projects), image uploads, GitHub sync, and the wrapped. The data model leaves room for all of them (`docs/data-model.md`).
