# `pipeline/load.py` (with `sql/003_fact_and_runs.sql` and `pipeline/partitions.py`)

## What this file is for
Writes clean rows into `fact_auth_events` so that loading the same events
again never creates duplicates, and moves the watermark in the **same
transaction** (ADRs 0022, 0023).

**Analogy.** Copying a page into the master register twice never makes two
entries. Before writing a line, the clerk looks it up by its key: if it's
there and identical, he writes nothing; if the neat copy improved, he corrects
the line. The bookmark moves in the same motion as the copying. If the clerk
faints halfway, the whole page's copying is undone, bookmark included, and the
next clerk starts that page again.

```mermaid
sequenceDiagram
    participant L as commit_load
    participant PG as PostgreSQL
    L->>PG: BEGIN
    L->>PG: ensure_partitions (advisory lock)
    Note right of L: fault("partitions_created")
    L->>PG: CREATE TEMP TABLE stage … ON COMMIT DROP, COPY rows
    Note right of L: fault("staged")
    L->>PG: count existing keys, then INSERT … ON CONFLICT … WHERE IS DISTINCT FROM
    Note right of L: fault("upserted")
    L->>PG: advance_watermark per stream (GREATEST)
    Note right of L: fault("watermark_moved")
    L->>PG: COMMIT
```

## SQL concepts (first time they appear)
- **Declarative partitioning**: `CREATE TABLE … PARTITION BY RANGE (event_date)`
  makes a parent table that holds no rows itself; rows are routed to child
  tables (partitions) by value. `CREATE TABLE child PARTITION OF parent FOR
  VALUES FROM (d) TO (d+1)` adds one day (FROM included, TO excluded: half-open
  again).
- **Partition pruning**: a query with `WHERE event_date BETWEEN …` reads only the
  matching partitions.
- **Default partition**: catches rows that match no partition. Ours should
  stay empty (checked in tests and the CLI run).
- **Why the PK is `(event_date, event_key)`**: PostgreSQL can enforce
  uniqueness only *within* each partition, so unique keys must include the
  partition column. Safe here because `event_date` is derived from the
  immutable event time, and a CHECK enforces `event_date = UTC date of
  event_time`.
- **Temporary table, `ON COMMIT DROP`**: private to the session, deleted at
  the end of the transaction. A crash leaves nothing; concurrent loads don't
  share it.
- **`COPY … FROM STDIN`**: PostgreSQL's bulk-load protocol, much faster than
  row-by-row INSERTs. psycopg: `cur.copy(...)` + `copy.write_row(tuple)`.
- **Upsert**: `INSERT … ON CONFLICT (key) DO UPDATE SET … WHERE …`. The
  `WHERE` on `DO UPDATE` lets the update be skipped. `EXCLUDED` = the row we
  tried to insert; `f` = the existing row (table alias).
- **`IS DISTINCT FROM`**: NULL-safe "not equal". `NULL <> NULL` is NULL (not
  true), so `<>` would treat two NULL usernames as "maybe different".
  `(a, b, c) IS DISTINCT FROM (x, y, z)` compares whole rows at once.
- **MVCC (multi-version concurrency control)**: PostgreSQL never overwrites a
  row in place; an UPDATE writes a new version and leaves a dead one for
  VACUUM. That's why skipping identical updates matters: it avoids table
  bloat and index writes on every overlap re-read.
- **`psycopg.sql`**: composes SQL with identifiers safely quoted
  (`sql.Identifier`), because table and column names can't be query parameters.

## Block by block
- **Module docstring**: the four steps and the crash rule.
- **`KEY_COLUMNS`, `CONTENT_COLUMNS`**: content = everything except the key and
  `run_id`. Derived from `FACT_COLUMNS`, so adding a column automatically adds
  it to the comparison (a unit test checks the partition into
  key/content/bookkeeping is complete).
- **`CHECKPOINTS` / `Fault`**: named points where a test can inject a failure.
  Production passes the no-op `_no_fault`. This is **fault injection**: proving
  recovery by causing the failures on purpose.
- **`LoadCounts`**: staged, inserted, updated, unchanged.
- **`_value` / `rows_for_copy`**: pandas values → psycopg values: dict →
  `Jsonb`, `Timestamp` → `datetime`, NA/NaT/NaN → `None` (SQL NULL). Without it,
  NA could be written as the text `<NA>`.
- **`_upsert_statement()`**: builds the INSERT … ON CONFLICT. Two special cases:
  `username = COALESCE(EXCLUDED.username, f.username)` (a later read with the
  user deleted must not erase the name), and `run_id`/`updated_at` set only
  when the row really changes.
- **`load_rows(conn, frame, fault)`**:
  1. `ensure_partitions` for the batch's days.
  2. Temp staging table `LIKE fact_auth_events INCLUDING DEFAULTS`, COPY rows.
  3. **Counting**: `existing` = staged keys already in the fact table (counted
     *before* the upsert, in the same transaction). After the upsert,
     `RETURNING 1` gives one row per row written (insert or update).
     inserted = staged − existing; updated = written − inserted; unchanged =
     existing − updated.
     *Why not the famous `RETURNING (xmax = 0)` trick?* I tried it first;
     PostgreSQL refuses system columns in RETURNING on a partitioned table
     ("cannot retrieve a system column in this context"). The count-before
     method uses only documented behaviour.
- **`commit_load(conn, run_id, frame, windows, fault)`**: one
  `with conn.transaction():` around `load_rows` and `advance_watermark` for
  every stream that landed pages. Returns counts and the new watermarks.

## `pipeline/partitions.py`
- `partition_name(day)` → `fact_auth_events_pYYYYMMDD` (sorts by date).
- `ensure_partitions(conn, days)`: takes a transaction-scoped **advisory
  lock** (two loads creating the same day would race: `IF NOT EXISTS` is not
  safe against a concurrent create), lists existing children from the catalog
  (`pg_inherits` joins parent and child `pg_class` rows), creates the missing
  ones with `psycopg.sql`.

## `sql/003_fact_and_runs.sql`
`fact_auth_events` (columns = transform output + `loaded_at`, `updated_at`;
CHECKs on stream, category and the date/time match), the default partition, 4
indexes declared on the parent (created on every partition), and
`pipeline_runs` (see `run_pipeline.py.md`).

## Edge cases and tests
Integration (`tests/integration/test_load.py`; walkthrough in
`tests/integration/test_load.py.md`) covers partitions, idempotent reloads,
overlaps, late events, updates, COALESCE, backfills, crashes at each
checkpoint, a killed process. Unit (`tests/unit/test_load_helpers.py`):
value conversion, column sets, the statement's shape, partition names.

## What would break if we removed...
- **The single transaction**: a crash between rows and watermark. Rows first
  then watermark is merely wasteful (re-read next time); watermark first then
  rows **loses data**. Demonstrated: splitting it made the `watermark_moved`
  crash tests fail.
- **`WHERE … IS DISTINCT FROM`**: every overlap re-read rewrites ~40% of a
  window's rows (10 of 25 minutes), creating dead tuples and making
  `updated_at` meaningless.
- **`COALESCE` on username**: deleting a user would blank the name on their
  most recent events at the next overlap re-read.
- **The partition lock**: two concurrent loads (a backfill and a scheduled
  run) can both try to create the same day; one fails.
- **`ON COMMIT DROP`**: a crashed session's staging rows could be picked up by
  the next load in the same session.
