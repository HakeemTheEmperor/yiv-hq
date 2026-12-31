# Brand mark (v2.5)

**Status: shipped** (Phase 10, `build/p-1001`–`p-1004`). As built, with **no material divergence from `decisions/0022`**: the wordmark and icon ship as token-driven components (`YivWordmark` / `YivIcon`) on the masthead, mobile nameplate, and the wrapped cover + card + PNG export; the favicon / app icon / PWA manifest serve the oxblood framed-"Y" tile. Two build notes worth recording: the wordmark's corner **stroke is clamped to ≥1.5px** (scaling `.028× cap` above that) so it survives small sizes; and the icon "Y" is a **constructed stroked path**, not an outlined Fraunces glyph — simpler, legible at 16px, and still font-independent. The static PNGs (180 / 32 / 16 / 192 / 512) are generated from `yiv-app/public/yiv-icon.svg` by `yiv-app/scripts/build-icons.py` (Pillow; a one-off authoring step, outputs committed). The old stand-in favicon is gone.

The YIV identity — a **wordmark** and an **icon**. Rationale: `decisions/0022`. Build source (copy-paste CSS + SVG): `design/reference/brand-mark.html`. Grounded in the editorial system (`decisions/0006`): Fraunces + Libre Franklin, oxblood, paper — the mark is a *device*, not a rebrand. No new colours or type.

## The wordmark

"YIV" in **Fraunces** (weight 500, `opsz` 144, letter-spacing `.02em`), ink `#201c17` on paper, **framed by four crop-mark corners** — printer's registration marks: "the year, framed / in view."

- **Corners:** oxblood `#8a2432`, **medium** weight = **2px** stroke; arm length ≈ **0.16× the cap height** (≈16px on a 44px wordmark); the corners hug a padding box of ≈ `.30× cap-height` vertical / `.45×` horizontal.
- **Sublabel (optional):** "YEAR IN VIEW" in Libre Franklin 500, letter-spacing `.38em`, muted `#6b6256`. Used on the wrapped cover and standalone lockups; dropped in the tight masthead.
- **Reversed** (on ink/dark): wordmark and corners flip to paper `#f4e9df`.
- **One-colour** (stamp/emboss): all-ink `#201c17`, corners included.
- **Size presets:** masthead ≈ 22px; share-card brand ≈ 16px; wrapped cover ≈ 15px kicker form; hero/standalone large. Corner arm + stroke scale with the type (keep stroke ≥1.5px so it survives).

## The icon — app icon **and** favicon (one mark)

A rounded tile with a **paper framed "Y."** One mark for both, because a filled tile stays legible on any background (light/dark home screen, light/dark tab) where a transparent mark would vanish.

- **Primary:** radius ≈ `.22× size`, background **oxblood `#8a2432`**, a centered paper `#f4e9df` "Y" (Fraunces 600) inside **paper crop corners** (the frame reverses to paper on the oxblood tile). Corner arm ≈ `.18× size`, stroke 2–4px scaling with size.
- **Degrades:** full framed-Y down to ~24px; **at ≤20px drop the corners — "Y" only** — so it never muddies at favicon size.
- **Sizes to ship:** 180px (`apple-touch-icon`), 32px and 16px (favicon; 16 is Y-only), plus the PWA manifest set. Source is one `yiv-icon.svg`; the Y should be outlined to a path (or exported to PNG) so the favicon doesn't depend on Fraunces loading.
- **Optional alts** (light/dark home-screen only): paper tile (ink "Y", oxblood corners) and ink tile (paper "Y", light-oxblood `#d8838b` corners). Oxblood is primary everywhere.

## Colours

All already in the tokens (`decisions/0006`, `design/reference/tokens.css`): oxblood `#8a2432` (the single brand colour — crop corners on paper, the tile background), paper `#ebe5d8` / `#f3eee4` / `#f4e9df`, ink `#201c17`, light-oxblood `#d8838b` (on-dark accent).

## Where it goes

- **Masthead + mobile nameplate** — the wordmark (replaces the plain text "YIV").
- **Favicon + app icon + PWA manifest + `<title>`** — the icon.
- **The wrapped** — the wordmark as the brand on the cover scene and the share-card scene, and drawn into the **canvas export** (`shareCard.ts`) so the downloaded PNG carries it.
- **README / deploy chrome** — the wordmark.

## Buildability

The whole identity is **Fraunces + four corner rules** — no custom font, no logo asset to maintain beyond one small `yiv-icon.svg` (→ PNGs). It reproduces in-app as CSS/SVG straight from existing tokens. See `design/reference/brand-mark.html`.

## Build

Phase 10 (`build/BUILD-ORDER.md`): `p-1001` (wordmark + icon components, into the masthead/nameplate), `p-1002` (favicon + app icon + PWA manifest + metadata), `p-1003` (brand on the wrapped cover + card + export), `p-1004` (docs sync).
