# Design

- **`tokens.json`** — the machine-readable design tokens (colour across light/dark, type scale, spacing, radius, shadow, breakpoints). A mirror of the live Claude Design System artifact: https://claude.ai/artifact/5kGfbM17bDTMtTJM7EajCd

`yiv-app` compiles these to CSS custom properties. When the live system changes, update this file so the app and the reference stay in step.

See `../docs/design-system.md` for how the tokens map to components and how the app consumes them.
