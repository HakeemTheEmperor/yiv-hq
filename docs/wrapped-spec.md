# Wrapped (v2) spec

**Status: shipped** (v2, Phase 9 — `build/p-901`–`p-905`). The endpoint is live at `GET /api/wrapped` (`docs/api-contract.md`); the frontend reveal, scenes, motion engine, and client-side card export are in `yiv-app`. **No divergence from `decisions/0021`** — the eight scenes, live always-on availability, the three content states, compute-on-read, and client-side-only share all shipped as designed; this doc is the reconciled spec, so no follow-on ADR was needed.

The year-end **wrapped** — the record + roadmap turned into an animated, phone-first reveal. Rationale: `decisions/0021`. Design reference: the storyboard + motion preview built in chat (editorial/almanac look — Fraunces + Libre Franklin, paper/ink/oxblood, the correction-mark motif).

## As built — notes from the implementation

- **Thresholds** (server env, defaults): `WRAPPED_FULL_MIN_RECORDS=12`, `WRAPPED_FULL_MIN_THEMES=2`, `WRAPPED_MIN_RECORDS=3` — the planned defaults, unchanged.
- **`rhythm.data.months`** shipped as a **12-element count array** (January→December), which the frontend draws as the month sparkline.
- **Scene payloads** are the camelCase shapes in `docs/api-contract.md` → "The wrapped (v2)"; the server always returns the full ordered scene set tagged `visible`, and omits `scenes` (with a `message`) for the `future` / `nothing` states.
- **Share** is a canvas PNG export of the card, drawn from the live theme tokens and the page's loaded fonts — no upload, no network call for the export, no public URL.

**No schema change.** Every scene computes from existing tables — `records`, `roadmap_items`, `item_updates`, `themes` (`docs/data-model.md`). v2 is a read-only aggregation endpoint plus the frontend experience; it adds no capture.

## Shape & availability — live, always-on

Modeled on Apple Music Replay (live) rather than Spotify Wrapped (locked annual drop): the wrapped is available year-round, not hidden until December.

- Availability is derived from the **edition lifecycle** (`decisions/0013`), not a separate flag:
  - **live / grace edition** → a **preview** wrapped, labelled "`{year}` so far" (in-progress).
  - **sealed edition** → the **final** wrapped.
  - **future year** (an edition created ahead) → closed: "`{year}` hasn't happened yet."
- **Entry point:** a "View your wrapped" control on the edition view, always present — it shows whichever state applies for that edition.

## Content states — by how much signal the year has

The preview naturally graduates through these as the year fills; they are not only for sparse years.

- **nothing-to-wrap** — no content scene (2–7) qualifies: **skip the reveal**, show one warm card inviting the user to start logging (or pointing at next year).
- **quieter** — at least one content scene qualifies but below the full bar: the reveal with only its visible scenes, cover framed as "a quieter year."
- **full** — **≥12 records across ≥2 themes**: the full reveal.

Thresholds are **config constants** (start conservative, tune later): `WRAPPED_FULL_MIN_RECORDS=12`, `WRAPPED_FULL_MIN_THEMES=2`, `WRAPPED_MIN_RECORDS=3`.

## Compute — on read, no snapshot

`GET /api/wrapped?year=` **aggregates on read**, every call. **No snapshot/materialized table**: because `records` stay append-only even after an edition seals (GitHub sync, late additions — `decisions/0013`), a frozen snapshot would drift anyway. The plan numbers are naturally stable because `roadmap_items` freeze on seal.

The endpoint returns the scenes in order, each tagged `visible`, plus meta. The frontend renders the visible scenes; it holds no threshold logic.

## The scenes — data source + visibility rule

Each scene's headline strings are **data-filled templates**, not fixed copy (`{N}`, `{topTheme}`, `{month}`, `{repo}`). Sample values below are from the storyboard, not literal strings.

