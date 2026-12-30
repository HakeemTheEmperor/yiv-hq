# Year-end "wrapped" (future spec)

Deferred to v2. Captured now so the data model stays compatible.

## Idea

At year-end, turn the whole record (roadmap items + their timeline + the record side once it exists) into a personal, shareable recap — the emotional payoff that separates YIV from a brag doc. The WrapUp-style recap format works; YIV's version is developer-flavoured and built from *creation*, not consumption.

## Computed from existing data (no new tables for v0/v1)

All derivable from `roadmap_items` + `item_updates`:

- **Counts** — items planned, done, in progress, dropped; completion rate.
- **By theme** — where the year went (Career vs Open source vs …).
- **Movement** — how many items slipped (forward), how many were pulled in early, net quarter drift. This is why the slip data is recorded faithfully (`decisions/0004`).
- **Cadence** — notes over time (when the year was busy).
- Once the record side lands: PRs merged across projects, projects shipped, jobs worked — the headline numbers.

## Form

An animated, paged reveal (Spotify-Wrapped model) rather than a dashboard. Per-year, revisitable.

## Storage

Derive on the fly in v0/v1. Add a `wrapped_snapshots` cache table only if generation becomes expensive or we want to freeze a year's recap.
