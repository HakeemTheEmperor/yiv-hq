# Diagrams

- **`yiv-schema.drawio`** — the v0 roadmap database ERD. Five tables (`users`, `roadmaps`, `themes`, `roadmap_items`, `item_updates`) with each relationship in its own colour and crow's-foot cardinality showing the one-to-many direction.

Open at https://app.diagrams.net, the draw.io desktop app, or the "Draw.io Integration" VS Code extension.

Colours:
- blue — `users → roadmaps` (owns)
- green — `roadmaps → roadmap_items` (contains)
- amber — `themes → roadmap_items` (classifies; no cascade)
- purple — `roadmap_items → item_updates` (logs)

v1 adds (`decisions/0010`):
- green — `roadmaps → records` (contains)
- amber — `themes → records` (classifies)
- teal (dashed) — `roadmap_items → records` (fulfils; optional, set null)
- coral — `records → attachments` (has)

Keep this in step with `docs/data-model.md` when the schema changes.
