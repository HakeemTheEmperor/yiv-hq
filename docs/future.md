# Future directions

Detail and rationale for the longer-horizon slice (**v3**) and the unversioned ideas, captured so the reasoning isn't lost. The numbered slices themselves live in the overview's Staging table.

## v3 — a YIV CLI

Slated as **v3** in the roadmap (overview Staging). A command-line client for the fast-capture paths — e.g. `yiv roadmap add`, `yiv journal add`, `yiv edition new` — for logging work without leaving the terminal. The model is **git × GitHub**: the CLI is a local client, the app + API are the hub, both acting on the same account and the same data.

- **Already compatible.** The API-first design (`decisions/0007`) with the typed `yiv` SDK as the single source of truth makes a CLI just another client of the same endpoints (`POST /api/items`, `/api/records`, `/api/editions`). Nothing architectural has to change to stay ready — this is part of *why* the API is kept clean and complete.
- **The one new decision it forces:** auth for a non-browser client. Today's auth is GitHub OAuth + a browser **session cookie**, which a CLI can't carry. A CLI needs a **YIV-issued credential** — a personal API token or an OAuth device-flow — distinct from the **GitHub** token stored for sync (`docs/github-sync.md`). That's the main thing to design when v3 starts.

## Unversioned ideas

Sync-related future work — scheduled sync, private contributions, and the Tier 2 GitHub App + webhooks — lives in `docs/github-sync.md`.
