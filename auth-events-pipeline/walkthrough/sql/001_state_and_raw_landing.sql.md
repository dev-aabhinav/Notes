# `sql/001_state_and_raw_landing.sql`

## What this file is for
The first **migration**: it creates the two tables the extract step needs, the
watermark table and the raw landing table. A migration is a numbered SQL file
that changes the database schema; the runner (`pipeline/db.py`) applies each
one exactly once, in order.

**Analogy.** Two pieces of furniture for the clerk's office: a hook for the
bookmark (`pipeline_state`) and a filing cabinet for the photocopies of every
page the guard hands over (`raw_events`).

## SQL concepts (first time they appear)
- **`CREATE TABLE`** defines a table: columns, types, constraints.
- **Types**: `text` (any-length string), `integer`, `bigint` (64-bit integer),
  `timestamptz` ("timestamp with time zone": stores an absolute instant,
  internally in UTC, and displays it in the session's time zone), `jsonb`
  (JSON stored in a parsed binary form that can be queried and indexed).
- **`PRIMARY KEY`**: unique and not null; how a row is identified.
- **`NOT NULL`**: the column must have a value.
- **`CHECK (...)`**: a rule every row must satisfy; the database rejects
  violating inserts. It's validation that no code path can skip.
- **`DEFAULT now()`**: value used when the insert doesn't give one.
- **`GENERATED ALWAYS AS IDENTITY`**: the database numbers rows itself
  (1, 2, 3...), the modern standard replacement for `serial`.
- **`UNIQUE (a, b, c)`**: no two rows may share that combination.
- **Index** (`CREATE INDEX`): a sorted lookup structure (B-tree) so queries
  filtering on those columns don't scan the whole table. Costs some space and
  write time.

## Block by block

### `pipeline_state`
```sql
stream text PRIMARY KEY CHECK (stream IN ('user', 'admin')),
watermark timestamptz NOT NULL,
updated_at timestamptz NOT NULL DEFAULT now(),
updated_by_run text NOT NULL
```
One row per stream. The `CHECK` means a typo like `'users'` can't create a
third, never-read bookmark. `updated_by_run` answers "who moved the bookmark
last?" when debugging. *Why `timestamptz` and not `timestamp`:* plain
`timestamp` has no time zone, so "10:45" would be ambiguous. That is the
classic source of off-by-hours bugs.

### `raw_events`
- `raw_id` identity primary key: a simple handle for each row.
- `run_id`, `stream`, `window_start`, `window_end`: which run fetched it and
  for which window. `CHECK (window_end > window_start)` rejects nonsense windows.
- `page_kind` (`page` / `tie`) and `page_number`: reconstruct exactly what the
  extractor did, so a paging bug could be diagnosed from the data alone.
- `request_params jsonb`: the exact query sent. `payload jsonb`: the response
  body, unchanged. `event_count`: quick counts without parsing payloads.
- `fetched_at` (when Keycloak answered) vs `landed_at` (when we inserted).
- `UNIQUE (run_id, stream, page_number)`: a retried task can't land the same page
  twice. The code deletes a run's old pages before inserting; this constraint
  makes the database refuse a duplicate even if the code were wrong.
- Indexes: `(run_id, stream)` for replay; `(fetched_at)` so a retention job
  (`DELETE ... WHERE fetched_at < now() - interval '30 days'`) is cheap.

## What would break if we removed...
- **The `UNIQUE` constraint**: a bug in the delete-before-insert logic would
  silently double the raw data for a retried run.
- **`timestamptz`** (using `timestamp`): window maths would depend on the
  server's time zone setting.
- **The CHECK on `stream`**: a typo creates an orphan watermark row that no run
  ever reads, while the real stream starts from scratch.
