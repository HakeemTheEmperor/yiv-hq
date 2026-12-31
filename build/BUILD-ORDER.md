# YIV build order

The **total** build order across `yiv-server` and `yiv-app`, as numbered steps grouped into phases. Each step is a file `build/p-<NNN>.md`. The hundreds digit is the phase: `p-0xx` = phase 0, `p-1xx` = phase 1, and so on (phase 10 uses `p-10xx`, phase 11 `p-11xx`).

## Status convention

Every step file carries a `**Status:**` line — one of `todo`, `in-progress`, `done`. That line is the single source of truth for progress. The `next-task` skill advances it; the `end-phase` skill verifies a phase against the real repos.

Each step file also ends with a `## Commit` section — a ready-to-paste commit message outlining what that step does. `next-task` surfaces it when the step finishes.

The **final step of each v1/v1.5/v1.6/v2/v2.5/v2.6 phase (4-11) is a docs sync** (`p-404`, `p-504`, `p-602`, `p-705`, `p-803`, `p-905`, `p-1004`, `p-1104`): reconcile `yiv-hq`'s docs, ERD, and design reference with what the phase actually built before the next phase starts, so the repo always matches the running product. (The v0 phases 0-3 shipped before this convention and have no separate sync step.)

## Phases & steps

### Phase 0 — Foundations
- `p-001` — Scaffold yiv-server (Go)
- `p-002` — Schema, migrations & seed
- `p-003` — Scaffold yiv-app (React + Vite + TS) + tokens → CSS

### Phase 1 — Backend API
- `p-101` — Domain models + pgx store
- `p-102` — GitHub OAuth + sessions
- `p-103` — HTTP handlers + routes

### Phase 2 — Frontend
- `p-201` — Client SDK + data hooks + auth flow
- `p-202` — Design-system components (React)
- `p-203` — Roadmap view (read)
- `p-204` — Interactions (add / edit / move / notes / reorder)

### Phase 3 — Ship (v0)
- `p-301` — States, responsive, light/dark, run & deploy

### Phase 4 — Records backend (v1)
- `p-401` — Records + editions schema, models, store & service
- `p-402` — Blob storage + image upload
- `p-403` — Records, attachments & editions HTTP API
- `p-404` — Docs sync (end of Phase 4)

### Phase 5 — Records frontend (v1)
- `p-501` — Records SDK + data hooks
- `p-502` — App shell, navigation, year switcher & journal view
- `p-503` — Record create/edit + image upload UI
- `p-504` — Docs sync (end of Phase 5)
- `p-505` — Attachment reorder (endpoint + dropzone) — follow-on after the sync; re-syncs its own docs

### Phase 6 — Ship (v1)
- `p-601` — States, responsive, R2 wiring, run & deploy
- `p-602` — Docs sync (end of Phase 6 — v1 shipped)

### Phase 7 — GitHub sync (v1.5)
- `p-701` — GitHub connection + token storage
- `p-702` — GraphQL sync service (SyncYear)
- `p-703` — Connect / sync / disconnect API
- `p-704` — Frontend: connect, Sync button, synced marker
- `p-705` — Docs sync (end of Phase 7 — v1.5 shipped)

### Phase 8 — Bulk operations (v1.6)
- `p-801` — Bulk endpoints (items + records)
- `p-802` — Frontend: select-mode, action bar, undo-toast delete
- `p-803` — Docs sync (end of Phase 8 — v1.6 shipped)

### Phase 9 — The wrapped (v2)
- `p-901` — Wrapped aggregation endpoint (`GET /api/wrapped`)
- `p-902` — Frontend: wrapped SDK + hook, reveal shell & entry point
- `p-903` — Frontend: the eight scenes + motion engine
- `p-904` — Frontend: shareable card image export
- `p-905` — Docs sync (end of Phase 9 — v2 shipped)
- `p-906` — Share reachable at the end of the reveal — follow-on after the sync (UX fix from review); no docs change

