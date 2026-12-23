# `tests/unit/test_bigquery_sync.py`

## What this file is for
Fast tests of the BigQuery copy with **no network and no Google account**.
They build the real `google-cloud-bigquery` objects (schema, table, load and
query configs) and check their **API form**, `to_api_repr()`: the JSON the
client would send to BigQuery. The client is `FakeBigQuery`.

**Analogy.** Checking the photocopy request form is filled in correctly
(which book, "replace the old copy", which columns) without walking to the
other building.

## Concepts
- **`to_api_repr()`.** Every config object in the BigQuery library can show
  the exact REST payload it stands for. Testing that is testing what Google
  would receive, which is closer to the truth than testing our own
  variables.

## Block by block
- **`SECRETS`, `BASE_ENV`, `settings(**env)`.** `load_settings` refuses to
  build settings without the three required secrets, so tests pass dummy
  ones.
- **`row(**changes)`.** One complete fact row with every column, overridable
  per test.
- **Settings tests.** Defaults (dataset `auth_events`, location `US`,
  lookback 30, cap 100 MiB). BigQuery stays off with a project but no key
  file. A cap below 10 MiB is refused, because BigQuery bills at least 10 MB
  per query anyway.
- **Name validation.** Upper case, too short, an injection attempt with a
  backtick, a hyphen in a dataset name and a dot are all `ValueError`.
- **Schema.** Column names equal `FACT_COLUMNS + loaded_at, updated_at`, in
  order; spot-checks of types and modes.
- **`ensure_table`.** The API form has `timePartitioning` DAY on
  `event_date`, clustering `["realm", "event_type"]` and
  `requirePartitionFilter: true`; the dataset gets the configured location.
- **NDJSON.**
  - A `+02:00` time becomes UTC text, and every column is present in schema
    order.
  - `details` becomes sorted JSON text; `Zoë` stays UTF-8; NULL stays
    `null`.
  - No rows → empty bytes.
- **Load config.** `WRITE_TRUNCATE`, `NEWLINE_DELIMITED_JSON`,
  `maxBadRecords: 0`, the full schema.
- **`load_day`.**
  - It writes to the `$20261222` partition.
  - Twice still holds one copy.
  - A failed job raises; a wrong `output_rows` raises.
- **`daily_counts_sql`.** The table is filled in, the partition filter is
  there, and no `{table}` placeholder is left.
- **`SyncResult.summary`.** Counts days and rows, and is JSON-serialisable
  (XCom needs that).
- **The fake itself.** It parses exactly what `to_ndjson` produced. A test of
  the test double: if the fake were wrong, the integration tests would prove
  nothing.

## What these tests can't prove
That real BigQuery accepts the payload. That needs the real run in the
RUNBOOK ("not measured yet").

## Mutation check (M6)
Changing `WRITE_TRUNCATE` to `WRITE_APPEND` made
`test_load_job_replaces_the_partition_and_rejects_bad_rows` fail.
