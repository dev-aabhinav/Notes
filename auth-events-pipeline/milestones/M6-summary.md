# M6 summary: the optional BigQuery copy

Date: 2026-12-23. All data is synthetic.

## What was built and why
**Plain English.** PostgreSQL is the warden's master register, one book per
day. M6 adds a second building with a **photocopy of each day's book**
(BigQuery). Every 15 minutes, after the clerk has updated the register, an
assistant checks which books changed since their last photocopy, photocopies
just those, whole, and throws the old photocopy away. A notebook records
which version of each book was copied. If the photocopier jams, the notebook
isn't updated, so next time the assistant sees the book as "changed" and
tries again.

```mermaid
flowchart LR
    subgraph AF[auth_events_incremental, every 15 min]
        E[extract] --> L[load] --> S[sync_bigquery<br/>skipped if no project]
    end
    L --> F[(fact_auth_events<br/>PostgreSQL, source of truth)]
    F -->|fingerprint per day| S
    S <-->|what was copied| ST[(bigquery_sync_state)]
    S -->|"load job, WRITE_TRUNCATE<br/>table$YYYYMMDD"| BQ[(BigQuery copy<br/>partitioned by day,<br/>clustered realm, event_type)]
```

1. **Pricing and limits checked first, as asked.**
   - Sandbox: no DML (no MERGE), no streaming; tables and partitions expire
     after 60 days; 10 GiB lifetime storage; 1 TiB of queries a month.
   - With billing: 1 TiB of queries and 10 GiB of storage free per month,
     then $6.25 per TiB queried.
   - You chose the **sandbox**: no billing account, nothing can be charged.
2. **A new load method (ADR 0026 refines 0008).** MERGE is impossible in the
   sandbox, so each changed day's partition is replaced by a load job
   (`WRITE_TRUNCATE` into `table$YYYYMMDD`). Load jobs work in the sandbox
   and aren't billed as queries.
3. **Change detection by fingerprint.**
   - md5 over each day's `(event_key, updated_at)` in key order.
   - Stored in `bigquery_sync_state` (migration 004) after a successful
     copy.
   - Only days whose fingerprint differs are sent.
4. **`pipeline/bigquery_sync.py`.**
   - `ensure_table`: partitioned by `event_date`, clustered by
     `realm, event_type`, partition filter required.
   - Then `changed_days`, `export_day` (one snapshot), NDJSON, `load_day`
     (with a row-count check), `record_sync`, all under a session advisory
     lock.
   - `compare_daily_counts` (byte-capped query).
5. **Airflow.** A third task, `sync_bigquery`, after `load`. It is *skipped*
   when no project is configured.
6. **CLI.**
   - `bigquery-sync [--start-date --end-date]` re-copies days on request.
   - `bigquery-check` compares per-day counts and exits 1 on a mismatch.
7. **Config and compose.**
   - Five `BIGQUERY_*` settings.
   - The key file goes in the git-ignored `secrets/` and is mounted
     read-only.
   - The container's key path is set only when a project is set
     (`${BIGQUERY_PROJECT:+...}`).
8. **Tests.**
   - 14 unit tests: real BigQuery config objects checked through
     `to_api_repr()`.
   - 10 integration tests: real PostgreSQL, `FakeBigQuery`.
   - 1 new DAG test (8 in total).
9. **Docs.**
   - ADR 0026; ADR 0008 updated.
   - RUNBOOK "BigQuery" section: step-by-step sandbox setup and operations.
   - Updates to ARCHITECTURE, DATA_MODEL, IDEMPOTENCY_AND_LATE_DATA and
     README.

## Problems hit and how they were solved
1. **The plan assumed MERGE; the sandbox forbids it.**
   - Found by checking Google's current docs before writing code.
   - Gave you the choice (sandbox, billing, or emulator only).
   - Redesigned around partition replacement.
2. **Which days to copy?** The obvious answer, "the days in this run's extract
   window", loses a failed copy once the watermark moves on. It would also
   miss backfills and the daily reconciliation.
   - The per-day fingerprint makes every route that changes data reach
     BigQuery the same way, and makes failed copies retry themselves.