### Phase 10 — Brand mark (v2.5)
- `p-1001` — Brand mark components (wordmark + icon) + masthead/nameplate
- `p-1002` — Favicon, app icon & PWA manifest
- `p-1003` — Brand on the wrapped (cover, card & export)
- `p-1004` — Docs sync (end of Phase 10 — v2.5 shipped)

### Phase 11 — Deployment (v2.6)
- `p-1101` — CI workflows (both repos)
- `p-1102` — API deploy (Render) + gated CD
- `p-1103` — SPA deploy (Cloudflare Pages) + CORS / base-URL
- `p-1104` — Deploy docs, runbook & README fixes (end of Phase 11 — v2.6 shipped)

## How to use

- **"next task"** → the `next-task` skill (`skills/next-task/`) finds the first step whose dependencies are `done` and starts it.
- **"end phase N"** → the `end-phase` skill (`skills/end-phase/`) checks every step in phase N actually passes its acceptance checks, not just its Status line.

## Progress log

- **2026-12-30 — Phase 0 (Foundations) complete.** Verified against the real
  repos: `yiv-server` `go build`/`go vet` clean and `GET /healthz` → 200
  (p-001); migrations run against Postgres creating all 5 tables + seeding 8
  themes, idempotent on re-run (p-002); `yiv-app` `npm run build` clean,
  `tokens.json` compiles to `tokens.css` with paper background, Fraunces
  `.t-year` heading, and a dark override (p-003). Next: `p-101`.
- **2026-12-30 — Phase 1 (Backend API) complete.** Verified against the real
  repo: `go build`/`go vet` clean; unit tests pass (fake-store `Move` → slip +
  quarter_change, p-101; OAuth callback creates a user, session set/get, tamper
  rejected, logout clears, p-102); integration smoke round-trips
  user→roadmap→item→update grouped by quarter against Postgres (p-101); and a
  live server exercises every API endpoint (p-103) — unauthenticated `/api/*` →
  401, create/list/move(slip+quarter_change)/note/reorder return the documented
  camelCase shapes, bad themeId → 400 validation, missing item → 404 not_found,
  CORS preflight for the app origin. Next: `p-201`.
- **2026-12-30 — Phase 2 (Frontend) complete.** Verified against the real repo:
  `npm run build` (tsc + Vite) clean; the `yiv` SDK covers every API-contract
  endpoint with `YivError` + credentialed fetch (p-201); all six design-system
  components present, token-driven, both theme palettes bundled (p-202); and a
  live run through the Vite dev proxy confirms the flow — unauthenticated
  `/api/me` → 401, `/auth/github/login` → 302 to GitHub, the roadmap renders
  grouped-by-quarter from `/api/roadmap` with the correction mark on a slip
  (p-203), and drag-reorder persists across a refetch (p-204). (No browser tool
  in this environment, so component pixels/drag were verified via build + the
  data-layer behaviours, not screenshots.) Next: `p-301`.
- **2026-12-30 — Phase 3 (Ship) complete. v0 done.** Verified against the real
  repos: both deployable artifacts build clean — `npm run build` → `dist/`
  (SPA) and `go build -o bin/yiv` → a single static binary with migrations
  embedded; `go vet` clean. States are in the interface's voice, not raw gaps —
  a `StateNote` component drives roadmap loading/error (error offers a retry),
  quarters invite the first entry and surface reorder failures, and both forms
  already show mutation errors (p-301). A11y: a global
  `prefers-reduced-motion: reduce` block (covers dnd-kit) plus `:focus-visible`
  rings and `role`/`aria-busy` on state regions; layout is fluid with a 640px
  breakpoint and the light/dark choice persists (both palettes bundled). Run &
  seed: `compose.yaml` (local Postgres) + `scripts/seed.sql` + Makefile
  `db`/`db-down`/`seed`/`dev`; a live run (`make db` → server migrate → seed
  applied twice, idempotent) produced the demo roadmap with the Q1→Q3 slip and
  its `quarter_change` note. Both READMEs carry from-clean-clone run steps
  (Windows / Git Bash) and a deploy note (env vars, build commands, ADR-0008
  topology). (No browser tool here, so pixels/drag/theme-flip were verified via
  build + bundle inspection + the live DB/API path, not screenshots.) The build
  order is complete; next is v1 — see `docs/overview.md`.
