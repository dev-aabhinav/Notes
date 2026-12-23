# `pipeline/bigquery_sync.py`

## What this file is for
It keeps an optional copy of `fact_auth_events` in **BigQuery**, Google's
cloud data warehouse. It runs after every load (Airflow task `sync_bigquery`)
and on request (`python -m pipeline bigquery-sync`).

**Plain English.** PostgreSQL is the warden's master register: one book per
day. BigQuery is a second building holding a **photocopy of each book**.
Every 15 minutes the clerk checks which books changed since they were last
photocopied, and photocopies those books again, whole. The new photocopy
replaces the old one, so photocopying twice never leaves two copies. A small
notebook (`bigquery_sync_state`) records exactly which version of each book
was copied.

```mermaid
flowchart TD
    S[sync_bigquery] --> T[ensure_table<br/>dataset + partitioned,<br/>clustered table]
    T --> L[take advisory lock 7_201_003]
    L --> C{days given?}
    C -->|no| CD[changed_days: fingerprint<br/>≠ bigquery_sync_state]
    C -->|yes| EX
    CD --> EX[export_day: rows + fingerprint<br/>one REPEATABLE READ snapshot]
    EX --> E{rows?}
    E -->|0| SK[skip the day]
    E -->|n| LD[load_day: NDJSON →<br/>table$YYYYMMDD, WRITE_TRUNCATE]
    LD -->|output_rows = n| RS[record_sync: store fingerprint]
    LD -.->|job failed| X[raise: state unchanged,<br/>next sync copies the day again]
    RS --> EX
    SK --> EX
    X --> U[finally: unlock]
    RS --> U
```

## Why it is built this way (ADR 0026)
- **The free BigQuery sandbox allows no DML.** `INSERT`, `UPDATE`, `DELETE`
  and `MERGE` all fail without a billing account, so the planned
  "staging + MERGE" (ADR 0008) was not possible.
- **Load jobs are allowed and not billed as queries.** A load job with
  `WRITE_TRUNCATE` into `table$20261222` replaces exactly that day's
  partition, all at once. That is idempotent by construction.
- **So the unit of work is a day.** The open question was which days to copy,
  and the answer is the fingerprint.

## Concepts (first time they appear)
- **BigQuery.** A columnar, serverless warehouse. You pay (outside the
  sandbox) for bytes stored and bytes scanned by queries, not for servers.
- **Dataset.** BigQuery's schema/namespace: `project.dataset.table`.
- **Partitioned table.** Rows are stored by the value of one DATE column
  (`event_date`). A query with `WHERE event_date = '2026-12-22'` reads, and
  bills, only that partition: *partition pruning*.
- **Partition decorator.** `table$YYYYMMDD` names one partition as the
  destination of a load or copy job.
- **Clustering.** Within each partition, rows are sorted by up to four
  columns (`realm, event_type`). Filters on them read fewer storage blocks.
- **`require_partition_filter`.** BigQuery rejects a query on the table that
  has no filter on the partition column. This stops a careless
  `SELECT * FROM fact_auth_events` from scanning everything.
- **Load job.** Asks BigQuery to ingest a file (here NDJSON sent in the
  request). It is asynchronous: you get a job object and call `.result()` to
  wait.
- **Write disposition.** What a load does to existing data. `WRITE_APPEND`
  adds rows; `WRITE_TRUNCATE` replaces the destination. Here the destination
  is one partition, so it replaces that day only.
- **NDJSON** (newline-delimited JSON). One JSON object per line. BigQuery
  reads it with an explicit schema.
- **Fingerprint.** A short hash that changes whenever the content it
  summarises changes. Here: `md5` over every `event_key` with the moment
  that row last really changed.
- **`REPEATABLE READ`.** A PostgreSQL isolation level. Every query in the
  transaction sees the database as of its first query (one snapshot), even if
  other transactions commit meanwhile.
- **Session advisory lock.** `pg_advisory_lock(n)` holds lock *n* until
  `pg_advisory_unlock(n)` or the session ends. M4's partition lock was
  transaction-level; this one has to outlive transactions, because the sync
  spans several transactions and BigQuery calls.
- **`Protocol`** (typing). "Anything with these methods". The real
  `bigquery.Client` fits, and so does the test fake, without inheriting from
  anything.

## Block by block

### Constants and schema
- **`SYNC_LOCK_ID = 7_201_003`.** Follows 7_201_001 (migrate) and
  7_201_002 (partitions).
- **`EXPORT_COLUMNS`.** `FACT_COLUMNS` plus `loaded_at` and `updated_at`:
  every column of the PostgreSQL table.