1. **Cover** — `{year}` + edition label ("2026" or "2026 so far"). *Visible:* always.
2. **Headline — "{N} moments of work"** — `N = count(records)` in the edition. *Visible:* `N ≥ WRAPPED_MIN_RECORDS`.
3. **Themes — "Mostly {topTheme}"** — distribution of records by theme, where each record's theme = `coalesce(records.theme_id, fulfilled_item.theme_id)` via the `roadmap_item_id` "fulfils" link; untagged records fold into a hidden "other"; show the top themes with share %. *Visible:* ≥2 themes with a non-trivial share.
4. **Plan vs reality** *(signature)* — `planned = count(items where status != 'dropped')`; `done = count(status = 'done')`; `completion = done / planned`. Slips from `SlipDelta() = target_quarter − original_quarter`: `slipped = count(delta > 0)`, `pulledIn = count(delta < 0)`, `netDrift = sum(delta)`; `dropped = count(status = 'dropped')` surfaced as its own small line if any. *Visible:* the edition has roadmap items (`planned > 0`).
5. **Open-source trail — "{prs} pull requests merged"** — `prs = count(records where kind='contribution' and details->>'state'='merged')`; `repos = count(distinct details->>'repo')`; `topRepo = mode(details->>'repo')`. *Visible:* a `github_connections` row exists **and** `prs ≥ 1` (otherwise skipped silently — no tease).
6. **What you built — "{projects} projects built"** — `projects = count(kind='project')` (copy is "**built**", not "shipped" — records carry no shipped flag); `chips` = distinct themes / `details->>'stack'` of those projects; `roles = count(kind='job')`. *Visible:* `projects ≥ 1 or roles ≥ 1`; the role line renders only if `roles ≥ 1`.
7. **Rhythm — "{month}, busiest in {quarter}"** — histogram of records by `month(occurred_on)`; `loudestMonth = argmax`; busiest quarter named. *Visible:* records span **≥3 distinct months**.
8. **Share card** — pulls the computed stats (items done, PRs merged, projects built, moments); each cell renders only if its data is present. *Visible:* always, when any wrapped shows.

## Share

Client-side **image export of the card** only (e.g. canvas render → PNG download). **No public shareable URL** in v2 — a public page is a new hosting/privacy surface, deferred.

## Out of scope (v2)

- No new data capture — scenes that can't be fed from existing records/items self-skip.
- No public share links; no scheduled/background recompute (compute-on-read).
- No snapshot table.

## API contract

`GET /api/wrapped?year={year}` → `200` (under `requireUser`; `?year=` defaults to the current edition):

```jsonc
{
  "year": 2026,
  "editionState": "live",          // live | grace | sealed
  "contentState": "full",          // full | quieter | nothing | future
  "scenes": [
    { "id": "cover",    "visible": true,  "data": { "year": 2026, "label": "so far" } },
    { "id": "headline", "visible": true,  "data": { "moments": 41 } },
    { "id": "themes",   "visible": true,  "data": { "top": [{ "slug": "open-source", "name": "Open source", "pct": 34 }, ...] } },
    { "id": "plan",     "visible": true,  "data": { "planned": 12, "done": 8, "completion": 0.67, "slipped": 3, "pulledIn": 1, "netDrift": 2, "dropped": 0 } },
    { "id": "oss",      "visible": true,  "data": { "prs": 19, "repos": 7, "topRepo": "django/django" } },
    { "id": "built",    "visible": true,  "data": { "projects": 3, "roles": 1, "chips": ["open-source", "developer tooling", "side project"] } },
    { "id": "rhythm",   "visible": true,  "data": { "months": [3,5,12,...], "loudest": "March", "quarter": 1 } },
    { "id": "card",     "visible": true,  "data": { "done": 8, "prs": 19, "projects": 3, "moments": 41, "topTheme": "Open source" } }
  ]
}
```

- `contentState: "future"` → `scenes` omitted; a `{ "message": "2027 hasn't happened yet." }`.
- `contentState: "nothing"` → `scenes` omitted; a fallback prompt payload.
- `api-contract.md` gets this endpoint at the **p-905 docs sync** (kept here during planning, like `github-sync.md` / `bulk-operations.md` held theirs).

## Build

Phase 9 (`build/BUILD-ORDER.md`):
- `p-901` — Wrapped aggregation endpoint (`GET /api/wrapped`).
- `p-902` — Frontend: wrapped SDK + hook, reveal shell & entry point (state machine + scene ordering).
- `p-903` — Frontend: the eight scenes + motion engine (count-ups, bar wipes, transitions, reduced-motion, tap / auto-advance).
- `p-904` — Frontend: shareable card image export.
- `p-905` — Docs sync (end of Phase 9 — v2 shipped).
