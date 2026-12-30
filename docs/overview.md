# YIV — overview

## The problem

At the end of a year it's hard to remember everything you did. YIV fixes that by letting you record things *as they happen* and planning the year alongside — so December isn't an archaeology dig.

## What it holds

1. **Records of work** — jobs you work on, open-source projects you contribute to, projects you build.
2. **A roadmap** — the year planned in advance and *edited as it goes*: items move, slip, get done or dropped, and accumulate dated notes.
3. **A year-end "wrapped"** — the whole record turned into something worth looking back on.

## Staging

YIV is built in slices so each is usable on its own.

| Slice | Scope | Status |
|---|---|---|
| **v0** | The **roadmap module**: plan the year by quarter, add/edit/move items, log updates, see slips. | In build |
| v1 | The **record side**: jobs / contributions / projects, with image uploads (the journal feel). | Planned — specced (`build/p-4xx`–`p-6xx`) |
| v1.5 | **GitHub auto-sync**: pull contributions from the GitHub API so they log themselves. | Designed, deferred |
| v2 | The **wrapped**: the animated year-end reveal, computed from the record + roadmap. | Specced, deferred |

v0 deliberately ships the *recorder*, not the sync engine or the wrapped — those benefit from not being rushed, and there's no full year of data to wrap until December anyway.

## The pieces

- `yiv-server` — Go API (pgx + Postgres, GitHub OAuth).
- `yiv-app` — TypeScript SPA (React + Vite), the editorial UI.
- `yiv-hq` — this repo: decisions, docs, diagrams, design, skills.

See `docs/roadmap-module.md` for the v0 spec, `docs/data-model.md` for the schema, and the `decisions/` folder for the *why* behind each major call.