- **`SCHEMA`.** Built from `EXPORT_COLUMNS` with two small maps:
  - **Types.** Dates → DATE, timestamps → TIMESTAMP, everything else → STRING.
  - **Mode.** REQUIRED for the NOT NULL columns.
  - **Why `details` is a STRING and not BigQuery's JSON type.**
    `JSON_VALUE(details, '$.x')` works on both. A string has no special
    loading rules, so there is one less thing that could differ on real
    BigQuery, which we haven't run against yet.
- **`_PROJECT_RE`, `_DATASET_RE`.** Google's naming rules. The names end up
  inside SQL text (a table name can't be a query parameter), so they are
  checked first. A malicious name never reaches a query.
- **`_FINGERPRINT`.**
  `md5(string_agg(event_key || '|' || epoch_microseconds(updated_at), ',' ORDER BY event_key))`.
  - `ORDER BY event_key` makes it deterministic.
  - Epoch microseconds, not `updated_at::text`: the text form depends on the
    session's `TimeZone`, so the CLI and Airflow could compute different
    fingerprints for the same rows.
  - Why it is exact: the upsert sets `updated_at` only on a real content
    change (ADR 0022), and rows are never deleted. So the fingerprint changes
    when, and only when, the day's content changes.

### `BigQueryLike` (Protocol)
The four client methods used: `create_dataset`, `create_table`,
`load_table_from_file`, `query`. The sync is written against this, so tests
pass `FakeBigQuery` (`tests/unit/fakes.py`).

### `DayCopy`, `SyncResult`
- `DayCopy`: the day, its rows and its fingerprint, all from one snapshot.
- `SyncResult.summary()`: a small JSON-able dict for XCom and the CLI:
  days copied, rows copied, per-day job ids and seconds.

### `target_table(settings)`
Validates both names, then returns `project.dataset.fact_auth_events`.

### `client_from_settings(settings)`
- Builds credentials from the key file named in settings
  (`from_service_account_file`), scoped to BigQuery only.
- Explicit rather than Google's "default credentials" search, which could
  pick up some other identity on the machine.
- The import is inside the function so nothing Google-auth related loads
  when BigQuery is off.
- The `# type: ignore[no-untyped-call]` is there because that one google-auth
  function has no type hints. The ignore names the exact error code, so any
  other error would still show.

### `ensure_table(client, settings)`
- Creates the dataset (in `BIGQUERY_LOCATION`) and the table, both with
  `exists_ok=True`, so calling it every run is harmless.
- Sets day partitioning on `event_date`, clustering on `realm, event_type`,
  and `require_partition_filter`.
- **If removed:** the first load would fail on a missing table. And if the
  sandbox deletes the table after 60 days, nothing would re-create it.

### `changed_days(conn, table_id, since)`
- A `WITH f AS (...)` computes the fingerprint per day since `since`.
- A `LEFT JOIN` to `bigquery_sync_state` for this target keeps days that
  were never copied: their stored fingerprint is NULL.
- `IS DISTINCT FROM` treats NULL as a value, so "never copied" counts as
  changed. Plain `<>` would return NULL there, and the day would never be
  copied.
- **If the fingerprint ignored `updated_at`**, an update to an existing row
  wouldn't be noticed. The mutation check proved the tests catch exactly
  this.

### `export_day(conn, day)`
- Inside `conn.transaction()`, the first statement is
  `SET TRANSACTION ISOLATION LEVEL REPEATABLE READ`. Then the fingerprint and
  the rows are read from the same snapshot.
- **Why:** under the default READ COMMITTED, a load committing between the
  two queries would make us store a fingerprint for rows we didn't copy. The
  next sync would then think the day was up to date when it wasn't.
- Rows are read as dicts (`dict_row`) in key order.

### `_json_value`, `to_ndjson(rows)`
- **datetime** → converted to UTC, formatted `YYYY-MM-DD HH:MM:SS.ffffff`
  with no zone. BigQuery reads a TIMESTAMP without a zone as UTC; Google's
  load docs require dashes in the date and colons in the time.
- **date** → `YYYY-MM-DD`.
- **dict** (`details`) → JSON text with sorted keys, so the same content
  always gives the same text.
- **None** → `null`; strings stay UTF-8 (`ensure_ascii=False`).
- `isinstance(value, datetime)` is checked before `date`, because a datetime
  *is* a date in Python. In the other order, timestamps would lose their
  time.

### `load_job_config()`
- `schema=SCHEMA`: explicit, never auto-detected.
- `NEWLINE_DELIMITED_JSON`.
- `WRITE_TRUNCATE`: replace the partition.
- `max_bad_records=0`: one unparsable row fails the whole job, rather than
  being silently skipped.

### `load_day(client, table_id, copy)`
- Sends to `f"{table_id}${copy.day:%Y%m%d}"`.
- `job.result(timeout=300)` waits and raises if the job failed.
- Then compares `job.output_rows` with the rows sent. A mismatch raises,
  because "BigQuery has a different number of rows than we sent" must never
  pass silently.

### `record_sync(...)`
An upsert into `bigquery_sync_state`. It runs only after `load_day`
returned, so a recorded fingerprint always means "this exact version is in
BigQuery".

### `sync_bigquery(settings, conn, client, *, today, days=None)`
- `ensure_table`, then the advisory lock. The unlock is in a `finally`, so a
  failing BigQuery call still releases it (tested).
- **`days=None`:** `changed_days` since `today - lookback`.
- **`days=[...]`:** exactly those days, de-duplicated and sorted, even if
  unchanged ("re-copy on request").
- **Per day:** export; skip if there are 0 rows; load; record.
  - An empty day is skipped because loading an empty file isn't needed:
    rows are never deleted, so a day can't go from n rows to 0.
- `today` is a parameter, not `date.today()` inside, so tests are
  deterministic.
- **Order matters.** Days are processed oldest first, and each is recorded
  as soon as it succeeds. If day 2 of 3 fails, day 1 stays recorded, and the
  next sync redoes days 2 and 3 only.

### `daily_counts_sql`, `compare_daily_counts(...)`
- Reads `sql/bigquery/daily_counts.sql` and fills in `{table}` with the
  validated table id. Dates are real query parameters (`@start_date`).
- `maximum_bytes_billed`: BigQuery refuses to run the query if it would bill
  more. That is a hard cost cap.
- Returns one dict per day (`postgres`, `bigquery`, `match`). The CLI exits 1
  if any day differs.

## Edge cases and the tests that cover them
| Case | Expected | Test |
|---|---|---|
| Nothing changed since the last sync | No load jobs at all | `test_first_sync_copies_every_day_and_a_second_sync_copies_nothing` |
| A late insert in one day, an update in another | Only those two days copied; partitions replaced, not appended | `test_only_changed_days_are_copied_again` |
| Load job fails on day 2 of 3 | Day 1 recorded; next sync copies days 2 and 3 | `test_a_failed_load_is_retried_by_the_next_sync` |
| BigQuery reports a different row count | Raises | `test_load_day_raises_when_bigquery_wrote_a_different_row_count` |
| Explicit days, one repeated, one empty | Copied once; empty day skipped | `test_explicit_days_are_copied_even_if_unchanged_and_empty_days_skipped` |
| Day older than the lookback | Not checked; still copyable on request | `test_days_older_than_the_lookback_are_left_alone` |
| New dataset name | Everything copied again | `test_a_new_target_table_starts_from_zero` |
| Concurrent syncs | Lock held during the load and released after a failure | `test_only_one_sync_at_a_time` |
| Schema drift between PostgreSQL and BigQuery | Test fails | `test_schema_matches_the_postgres_fact_table` (reads `information_schema`) |
| Bad project or dataset names, injection attempt | `ValueError` before any SQL | `test_target_table_is_validated_before_it_reaches_sql` |
| Non-UTC timestamps, unicode, NULLs, nested JSON | UTC text, UTF-8, `null`, sorted JSON text | `test_ndjson_uses_bigquery_formats`, `test_partition_holds_exactly_the_postgres_rows` |
| Load config | WRITE_TRUNCATE, NDJSON, 0 bad records, full schema | `test_load_job_replaces_the_partition_and_rejects_bad_rows` |

Mutation checks run in M6, each of which made a test fail:
- the fingerprint without `updated_at`;
- the lock never released;
- `WRITE_APPEND` instead of `WRITE_TRUNCATE`.

## What would break if...
- **…`WRITE_TRUNCATE` became `WRITE_APPEND`:** every re-copy of a day would
  duplicate it in BigQuery. Today alone is copied about 96 times a day.
- **…`record_sync` ran before `load_day`:** a failed job would still be
  recorded, and that day would never be copied again.
- **…there were no lock:** two syncs could finish in the wrong order and
  record a newer fingerprint for an older copy, which is a silent stale day.
- **…REPEATABLE READ were removed:** a rare race where the stored
  fingerprint doesn't describe the copied rows, also a silent stale day.

## Not verified yet
Nothing in this file has talked to real BigQuery. The NDJSON formats follow
Google's documented rules, and the request objects are checked through
`to_api_repr()`. A real run (RUNBOOK, "BigQuery") will settle it; until then
the docs say "not measured yet".
