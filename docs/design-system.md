# Design system reference

Live, browsable: https://claude.ai/artifact/5kGfbM17bDTMtTJM7EajCd
v1 navigation mock (masthead · paper bottom bar · scrolling nameplate · edition picker): https://claude.ai/artifact/PbvzsrGMMMPuLXwdozdNN3
Machine-readable tokens: `design/tokens.json` (keep in sync with the live artifact).
In-repo reference (compiled CSS + the roadmap spread): `design/reference/` — **build `yiv-app` from this**, since the live artifacts can't be opened by tooling.
Direction & rationale: `decisions/0006-editorial-design-system.md`. Navigation decisions: `decisions/0012`.

## Foundations

- **Type** — Fraunces (display: `year`, `numeral`, `title`, `heading`, `lead`) + Libre Franklin (text: `body-lg`, `body`, `meta`, `label`, `button`). Load from Google Fonts:
  `https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,300..600;1,9..144,300..500&family=Libre+Franklin:wght@400;500;600&display=swap`
- **Colour** — semantic tokens across **light and dark**: surfaces (`surface-page/raised/sunken`), ink (`ink`, `ink-secondary`, `ink-muted`), lines (`rule`, `field-border`), accent (`accent` = oxblood, `accent-strong`, `accent-soft`, `on-accent`), and `secondary` (slate, sparing). All meet AA for their stated text/UI use in both themes.
- **Spacing** — 8px scale `space-1`…`space-9`. Large gaps use the fluid helpers (`--space-section`, `--space-block`, `--page-pad`).
- **Radius** — sharp by default; small radii only on interactive things.
- **Breakpoints** — `bp-sm` 640, `bp-md` 1024, `bp-lg` 1280. Display type scales fluidly (`.t-year`…`.t-lead` = `clamp(mobile, viewport, desktop)`).

## Components

Button (primary / secondary / ghost) · Status marker (the rings + the correction mark) · Tag (theme label) · Section header (quarter band) · Entry row · Field.

v1 adds a **record card** (a record entry with an inline image strip whose thumbnails open in a dependency-free modal, plus the "fulfilled a roadmap entry" link) for the journal, a hand-rolled **dropzone** (drag-and-drop upload, per-file progress, preview, delete, and **drag-to-reorder** the thumbnails — persisted via the reorder endpoint, `decisions/0015`), and the navigation components — the **masthead** (desktop), the **paper bottom bar** (mobile, label-only + oxblood correction mark), and the **edition picker** (the creatable `window` from `/api/editions`; sealed editions read-only) — all built on the same tokens. Reference: the v1 navigation mock linked above, and the v1 CSS in `design/reference/components.css`.

v1.6 adds the **select-mode** affordances for bulk operations (`decisions/0020`): a **checkbox + accent "selected" outline** on the entry row and record card, a sticky **selection bar** (the count, select-all-matching / clear, the re-theme and set-status pickers — hidden on a sealed edition — delete, and done) in a raised-surface pill, a dependency-free **confirm dialog** (used before a destructive bulk delete, carrying the count and the synced-reappear caveat), and a bottom **toast** (the undo countdown for a deferred delete, and the self-dismissing result notice). All token-driven; no new dependency.

v2 adds the **wrapped reveal** (`decisions/0021`): a full-screen overlay opened from the edition view, phone-first even on desktop (a centred portrait stage). It reuses the same tokens — Fraunces numerals, paper/ink/oxblood, the correction-mark motif on the plan scene's slips — with two inverted full-bleed panels (a **dark** panel for the headline and rhythm scenes, an **oxblood** panel for the open-source scene) that stay legible in light and dark. A **stories controller** drives segmented progress, auto-advance dwell, tap / keyboard nav, and replay; the **motion engine** does count-ups (rAF ease-out), staggered bar/chip wipes, and a month sparkline, all collapsing to end-states under `prefers-reduced-motion`. The share card exports **client-side to a PNG** (canvas, the page's own fonts rasterized in) — no upload, no public URL. No new dependency.

## How `yiv-app` consumes it

Compile `design/tokens.json` to CSS custom properties (light under `:root`/`[data-theme="light"]`, dark under `[data-theme="dark"]`), add the fluid type utilities, and build the six components as React components. The roadmap spread is already the reference layout for desktop and mobile.