3. **Fingerprints could differ between sessions.** `updated_at::text`
   depends on the session's `TimeZone`, so the CLI and Airflow could compute
   different text for the same rows. Fixed by using epoch microseconds.
4. **A subtle race.** Reading the fingerprint and the rows in two queries
   under READ COMMITTED could record a fingerprint for rows we didn't copy.
   Fixed: both are read in one REPEATABLE READ snapshot.
5. **Two syncs at once could record a newer fingerprint for an older copy.**
   Fixed: a session advisory lock (7_201_003), released in `finally`. A test
   checks `pg_locks` from a second connection.
6. **No BigQuery emulator.** The community emulator's image is hosted where
   this environment's network doesn't allow.
   - Instead: a fake client that parses the real NDJSON payload, plus tests
     on the library's own request objects.
   - What that can't prove is written down as "not measured yet".
7. **Small ones.**
   - Unit tests first failed because settings need the three required
     secrets.
   - mypy caught a variable name reused with two types in the CLI.
   - Ruff flagged the bench script.
   - My first guess at the bench run's time (09:28Z) was wrong; the shell
     said 09:22Z, which is what is recorded.

## Verified results (2026-12-23, 4 vCPU / 15 GiB, Docker 29.9.3; `bench/results/2026-12-23-m6-bigquery/`)
| Check | Result |
|---|---|
| Tests | 222 unit passed (1 skipped), 63 integration passed (1 skipped), 8 DAG tests passed in the rebuilt image; ruff, format and mypy clean |
| Image | `pip check`: no broken requirements, with `google-cloud-bigquery>=3.30,<4` met by 3.47.1 |
| Mutations | Fingerprint without `updated_at`, lock never released, `WRITE_APPEND`: each made a test fail |
| Migration | `pipeline-migrate` applied `004_bigquery_sync_state.sql` on `docker compose up -d` |
| Scheduled run 09:15Z | extract success, load success, `sync_bigquery` **skipped**: "BigQuery not configured (BIGQUERY_PROJECT is empty)" |
| CLI without config | Clear message, exit 1 |
| Sync over the live warehouse into FakeBigQuery | 4 days, 8,284 rows copied in 0.345 s; second sync: 0 days in 0.017 s; per-day counts equal PostgreSQL; 0 duplicate keys; 6,708,540 bytes of NDJSON |

**Not measured yet:**
- **Anything on real BigQuery:** that the payload is accepted, load-job
  timings, bytes scanned with and without the partition filter, storage
  used.
- **Why:** this needs your Google Cloud project and a key. RUNBOOK, "BigQuery",
  has the steps, and results go in a new dated bench folder.

The timings above are single runs against a fake client: functional checks,
not performance measurements.

## Key decisions and trade-offs
- **Sandbox over billing.** Nothing can cost money, at the price of no MERGE
  and a 60-day copy. The switch to billing would keep the change detection
  and replace one function (the load) with staging + MERGE.
- **Replace whole days.** Simple and atomic, with idempotency by
  construction. The cost is re-sending the whole day for one late event:
  the largest day so far was 3,448 rows, about 2.8 MB of NDJSON. At millions of rows a day I'd use MERGE or hourly
  partitions.
- **Fingerprint state in PostgreSQL**, not a query to BigQuery to compare. It
  costs nothing, needs no BigQuery read permission, and works in the
  sandbox. It relies on two rules: `updated_at` only moves on real changes,
  and rows are never deleted. Both are already guaranteed (ADR 0022).
- **A 30-day lookback.** It covers late data, reconciliation and normal
  backfills. Older days are copied on request, and the sandbox deletes them
  after 60 days anyway.
- **`details` as a STRING of JSON**, not BigQuery's JSON type: one less
  unverified loading rule. `JSON_VALUE` reads both.
- **Skipped, not failed or succeeded, when BigQuery is off.** It is honest in
  the UI, and runs stay green.
- **A key file path**, per your rule (git-ignored `secrets/`), not the key in
  an environment variable. On Linux the file must be readable by the
  container user, which the RUNBOOK says plainly.

