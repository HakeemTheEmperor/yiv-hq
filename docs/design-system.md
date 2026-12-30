# Design system reference

Live, browsable: https://claude.ai/artifact/5kGfbM17bDTMtTJM7EajCd
Machine-readable tokens: `design/tokens.json` (keep in sync with the live artifact).
In-repo reference (compiled CSS + the roadmap spread): `design/reference/` — **build `yiv-app` from this**, since the live artifacts can't be opened by tooling.
Direction & rationale: `decisions/0006-editorial-design-system.md`.

## Foundations

- **Type** — Fraunces (display: `year`, `numeral`, `title`, `heading`, `lead`) + Libre Franklin (text: `body-lg`, `body`, `meta`, `label`, `button`). Load from Google Fonts:
  `https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,300..600;1,9..144,300..500&family=Libre+Franklin:wght@400;500;600&display=swap`
- **Colour** — semantic tokens across **light and dark**: surfaces (`surface-page/raised/sunken`), ink (`ink`, `ink-secondary`, `ink-muted`), lines (`rule`, `field-border`), accent (`accent` = oxblood, `accent-strong`, `accent-soft`, `on-accent`), and `secondary` (slate, sparing). All meet AA for their stated text/UI use in both themes.
- **Spacing** — 8px scale `space-1`…`space-9`. Large gaps use the fluid helpers (`--space-section`, `--space-block`, `--page-pad`).
- **Radius** — sharp by default; small radii only on interactive things.
- **Breakpoints** — `bp-sm` 640, `bp-md` 1024, `bp-lg` 1280. Display type scales fluidly (`.t-year`…`.t-lead` = `clamp(mobile, viewport, desktop)`).

## Components

Button (primary / secondary / ghost) · Status marker (the rings + the correction mark) · Tag (theme label) · Section header (quarter band) · Entry row · Field.

## How `yiv-app` consumes it

Compile `design/tokens.json` to CSS custom properties (light under `:root`/`[data-theme="light"]`, dark under `[data-theme="dark"]`), add the fluid type utilities, and build the six components as React components. The roadmap spread is already the reference layout for desktop and mobile.