- **2026-12-31 — Phase 4 (Records backend, v1) complete.** Verified against the
  real repo: `go build`/`go vet`/`go test ./...` clean. Migration `0002_records`
  adds `records` + `attachments` + the partial unique github index, idempotent
  on re-run (p-401); `EditionService` (window validation, live/grace/sealed from
  the clock) and `RecordService` (occurred-on edition binding, roadmap-item
  link, append-on-sealed) with fake-store unit tests + a Postgres round-trip
  (p-401); a `blob.Store` with local + S3-compatible drivers chosen by
  `STORAGE_BACKEND`, and a media pipeline that caps size, strips EXIF/XMP
  format-preservingly, and captures dimensions — a JPEG-with-GPS upload stores
  with its metadata gone (p-402); and a live server (throwaway Postgres + local
  blob + forged session cookie) exercised every endpoint (p-403): editions
  list/`window`/create (`400` out-of-window, `409 conflict` duplicate), records
  CRUD + kind filter, multipart upload → `201` with dimensions → `GET` serves
  bytes (dev) → delete, `?year=` on an uncreated edition → `404`, and seal
  enforcement — append to a sealed year `201`, but record edit and item
  PATCH/move/delete there → `409 sealed`, while a live year stays mutable. Docs
  synced: data-model + api-contract titles cover v0+v1, the `endedOn ≥
  occurredOn` invariant is written down, and the ERD already carries
  `records`/`attachments`; no divergence from ADRs 0010/0011/0013, so no new ADR.
  Next: `p-501`.
- **2026-12-31 — Phase 5 (Records frontend, v1) complete.** Verified against the
  real repo: `npm run build` (tsc -b + Vite) and `npm run lint` clean (only the
  pre-existing fast-refresh/effect warnings). The `yiv` SDK gained
  `records`/`attachments`/`editions` with an XHR `upload()` multipart+progress
  helper, and TanStack Query hooks over them (`JournalRecord` named to avoid
  shadowing TS `Record`), p-501. The two-surface shell (p-502): a desktop
  masthead (brand, sections with the oxblood underline, year-as-edition with
  `‹ ›` carets) and mobile chrome (sticky strip whose compact year fades in via
  an IntersectionObserver once the scrolling nameplate leaves, + a flush paper
  label-only bottom bar with the 2px oxblood mark); a shared edition context
  scopes both surfaces; the edition picker lists the `/api/editions` window with
  switch / start-next / backfill, and a sealed edition is read-only (the roadmap
  drops its editing affordances). The journal reads `/api/records` reverse-chron,
  grouped by month, filterable by kind + theme, rendering record cards with an
  inline image strip (click → a dependency-free modal) and the "fulfilled a
  roadmap entry" link. Record create/edit (p-503): a modal form with the
  kind-specific `details` and the "fulfils" picker (edit mode disables
  `kind`/`occurredOn`/the roadmap link, matching `UpdateRecordInput`), and a
  hand-rolled dropzone (drag-drop upload, per-file progress, preview, delete).
  **One delta from ADR 0012:** image **reorder was dropped** — the attachments
  API has no reorder endpoint (`0011` never specified one), so images keep
  upload order; recorded in new **ADR 0014**, with `api-contract.md`,
  `design-system.md`, and `design/reference/components.css` (new v1 block)
  synced to match. (No browser tool here, so the UI was verified via build +
  lint + the data-layer behaviours, not screenshots.) Next: `p-601`.
