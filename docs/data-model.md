# Data model (v0 roadmap + v1 records + v1.5 GitHub sync + v1.6 bulk ops + v2 wrapped + v2.5 brand mark)

The authoritative schema. The v0 roadmap module is below; the v1 record side (records, attachments), the edition year-model, and the v1.5 `github_connections` table are in the later sections. Diagram: `diagrams/yiv-schema.drawio` (includes the v1 + v1.5 tables). Rationale: `decisions/0004-roadmap-data-model.md` (roadmap), `0010`/`0011` (records, image storage), `0013` (editions), `0017`/`0018` (GitHub sync + token storage).

```
users ──< roadmaps ──< roadmap_items ──< item_updates
                           ^
                 themes ───┘  (classifies; no cascade)
```

## Schema

```sql
create extension if not exists pgcrypto;  -- gen_random_uuid() on PG < 13

-- GitHub OAuth identity
create table users (
    id           uuid        primary key default gen_random_uuid(),
    github_id    bigint      unique not null,
    github_login text        not null,
    name         text,
    avatar_url   text,
    created_at   timestamptz not null default now()
);

-- One roadmap per user per calendar year
create table roadmaps (
    id         uuid        primary key default gen_random_uuid(),
    user_id    uuid        not null references users(id) on delete cascade,
    year       smallint    not null,
    created_at timestamptz not null default now(),
    unique (user_id, year)
);

-- Fixed, seeded theme vocabulary (global lookup)
create table themes (
    id         smallint primary key,
    slug       text     unique not null,
    name       text     not null,
    sort_order smallint not null default 0,
    is_active  boolean  not null default true
);

insert into themes (id, slug, name, sort_order) values
  (1, 'career',       'Career',       1),
  (2, 'open-source',  'Open source',  2),
  (3, 'side-project', 'Side project', 3),
  (4, 'craft',        'Craft',        4),
  (5, 'learning',     'Learning',     5),
  (6, 'health',       'Health',       6),
  (7, 'finances',     'Finances',     7),
  (8, 'yiv',          'YIV',          8),
  (9, 'faith',        'Faith',        9);  -- added by migrations/0003 (decisions/0016)

-- The core unit
create table roadmap_items (
    id               uuid        primary key default gen_random_uuid(),
    roadmap_id       uuid        not null references roadmaps(id) on delete cascade,
    theme_id         smallint    not null references themes(id),          -- required; no cascade
    title            text        not null,
    description      text        not null default '',
    status           text        not null default 'planned'
                       check (status in ('planned','in_progress','done','dropped')),
    target_quarter   smallint    not null check (target_quarter   between 1 and 4),
    original_quarter smallint    not null check (original_quarter between 1 and 4),
    target_date      date,                                                 -- optional, within the quarter
    sort_order       integer     not null default 0,                      -- manual drag order
    created_at       timestamptz not null default now(),
    updated_at       timestamptz not null default now()
);
create index on roadmap_items (roadmap_id, target_quarter, sort_order);

-- Per-item timeline: dated notes (marginalia) + the change log
create table item_updates (
    id         uuid        primary key default gen_random_uuid(),
    item_id    uuid        not null references roadmap_items(id) on delete cascade,
    kind       text        not null default 'note'
                 check (kind in ('note','status_change','quarter_change','date_change','edit')),
    body       text        not null default '',
    from_value text,
    to_value   text,
    created_at timestamptz not null default now()
);
create index on item_updates (item_id, created_at);
```

## Go domain types

IDs are kept as Go `string`; SQL selects cast uuid columns to text (`id::text`) and id params cast back (`$n::uuid`), so no UUID-scanning dependency is needed.

```go
type Status string
const (
    StatusPlanned    Status = "planned"
    StatusInProgress Status = "in_progress"
    StatusDone       Status = "done"
    StatusDropped    Status = "dropped"
)

type UpdateKind string
const (
    UpdateNote          UpdateKind = "note"
    UpdateStatusChange  UpdateKind = "status_change"
    UpdateQuarterChange UpdateKind = "quarter_change"
    UpdateDateChange    UpdateKind = "date_change"
    UpdateEdit          UpdateKind = "edit"
)

type Theme struct {
    ID        int
    Slug      string
    Name      string
    SortOrder int
}

type Item struct {
    ID              string
    RoadmapID       string
    ThemeID         int
    Title           string
    Description     string
    Status          Status
    TargetQuarter   int
    OriginalQuarter int
    TargetDate      *time.Time
    SortOrder       int
    CreatedAt       time.Time
    UpdatedAt       time.Time
    Updates         []Update // loaded for the marginalia
}

// SlipDelta: 0 none, >0 slipped later, <0 pulled in early.
func (i Item) SlipDelta() int { return i.TargetQuarter - i.OriginalQuarter }
func (i Item) Slipped() bool  { return i.TargetQuarter != i.OriginalQuarter }

type Update struct {
    ID        string
    ItemID    string
    Kind      UpdateKind
    Body      string
    FromValue *string
    ToValue   *string
    CreatedAt time.Time
}
```

