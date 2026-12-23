# `sql/004_bigquery_sync_state.sql`

## What this file is for
Migration 004 creates **`bigquery_sync_state`**: one row per (BigQuery target
table, day), recording which version of that day was copied to BigQuery.

**Analogy.** The notebook next to the photocopier: "book of 22 Dec,
version *abc123*, 3,448 lines, photocopied at 09:22 by job 17".

## Block by block
```sql
target_table text NOT NULL,
event_date date NOT NULL,
fingerprint text NOT NULL,
row_count integer NOT NULL CHECK (row_count >= 0),
job_id text NOT NULL,
synced_at timestamptz NOT NULL DEFAULT now(),
PRIMARY KEY (target_table, event_date)
```
- **`target_table` in the key.** If the dataset or project changes, the new
  target has no rows here, so every day counts as "never copied" and is
  copied. Without it, switching projects would copy nothing.
- **`fingerprint`.** The md5 computed by `pipeline/bigquery_sync.py`. The
  sync compares it with the day's current fingerprint (`IS DISTINCT FROM`).
- **`row_count`, `job_id`, `synced_at`.** Not needed for correctness. They
  answer "what's in BigQuery and since when" without a BigQuery query
  (RUNBOOK).
- **`CHECK (row_count >= 0)`.** A cheap guard against nonsense.

## Edge cases
- **A crash between the BigQuery load and the insert here.** The day is
  copied again next time. That is harmless, because the load replaces the
  partition.
- **Rows are never deleted from this table.** It holds at most one row per
  day per target, a few hundred rows a year.

## Tests
- `tests/integration/test_bigquery_sync.py`: every test reads or writes it;
  `test_first_sync_copies_every_day_and_a_second_sync_copies_nothing` checks
  its counts.
- The migration itself runs in every integration test session (`migrate`).

## What would break if removed
The sync would have no memory. It would either copy every day every 15
minutes (about 30 load jobs a run, 2,880 a day, over BigQuery's 1,500 per
table per day) or need to query BigQuery to compare, which costs money
outside the sandbox.
