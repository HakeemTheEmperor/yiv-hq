# design/reference

The YIV design system captured **in-repo**, because the live design artifacts can't be opened by tooling (or a Claude Code session). This is the pixel-level source to build `yiv-app` from.

- **`tokens.css`** — the compiled tokens as CSS custom properties: `:root`/`[data-theme="light"]` and `[data-theme="dark"]`, the type-style classes, the fluid display utilities, spacing, radius, shadow, breakpoints. The generated form of `../tokens.json`.
- **`components.css`** — the editorial components and layout as plain CSS (buttons, status rings, tag, section header, entry row, field, masthead, legend, marginalia, the correction mark), consuming the token vars. **Port these into `yiv-app`'s CSS Modules.** The file ends with a **v1 block** — the shell nav (masthead, mobile strip + paper bottom bar), the journal record card + image strip, the upload dropzone, and the edition picker (`decisions/0012`, `0014`).
- **`roadmap-reference.html`** — the roadmap spread assembled from the two stylesheets. Open it in a browser; set `data-theme="dark"` on `<html>` for dark mode; resize narrow for the mobile layout (annotations become inset notes).
- **`brand-mark.html`** — the **brand mark** build source (v2.5, `decisions/0022`, `docs/brand.md`): the framed "YIV" wordmark as copy-paste CSS (`.yiv-wordmark`, with reversed/mono/sublabel variants) and the app-icon / favicon as `yiv-icon.svg` (the framed "Y" tile, corners dropped ≤20px, with paper/ink alts).

Keep in step with `../tokens.json` and the live design system. Component naming here matches the design system: `ring--planned/in-progress/done/dropped`, `btn--primary/secondary/ghost`, `slip` (+`slip--pulled` for a pull-in), etc.
