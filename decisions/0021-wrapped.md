# 21. The wrapped (v2)

- **Status:** accepted
- **Date:** 2026-12-31
- **Repo:** yiv-server, yiv-app

## Context

v2 turns the year's record + roadmap into an animated, phone-first year-end reveal. The design (8 scenes, editorial look) was storyboarded and prototyped in chat. Spec: `docs/wrapped-spec.md`. The open questions were availability (locked vs live), handling of thin/empty years, and whether the data model can feed every scene.

## Decision

- **Availability — live, always-on** (Apple Music Replay model, not Spotify's locked drop): derived from the **edition lifecycle** (`decisions/0013`), not a new flag. Live/grace edition → a **preview** ("`{year}` so far"); sealed → the **final** wrapped; a future edition → closed. Entry point: a "View your wrapped" control on the edition view.
- **Content states — `full` / `quieter` / `nothing-to-wrap`**, chosen by signal; the preview graduates through them as the year fills. `nothing-to-wrap` **skips the reveal** for a warm "start logging" card. Thresholds are config constants (`WRAPPED_FULL_MIN_RECORDS=12`, `WRAPPED_FULL_MIN_THEMES=2`, `WRAPPED_MIN_RECORDS=3`).
- **Scenes self-skip** on their own data rule (`{ visible }` per scene), so any trimmed arc stays coherent — e.g. the open-source scene is hidden unless a GitHub connection has ≥1 merged PR; plan-vs-reality needs roadmap items.
- **Compute on read — no snapshot table.** Because `records` stay append-only after an edition seals (`decisions/0013`), a frozen snapshot would drift; the plan numbers are stable anyway because items freeze. `GET /api/wrapped?year=` aggregates live and returns `{ year, editionState, contentState, scenes[] }`; the frontend holds no threshold logic.
- **No schema change.** All scenes derive from `records` / `roadmap_items` / `item_updates` / `themes`. The theme split inherits a record's theme from the item it fulfils (`coalesce(records.theme_id, item.theme_id)`); "projects **built**" (copy) reflects that records carry no shipped flag.
- **Share — client-side card image export only.** No public shareable URL in v2 (a new hosting/privacy surface, deferred).

## Consequences

- No new tables, columns, or capture — v2 is a read-only aggregation endpoint + the frontend reveal.
- The same endpoint serves the live preview and the final wrapped; sealing changes the data it reads, not the code path.
- A public, link-shareable wrapped and a "one to remember" / photo scene remain future work.
- Build: Phase 9 — `p-901` (aggregation endpoint), `p-902` (SDK + reveal shell + entry point), `p-903` (scenes + motion engine), `p-904` (card image export), `p-905` (docs sync).
