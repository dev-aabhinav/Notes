# `tests/integration/test_bigquery_sync.py`

## What this file is for
Tests of the sync against **real PostgreSQL** (the `warehouse_test`
database) with a **fake BigQuery**.

- **Real:** the fingerprint SQL, change detection, the snapshot export, the
  advisory lock and the schema comparison against PostgreSQL's catalogue.
- **Fake:** BigQuery. Each load replaces a partition, like `WRITE_TRUNCATE`.

**Analogy.** Real register books and a real notebook; the photocopier is a
model, but it behaves like the real one where it matters.

## Block by block
- **Fixtures.**
  - `conn`: one connection per module, migrations applied.
  - `cfg`: the test settings plus a BigQuery project, so the sync is
    "configured".
  - `empty_tables`: truncates the fact table and the sync state before and
    after every test.
- **`insert(conn, day, key, ...)`.** Creates the day's partition
  (`ensure_partitions`) and inserts a minimal valid row. These tests don't
  need Keycloak or the transform.
- **`three_days`.** 3 rows on each of Dec 20, 21 and 22.
- **`test_schema_matches_the_postgres_fact_table`.**
  - Reads `information_schema.columns`.
  - Every PostgreSQL column must exist in `SCHEMA` with the mapped type, and
    NOT NULL must match REQUIRED.
  - It catches a future migration that adds a column but forgets BigQuery.
- **First sync, second sync.** 3 days / 9 rows, then 0 load jobs. The state
  table holds 3 rows, 9 in total.
- **Only changed days.**
  - A late insert into Dec 21 and an update of a Dec 22 row (setting
    `updated_at = now()`, as the real upsert does) mean exactly those two
    days are copied again.
  - Dec 21's partition holds 4 rows: replaced, not appended.
- **Exact content.** Rows are in key order; `details` is sorted JSON text;
  `Zoë` is kept; the time is UTC text; every column is present.
- **A failed load.**
  - Dec 21 fails. Only Dec 20 is recorded, and the exception reaches the
    caller (Airflow would retry and alert).
  - The next sync copies Dec 21 and Dec 22.
- **Explicit days.** `[D2, empty_day, D2]` copies D2 once and skips the day
  with no rows.
- **Lookback.** A day 31 days old is not checked, but `days=[old]` still
  copies it.
- **New target.** A different dataset name copies all 3 days again.
- **Lock.**
  - The fake's `on_load` hook opens a *second* connection and counts granted
    advisory locks with `objid = 7201003` in `pg_locks`.
  - It is 1 during the load. After the load failed and the sync raised, a
    second check gives 0.
- **`compare_daily_counts`.**
  - The fake returns counts for two days, one of them wrong. The report shows
    match, mismatch, and "missing in BigQuery".
  - The job config carries the byte cap and the two DATE parameters.

## Mutation checks (M6)
- A fingerprint without `updated_at` → `test_only_changed_days_are_copied_again` fails.
- No unlock → `test_only_one_sync_at_a_time` fails.
