# 22. Brand mark (v2.5)

- **Status:** accepted
- **Date:** 2026-12-31
- **Repo:** yiv-app (+ `yiv-hq` design reference)

## Context

YIV shipped v0–v2 with a strong editorial system but no logo or icon — the masthead is plain text "YIV" and the favicon is a stand-in. v2.5 gives the identity a mark. Directions were explored on the logo-concepts canvas (wordmark, monogram, pictorial symbols, device + wordmark). Spec: `docs/brand.md`; build source: `design/reference/brand-mark.html`.

## Decision

- **Stay inside the editorial system** (`decisions/0006`): no change to type or colour — the mark is a device, not a rebrand.
- **Wordmark — "YIV" framed by oxblood crop-mark corners** (medium weight), with an optional "YEAR IN VIEW" sublabel. Chosen over a plain wordmark, a Y+IV monogram, and pictorial symbols (quartered-ring, correction-mark, rhythm-bars, forked-Y): the crop frame is editorial/print heritage and reads as "in view / framed" without the generic eye/lens trope.
- **Icon — one mark for app icon + favicon:** an oxblood tile with a paper framed "Y." A filled tile stays legible on any background; it degrades to **"Y" only at ≤20px**. Paper and ink tiles are optional light/dark home-screen variants; oxblood is primary.
- **Oxblood `#8a2432` is the single brand colour** — crop corners on paper, the tile background. On the oxblood tile the frame reverses to paper.
- **Buildable from existing tokens** as CSS/SVG — no custom font or logo asset beyond one small `yiv-icon.svg` (→ PNGs).

## Consequences

- No schema or API change — v2.5 is a frontend + static-asset slice.
- The mark's canonical geometry lives in `design/reference/brand-mark.html`, the build source (like the rest of the design reference).
- The favicon "Y" is outlined/PNG so it doesn't depend on Fraunces loading.
- Build: Phase 10 — `p-1001` (wordmark + icon components into the masthead/nameplate), `p-1002` (favicon + app icon + PWA manifest + metadata), `p-1003` (brand on the wrapped cover + card + export), `p-1004` (docs sync).