## How to run it
```bash
# Without BigQuery: nothing to do; sync_bigquery shows as skipped.
# With the free sandbox (details: docs/RUNBOOK.md, "BigQuery"):
#   1. create a project + service account (BigQuery Data Editor, Job User) + JSON key
#   2. save it as secrets/gcp-key.json; chmod 755 secrets; chmod 644 secrets/gcp-key.json
#   3. set BIGQUERY_PROJECT in .env
docker compose up -d
# (Corrected in M7: `docker compose exec airflow-scheduler python -m pipeline ...`
#  fails there, because Airflow holds the settings as Connections.)
docker compose run --rm pipeline bigquery-sync
docker compose run --rm pipeline bigquery-check \
  --start-date 2026-12-19 --end-date 2026-12-23
pytest && pytest -m integration
```

## 10 interview questions with model answers
1. **How do you load BigQuery idempotently without MERGE?**
   I replace whole day partitions. A load job writes the day's rows to
   `table$YYYYMMDD` with `WRITE_TRUNCATE`, which replaces exactly that
   partition, atomically. Running it twice leaves one copy.
2. **Why not just MERGE?**
   The BigQuery sandbox allows no DML at all, and I didn't want a billing
   account for a demo. With billing I'd keep my change detection and swap
   the load for staging + MERGE, which touches only the changed rows.
3. **How do you decide which days to send?**
   I keep a fingerprint per day: md5 over every event key with the time the
   row last really changed, in key order. A day is copied when its
   fingerprint differs from the one recorded after its last successful copy.
4. **Why is that fingerprint exact?**
   My upsert sets `updated_at` only when a row's content actually changes,
   and rows are never deleted. So the fingerprint changes when, and only
   when, the day's content changes. I use epoch microseconds rather than
   timestamp text, which depends on the session time zone.
5. **What happens if BigQuery is down?**
   The task retries, then alerts. PostgreSQL is already loaded and the
   watermark has moved, so only the copy is behind. The fingerprint wasn't
   recorded, so the next run sees the day as changed and copies it.
   Recovery needs no manual step.
6. **How do late events and backfills reach BigQuery?**
   They change the day's rows in Postgres, so its fingerprint changes, so
   the next sync copies that day. There is one path for every kind of
   change, which is the main reason I chose fingerprints over "the days in
   this run's window".
7. **Any concurrency issues?**
   Two syncs could finish in the wrong order and record a newer fingerprint
   for an older copy. I serialise syncs with a session advisory lock,
   released in `finally`. And I read each day's rows and fingerprint in one
   REPEATABLE READ snapshot, so the recorded fingerprint always describes
   the rows sent.
8. **How do you control BigQuery cost?**
   - The sandbox can't bill.
   - Load jobs aren't billed as queries.
   - The table is partitioned by day and clustered by realm and event type,
     and it rejects queries without a date filter.
   - My comparison query has `maximum_bytes_billed`.
   - By design, about 96 load jobs a day on the table (one per run for
     today), against a limit of 1,500.
9. **How did you test BigQuery code without BigQuery?**
   - Unit tests build the real library objects and check `to_api_repr()`,
     the request BigQuery would receive.
   - Integration tests use real Postgres with a fake client that parses the
     actual NDJSON and replaces partitions like WRITE_TRUNCATE.
   - I mutation-tested the key rules.
   - What only real BigQuery can prove, I wrote down as not measured yet.
10. **What are the limits of this design?**
    - It re-sends whole days, which is fine at a few thousand rows a day but
      not at millions.
    - The sandbox keeps 60 days.
    - BigQuery lags Postgres by one task.
    - The fingerprint relies on no deletes and honest `updated_at`.
    - At scale I'd use MERGE with billing, or hourly partitions.

## 5 teach-back questions for you (answer in chat)
1. In your own words, why does `WRITE_TRUNCATE` on `table$20261222` make the
   copy idempotent, and what would `WRITE_APPEND` do after 96 runs in a day?
2. A late event for yesterday arrives and is loaded at 10:15. Walk through
   exactly how it ends up in BigQuery: which table, which query, which job.
3. Why is the fingerprint recorded *after* the load job, not before? Describe
   the bug the other order would cause.
4. Why does `export_day` use REPEATABLE READ? Describe the race it prevents,
   step by step.
5. Your manager says "enable billing and use MERGE". What changes in the code,
   and what stays the same?
