# Data model (v0 — roadmap)

The authoritative schema for the roadmap module. Diagram: `diagrams/yiv-schema.drawio`. Rationale: `decisions/0004-roadmap-data-model.md`.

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
  (8, 'yiv',          'YIV',          8);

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