## Invariants (enforced in the handler, not the DB)

- `target_date`, when present, falls inside `target_quarter` of the roadmap's `year`.
- On create, `original_quarter == target_quarter`.
- A move that changes the quarter updates `target_quarter` **and** inserts a `quarter_change` row (`from_value`/`to_value` = the quarters) in one transaction; likewise `status_change` and `date_change`.
- `theme_id` must reference an `is_active` theme.

---

## Future — identity model (deferred)

**Not built in v1** — v1 stays on v0's `users.github_id`. This records the **agreed target shape** for when email / Google sign-in is added, so adding it is additive (no rewrite, no duplicate accounts). GitHub stays the only provider until then. Rationale: `decisions/0005` (amendment). Would land as a future `identities` migration.

```sql
-- users becomes pure profile: github_id/github_login move to identities
alter table users drop column github_id;
alter table users drop column github_login;
-- (id, name, avatar_url, created_at stay)

-- one row per sign-in method a user has
create table identities (
    id           uuid        primary key default gen_random_uuid(),
    user_id      uuid        not null references users(id) on delete cascade,
    provider     text        not null check (provider in ('github','email','google')),
    provider_uid text        not null,          -- GitHub user id, Google sub, or the email
    login        text,                          -- provider handle (e.g. github_login)
    email        text,                          -- verified email, used for account linking
    created_at   timestamptz not null default now(),
    unique (provider, provider_uid)
);
create index on identities (user_id);
create index on identities (email);
```

- **Linking by verified email:** a new sign-in whose verified email matches an existing identity attaches to that `user_id` instead of creating a second account.
- **GitHub stays first-class:** the `github` identity still carries the token used for v1.5 contribution sync (`docs/github-sync.md`); an email/Google-only user has no GitHub connection until they link one.
- **Deferred:** nothing here is built in v1; when added, only `provider = 'github'` exists at first, with `email` / `google` reserved so each new method is a new row.

> Note: the v0 `users` table above (with `github_id`/`github_login`) is what v1 runs on. This section is the target for when a second sign-in method is added — not current schema.

---

## v1 — editions (year lifecycle)

Each `roadmaps` row is an **edition**. **No schema change** — the creation window and lifecycle are service logic. Rationale: `decisions/0013`.

- **Creation window (service-enforced):** `currentYear − 2 ≤ year ≤ currentYear + 10`. `roadmaps.year` stays open-ended; validation lives in the edition service. Viewing any existing edition is uncapped. Default landing is the current year, created on first sign-in.
- **Lifecycle, derived from the clock:**
  - `live` — `year >= currentYear` (the current year, or a future planning edition); fully editable.
  - `grace` — `year < currentYear` but within **30 days** of Jan 1; fully editable.
  - `sealed` — after the grace window; the **plan freezes**.
- **Sealed semantics:**
  - `roadmap_items` + `item_updates`: immutable (no insert / update / delete).
  - `records`: **append-only** — new rows allowed (implicitly "added after close": `created_at` > the seal), existing pre-seal records not edited/deleted, GitHub sync may still upsert.

```go
type EditionState string
const (
    EditionLive   EditionState = "live"
    EditionGrace  EditionState = "grace"
    EditionSealed EditionState = "sealed"
)

// graceEnd = 30 days after Jan 1 of curYear.
func StateFor(year, curYear int, now time.Time) EditionState {
    switch {
    case year >= curYear:
        return EditionLive
    case now.Before(graceEnd(curYear)):
        return EditionGrace
    default:
        return EditionSealed
    }
}
```

---

## v1 — records

The record side — jobs, open-source contributions, and projects built — as one chronological journal, plus image uploads. Rationale: `decisions/0010` (model), `0011` (image storage). Added in migration `0002_records.sql`.

```sql
create table records (
    id              uuid        primary key default gen_random_uuid(),
    roadmap_id      uuid        not null references roadmaps(id) on delete cascade,
    kind            text        not null check (kind in ('job','contribution','project')),
    title           text        not null,
    description     text        not null default '',
    theme_id        smallint    references themes(id),                       -- optional tag/filter
    url             text,
    occurred_on     date        not null,                                    -- journal sort key
    ended_on        date,                                                    -- ranges only
    source          text        not null default 'manual' check (source in ('manual','github')),
    roadmap_item_id uuid        references roadmap_items(id) on delete set null,  -- "fulfils"
    details         jsonb       not null default '{}',
    created_at      timestamptz not null default now(),
    updated_at      timestamptz not null default now()
);
create index on records (roadmap_id, occurred_on desc);
-- v1.5 GitHub sync upserts idempotently
create unique index on records ((details->>'repo'), (details->>'prNumber'))
    where source = 'github' and kind = 'contribution';

create table attachments (
    id           uuid        primary key default gen_random_uuid(),
    record_id    uuid        not null references records(id) on delete cascade,
    storage_key  text        not null,          -- local path key OR S3/R2 object key
    content_type text        not null,
    byte_size    integer     not null,
    width        integer,
    height       integer,
    sort_order   integer     not null default 0,
    created_at   timestamptz not null default now()
);
create index on attachments (record_id, sort_order);
```