- **2026-12-31 — p-505 (attachment reorder) done.** A follow-on after the
  Phase 5 sync, reversing the one gap in ADR 0014. Added
  `POST /api/records/{id}/attachments/reorder` → `200 { attachments }` in the new
  order: `store.ReorderAttachments` renumbers `sort_order` via one
  `unnest … with ordinality` update, and `AttachmentService.Reorder` checks
  ownership + that `orderedIds` is a permutation (not seal-gated, like
  upload/delete). `go build`/`vet`/`test` clean (new unit test covers the
  renumber + bad-set/duplicate/not-found). The dropzone's thumbnail strip is now
  dnd-kit sortable over `yiv.attachments.reorder` + `useReorderAttachments`
  (optimistic, resync-from-response, revert-on-error); `npm run build`/`lint`
  clean. Recorded in **ADR 0015** (supersedes the reorder part of 0014); the
  contract, design-system doc, and `design/reference/components.css` re-synced.
  Next: `p-601`.
- **2026-12-31 — Phase 5 verified (end-phase), p-505 included.** Re-ran the
  acceptance checks against the real repos, not the Status lines: `go build` /
  `go vet` / `go test ./...` clean (service tests incl. the reorder renumber +
  bad-set/duplicate/not-found paths); `npm run build` clean and `npm run lint`
  at the 4 known pre-existing warnings. Present and wired: the SDK's
  `records`/`attachments`/`editions` + `upload()` + `reorder`, the hooks
  (`useRecords`/`useEditions`/`useCreateRecord`/`useUploadAttachment`/
  `useReorderAttachments`/`useCreateEdition`), the shell/journal/form components
  (`app/edition`, `AppShell`, `EditionPicker`, `Journal`, `RecordCard`,
  `RecordForm`, `Dropzone`) wired through `App.tsx`, and every v1 server route
  including `POST /api/records/{id}/attachments/reorder`. Docs carry no stale
  "no reorder" references (ADR 0014 superseded by 0015). Phase 5 is done; ready
  for Phase 6. Next: `p-601`.
