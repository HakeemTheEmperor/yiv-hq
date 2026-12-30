# 12. v1 front end — the shell, the journal, uploads

- **Status:** accepted
- **Date:** 2026-12-30
- **Repo:** yiv-app

## Context

v1 adds a second main surface (the Journal) beside the Roadmap, plus image uploads and the record↔roadmap link.

## Decision

- **App shell & navigation:** two sections — **Roadmap | Journal** — switched differently per breakpoint, so each surface gets the right ergonomics (mockup: the "YIV v1 navigation" design canvas).
  - **Desktop:** a **masthead** carrying the brand, the sections top-right (a quiet oxblood underline marks the open one — no pill), and the **year as the edition** — large Fraunces numerals with `‹ ›` carets. No sidebar.
  - **Mobile:** a slim **sticky strip** (wordmark + compact year) over the content, and a **paper bottom bar** — flush to the edge, hairline top rule, **labels only** (no icons), the open section marked by a 2px oxblood **correction mark**. Deliberately not frosted glass and not floating. The big year rides in as a **scrolling nameplate hero** that scrolls away; the compact year in the strip then takes over.
- **Year / editions:** the year switcher scopes both surfaces and sets up the wrapped; the year lives in app context/route. Tapping the year opens the **edition picker** (switch, Start next year, backfill, within the reachable window). Full rules: `decisions/0013`.
- **Journal:** reverse-chronological, grouped by month, with **kind and theme filters**. Records render as a record card with an inline **image strip** (click → a simple modal; no lightbox dependency).
- **Uploads:** through the API (`decisions/0011`) via a **hand-rolled drag-and-drop dropzone** (no new dependency), with progress through a TanStack Query mutation. Previews, reorder, and delete in the record form.
- **Record form:** create/edit with `kind`, `occurred_on`, optional `theme`, `url`, the kind-specific `details`, and an optional **"fulfils" picker** that links the record to a roadmap item (`roadmap_item_id`).
- **SDK:** gains `yiv.records.*` (`list` with filters, `create`, `update`, `remove`), `yiv.attachments.*` (`upload`, `remove`), and `yiv.editions.*` (`list`, `create`), with a small `upload()` multipart helper alongside the JSON `request()`.

## Consequences

- Reuses v0's CSS Modules + tokens, dnd-kit, React Query, and the editorial components.
- The year switcher and the fulfils picker both exist to make the wrapped's planned-vs-did story real from day one.
- Design system extends with a record card + image strip (`docs/design-system.md`); the bottom bar, masthead and edition picker are new navigation components.