### `details` JSONB by kind
- **job** — `{ company, employmentType? }`
- **contribution** — `{ repo, prNumber, state }` (state: `open` | `merged` | `closed`)
- **project** — `{ stack: [], demoUrl? }`

### Go types (sketch)
```go
type Record struct {
    ID, RoadmapID      string
    Kind               string          // job | contribution | project
    Title, Description string
    ThemeID            *int
    URL                *string
    OccurredOn         time.Time
    EndedOn            *time.Time
    Source             string          // manual | github
    RoadmapItemID      *string         // "fulfils"
    Details            map[string]any
    Attachments        []Attachment
    CreatedAt, UpdatedAt time.Time
}

type Attachment struct {
    ID, RecordID  string
    StorageKey    string
    ContentType   string
    ByteSize      int
    Width, Height *int
    SortOrder     int
}
```

### Invariants (service-enforced)
- `occurred_on` required; `ended_on` optional (ranges). When set, `ended_on` is not before `occurred_on`.
- A new record **binds to the edition of its `occurred_on` year** — the service resolves (or creates, within the creation window) that year's roadmap, not the currently-viewed one.
- A linked `roadmap_item_id` must belong to the same user + year.
- `theme_id`, if set, references an `is_active` theme.
- Attachments: JPEG/PNG/WebP only, ≤10 MB each, ≤12 per record; EXIF stripped, width/height captured on upload (`decisions/0011`).
- A record's edition must not be `sealed` for edits/deletes; appends (new records) stay allowed on a sealed edition (`decisions/0013`).

## v1.5 — GitHub connection

The stored GitHub link that powers on-demand contribution sync. One row per user; the OAuth token is encrypted app-side (AES-256-GCM, `TOKEN_ENC_KEY`, nonce-prefixed) and stored as `bytea` — never plaintext in SQL or logs. Rationale: `decisions/0017` (sync), `0018` (connection + token). Added in migration `0004_github_connections.sql`.

```sql
create table github_connections (
    user_id        uuid        primary key references users(id) on delete cascade,
    token_enc      bytea       not null,          -- AES-256-GCM ciphertext (nonce prepended)
    scopes         text        not null default '',
    github_login   text        not null,          -- the connected account, for display
    last_synced_at timestamptz,
    last_error     text,                           -- last sync failure; non-null ⇒ needs-reconnect
    connected_at   timestamptz not null default now()
);
```

### Go type (sketch)
```go
type GitHubConnection struct {
    UserID       string
    TokenEnc     []byte          // sealed; decrypted in-process only at sync time
    Scopes       string
    GitHubLogin  string
    LastSyncedAt *time.Time
    LastError    *string
    ConnectedAt  time.Time
}
```

### Synced records — upsert & dedup
A synced contribution is a **`records` row**, not a new table: `kind='contribution'`, `source='github'`, `details={repo,prNumber,state}`, `occurred_on` = the merge date for a merged PR else the created date. `SyncYear(userID, year)` upserts by `(repo, prNumber)` via the **partial unique index on `records`** (`(details->>'repo', details->>'prNumber') where source='github' and kind='contribution'`):
- a new PR **inserts**; an existing github row has its GitHub-owned fields (`title`, `url`, `details.state`, `occurred_on`) **refreshed** while the user's additions (`description`, `theme`, the fulfils link, attachments) are preserved;
- a PR unchanged since last sync is **skipped**; sync **never deletes** and never touches `source='manual'` rows;
- a synced record is an **append**, allowed even on a sealed edition (`decisions/0013`).

## v1.6 — bulk operations (no schema change)

v1.6 adds **no tables, columns, or indexes** — bulk delete / set-status / re-theme operate over the existing `roadmap_items` and `records` rows (`decisions/0020`). Deletion is a hard delete (there is no soft-delete / `deleted_at`); the only change relative to the single-row paths is that it runs over a set. The diagram (`diagrams/yiv-schema.drawio`) is therefore unchanged for v1.6.

## v2 — the wrapped (no schema change)

v2 adds **no tables, columns, or indexes** either (`decisions/0021`). `GET /api/wrapped` aggregates an edition's existing `records` + `roadmap_items` (theme inheritance via the `roadmap_item_id` "fulfils" link) **on read** — there is no snapshot/materialized table, because records stay append-only after an edition seals and a frozen snapshot would drift. The diagram (`diagrams/yiv-schema.drawio`) is therefore unchanged for v2.

## v2.5 — the brand mark (no schema change)

v2.5 is a frontend + static-asset slice (`decisions/0022`): the YIV wordmark and the framed-"Y" icon. **No tables, columns, indexes, or API** — nothing touches the data model or the server. The ERD is unchanged.