- **2026-12-31 — Phase 6 (Ship v1) complete. v1 shipped.** Verified against the
  real repos. p-601: object storage is a config choice (`STORAGE_BACKEND=s3`,
  AWS S3 / R2 / MinIO via `S3_ENDPOINT`), documented in the server README +
  `.env.example`; `local` is the dev default. `make seed` now copies a committed
  sample JPEG into the local blob store and loads records (a job, a project, and
  an OSS contribution that fulfils the slipped item and carries the image).
  Exercised live on a throwaway Postgres: `go test ./...` incl. the gated
  integration round-trips passed; a running server applied migrations, `make
  seed` loaded cleanly, `GET /api/records` returned the 3 records reverse-chron
  with the contribution's `roadmapItemId` + 1 attachment, `GET
  /api/attachments/{id}` streamed the image (200 `image/jpeg`, bytes identical),
  and an unauthenticated request got 401. (The `s3` path is configured +
  documented but must be exercised with real creds outside CI.) p-602 (this
  docs sync): overview staging now shows v0 **and** v1 shipped with v1.5 next;
  `yiv-hq` CLAUDE.md / README / the `yiv-conventions` skill no longer say
  "v0 only"; data-model, api-contract (incl. editions + attachment reorder),
  the ERD (`records`/`attachments` + FKs), and `design/reference` all match the
  shipped code. **v1 is complete.** Next: **v1.5 — GitHub sync**
  (`docs/github-sync.md`).
- **2026-12-31 — Phase 7 (GitHub sync, v1.5) complete.** Verified against the
  real repos, not the Status lines. yiv-server: `go build`/`go vet`/`go test
  ./...` clean (incl. new `crypto`, `github`, and `service` sync/connection
  unit tests); migration `0004_github_connections.sql` present and idempotent;
  all four `/api/github/{connection,connect,sync}` routes wired under
  `requireUser`. p-703 was also exercised live on a throwaway Postgres + a
  GraphQL stub: connect stored an encrypted token (ciphertext at rest,
  decrypts for use), `sync` upserted a PR as a github-source record with the
  merge-date `occurred_on`, a second immediate sync returned `429 cooldown`, a
  revoked token returned `409 needs_reconnect`, and re-sync stayed idempotent.
  yiv-app: `npm run build` + `npm run lint` clean (4 pre-existing warnings);
  `yiv.github.*` SDK + `useGithubConnection`/`useSyncYear`/`useDisconnectGithub`
  hooks present; `GithubPanel` mounted in the journal; synced badge on
  github-source cards. yiv-hq docs (data-model, api-contract, overview staging,
  github-sync, ERD, ADR 0019, CLAUDE/README/skill) all describe v1.5 as
  shipped. **v1.5 is complete.** Next: **v2 — the wrapped**
  (`docs/wrapped-spec.md`).
- **2026-12-31 — Phase 8 (Bulk operations, v1.6) complete.** Verified against
  the real repos, not the Status lines. yiv-server: `go build`/`go vet`/`go
  test ./...` clean (incl. new `service` bulk unit tests — skip-sealed delete,
  filter-set delete, all-or-nothing reject, blob cleanup); the five bulk routes
  (`/api/items/bulk-delete|bulk-status|bulk-theme`,
  `/api/records/bulk-delete|bulk-theme`) wired under `requireUser`; no schema
  change. p-801 was also exercised live on a throwaway Postgres + forged
  session: id and filter paths agreed, delete skipped + reported sealed rows,
  the `source:github` filter targeted synced rows, mutations rejected a sealed
  row (409) and a not-owned id (403), unauthenticated → 401. yiv-app: `npm run
  build` + `npm run lint` clean (0 errors); `yiv.items.bulk*` / `yiv.records.
  bulk*` SDK + hooks, a shared `SelectionProvider`, `SelectionBar` / `Toast` /
  `ConfirmDialog`, and the select checkboxes on `EntryRow` / `RecordCard` all
  present. yiv-hq docs (api-contract, overview staging, bulk-operations,
  design-system, data-model "no schema change", CLAUDE/README/skill) all
  describe v1.6 as shipped. **v1.6 is complete.** Next: **v2 — the wrapped**
  (`docs/wrapped-spec.md`).
- **2026-12-31 — p-905 (docs sync) done; Phase 9 (the wrapped, v2) complete.**
  The end-of-phase docs sync for v2. api-contract gained a "The wrapped (v2)"
  section (`GET /api/wrapped?year=` — the scene payloads, visibility rules,
  content states, the 12-element `rhythm.months`, theme inheritance via the
  fulfils link, client-side-only share); `docs/wrapped-spec.md` marked
  **shipped** with an "as built" note (final threshold defaults 12/2/3,
  `months` shape, client-side PNG export) and **no divergence from
  `decisions/0021`** (so no follow-on ADR); `docs/overview.md` staging moves v2
  to **Shipped** with v3 (CLI) next; `docs/data-model.md` gains a "v2 — no
  schema change" note (ERD unchanged — confirmed); CLAUDE/README/the
  `yiv-conventions` skill/design-system no longer say the wrapped is pending.
  (The p-901–p-904 acceptance checks — server `go build`/`vet`/`test` with the
  wrapped unit + integration tests and the live `GET /api/wrapped` run; app
  `npm run build`/`lint` clean — were verified when those steps shipped.)
  **v2 is complete; the wrapped is shipped.** Next: **v3 — the CLI**
  (`docs/future.md`), deferred.
- **2026-12-31 — Phase 9 (the wrapped, v2) verified (end-phase).** Re-ran the
  acceptance checks against the real repos, not the Status lines. yiv-server:
  `go build ./...` / `go vet ./...` clean; the wrapped unit **and** integration
  tests pass force-run (`go test -count=1 -run Wrapped`), covering future
  short-circuit, nothing/quieter/full at the thresholds, per-scene visibility,
  theme shares + inheritance, chips dedupe, and the plan completion; the
  `store`/`service`/`web` wrapped files are present and `GET /api/wrapped` is
  wired under `requireUser` (p-901, also exercised live in its own step).
  yiv-app: `npm run build` (tsc + Vite) clean and `npm run lint` at the 5 known
  pre-existing warnings; `Wrapped.tsx` + `useCountUp.ts` + `shareCard.ts` +
  `Wrapped.module.css` present, with `yiv.wrapped.get` / `useWrapped` and the
  "Wrapped" entry point wired (p-902–p-904). yiv-hq docs: api-contract carries
  the `GET /api/wrapped` section, overview staging shows v2 **Shipped**,
  data-model records "v2 — no schema change" (ERD unchanged), and
  wrapped-spec/CLAUDE/README/skill/design-system describe the wrapped as shipped
  (p-905). All five steps `done` and passing. **Phase 9 is complete — the build
  order (v0 → v2) is finished.** Next is **v3 — the CLI** (`docs/future.md`),
  deferred, with no `p-NNN` steps authored yet.
- **2026-12-31 — Phase 9 re-verified (end-phase) with p-906.** `p-906` (a
  follow-on fixing a review gap — the end-of-reveal overlay covered the card's
  Share button) is `done`. Re-ran the checks: yiv-server `go build`/`go vet`
  clean and the wrapped tests pass force-run; `GET /api/wrapped` still wired.
  yiv-app `npm run build` clean and `npm run lint` at the 5 known warnings;
  `Reveal` now surfaces a Share action on the end card alongside Replay/Done
  (both the on-card and end-card Share call `downloadWrappedCard`), so the
  client-side PNG export survives past the final scene's auto-advance — no
  change to the share mechanism, so no docs re-sync. All six Phase 9 steps
  (`p-901`–`p-906`) `done` and passing. **Phase 9 remains complete.**
- **2026-12-31 — Phase 10 (Brand mark, v2.5) complete. v2.5 shipped.** The YIV
  identity ships as a *device* inside the editorial system — no new type or
  colour (`decisions/0022`). yiv-app, `npm run build` + `npm run lint` clean (the
  5 known pre-existing warnings) throughout: `YivWordmark` (framed "YIV" —
  Fraunces + four oxblood crop corners, `reversed`/`mono`/`sublabel` variants,
  stroke clamped ≥1.5px) and `YivIcon` (oxblood framed-"Y" tile, corners drop
  ≤20px) are token-driven components; the masthead and mobile nameplate now
  render the wordmark (p-1001). The favicon / app icon / PWA manifest serve the
  real oxblood tile — `apple-touch-icon` 180, favicon 32 + 16 (Y-only), PWA
  192/512 (any + maskable) — generated from one `public/yiv-icon.svg` by
  `scripts/build-icons.py` (Pillow; the "Y" is a constructed stroked path, not a
  Fraunces glyph, so the favicon needs no font), with `theme-color` oxblood,
  the manifest linked, `<title>YIV — Year in View</title>`, and the purple
  stand-in removed (p-1002). The wrapped carries the mark: the wordmark on the
  cover (with sublabel) and the share-card scene, and the framed "YIV"
  hand-painted into the client-side PNG export so the shared card matches the
  screen (p-1003). Docs synced (p-1004): design-system gained a **Brand mark**
  section, overview staging shows v2.5 **Shipped**, `brand-mark.html` +
  `components.css` reconciled with the shipped components (the constructed-path
  Y, the ≥1.5px stroke clamp; a new v2.5 `.yiv-wordmark` block), `docs/brand.md`
  marked shipped with an "as built" note and **no material divergence from
  `0022`** (so no follow-on ADR), data-model records "v2.5 — no schema change"
  (ERD unchanged), and CLAUDE/README/the `yiv-conventions` skill describe v2.5
  as shipped. No doc still calls the favicon a stand-in. **v2.5 is complete.**
  Next is **v3 — the CLI** (`docs/future.md`), deferred, with no `p-NNN` steps
  authored yet.
- **2026-12-31 — Phase 10 (Brand mark, v2.5) verified (end-phase).** Re-ran the
  acceptance checks against the real repos, not the Status lines. yiv-app: `npm
  run build` (tsc + Vite) clean and `npm run lint` at the 5 known pre-existing
  warnings; `YivWordmark`/`YivWordmark.module.css`/`YivIcon` present and exported
  from `components/index.ts`, the wordmark wired into the masthead + mobile
  nameplate (p-1001); the icon asset set — `yiv-icon.svg`, `apple-touch-icon`
  180, favicon 32 + 16, PWA 192/512 + `manifest.webmanifest` (valid JSON) —
  present and **served from `dist/`**, with the `<head>` carrying the icon /
  apple-touch / manifest links, oxblood `theme-color`, and the "Year in View"
  title (p-1002); `Wrapped.tsx` renders the wordmark on the cover + card and
  `shareCard.ts` hand-paints the framed "YIV" into the export (p-1003). yiv-hq
  docs: overview shows v2.5 **Shipped**, design-system carries the **Brand mark**
  section, and the reference matches the build (p-1004). yiv-server `go build
  ./...` still clean — v2.5 touched no schema or API (ERD unchanged), as
  recorded. All four steps `p-1001`–`p-1004` `done` and passing. **Phase 10 is
  complete — the authored build order (v0 → v2.5) is finished.** Next is
  **v3 — the CLI** (`docs/future.md`), deferred, with no `p-NNN` steps authored
  yet.
- **2026-12-31 — p-1104 (deploy docs) done; Phase 11 (Deployment, v2.6)
  complete. v2.6 shipped.** The end-of-phase docs sync for the deploy pipeline.
  New `docs/DEPLOY.md` — the operator runbook: one-time setup (Cloudflare DNS for
  the two subdomains, Neon, S3 + IAM, the prod GitHub OAuth app, the Render
  blueprint + env incl. `TOKEN_ENC_KEY`, the Pages project + `VITE_API_URL`, the
  `RENDER_DEPLOY_HOOK` secret + `production` environment, branch protection),
  then the ongoing flow, a prod smoke test, and a runbook (deploy / rollback /
  rotate-secret / health / sign-in + connect-sync triage). README fixes (the two
  review gaps): `yiv-server/README.md` adds **`TOKEN_ENC_KEY`** to the prod-env
  list (and the real Render host / `$PORT`); `yiv-app/README.md` replaces the
  stale "same-origin, no build-time URL" note with the **CORS + `VITE_API_URL`**
  cross-subdomain prod origin and the `_redirects` SPA fallback. `docs/overview.md`
  staging moves v2.6 to **Shipped** (deployed at `yiv.toluwalase.me`);
  `docs/deployment.md` marked **shipped** with **no divergence from
  `decisions/0023`** (so no follow-on ADR — the one nuance, the SDK env renamed
  `VITE_API_BASE_URL`→`VITE_API_URL`, brought the code *into* line with the ADR);
  CLAUDE/README/the `yiv-conventions` skill describe v2.6 as shipped. **No schema
  or API change** — data model, api-contract, and the ERD are unchanged
  (confirmed). (The p-1101–p-1103 acceptance checks — both CI workflows' green
  paths mirrored locally incl. the service-Postgres integration tests; the
  `$PORT` bind proven by a real binary smoke serving `/healthz`; the prod build
  inlining `VITE_API_URL` with the `_redirects` fallback — were verified when
  those steps shipped. The live-hosting actions, DNS / Render / Pages / approval,
  are operator steps in `docs/DEPLOY.md`.) **v2.6 is complete; YIV is deployed.**
  Next is **v3 — the CLI** (`docs/future.md`), deferred.
