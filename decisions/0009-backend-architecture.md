# 9. Backend architecture — three layers

- **Status:** accepted
- **Date:** 2026-12-30
- **Repo:** yiv-server

## Context

The Go API needs a structure that's testable and shows engineering maturity, without over-building for a small v0.

## Decision

Three layers, dependencies pointing **inward**: `web → service → store → models`. `config` and `models` depend on nothing; `auth` leans on `store` + `config`; `main` is the only place that knows all of them.

### Packages
- **`config`** — env → `Config`. No deps.
- **`models`** — domain types + enums (`Item`, `Update`, `Theme`, `User`, `Roadmap`, `Status`, `UpdateKind`), plus pure helpers (`Item.SlipDelta/Slipped`). No deps.
- **`store`** — pgx data access, **SQL only**, returns models, owns the pool. Methods accept a `DBTX` querier (satisfied by both `*pgxpool.Pool` and `pgx.Tx`), and a `WithTx(ctx, fn)` helper runs `fn` inside a transaction. Constructors return a concrete `*PostgresStore`.
- **`service`** — business rules + transaction orchestration. Loads/validates, enforces **ownership**, computes derived state, and wraps compound writes (e.g. move = update item **+** insert change row) in one tx via `store.WithTx`. Each service declares a **narrow `Store` interface in the service package** listing only the methods it uses ("accept interfaces, return structs"); `*PostgresStore` satisfies them implicitly. This lets services be unit-tested with in-memory fakes.
- **`auth`** — OAuth client + signed-cookie session (sign/verify). Upserts the user via `store`.
- **`web`** — router (`net/http` 1.22), middleware (auth: verify session → load user → request context), handlers (decode JSON → call service → map model to camelCase DTO), CORS/cookie config (`decisions/0008`), and error mapping.
- **`cmd/yiv/main`** — composition root: config → pool → migrate → construct store, services, auth, web → listen.

### Errors
Domain errors (`ErrNotFound`, `ErrValidation`, `ErrForbidden`) defined once; `web` maps them to `{ "error": { "code", "message" } }` + the HTTP status (`docs/api-contract.md`).

### Testing
Narrow `Store` interfaces → services unit-tested with fakes (no DB). The `store` package gets integration tests against a test Postgres.

## Consequences

- Clean separation and fast service unit tests, for a little boilerplate (narrow interfaces, DTO mapping).
- Request flow is uniform: `web` parses → `service` decides and transacts → `store` runs SQL. The transaction boundary always lives in `service`.
