# `bench/m8/dashboard_queries.py`

## What this file is for
It times **every Grafana panel query** the way the dashboard runs it: as the
read-only `dashboard_reader` role, with Grafana's time macros filled in.
For queries on the fact table it also shows how many daily partitions the
plan reads.

**Plain English.** How long does it take to read the notice board? And when
the notice asks only about the last day, do we really open only one or two
register books, not all of them?

## Concepts (first time they appear)
- **Grafana macros.** Panels contain `$__timeFilter(col)`,
  `$__timeFrom()` and `$__timeTo()`, which Grafana replaces before sending
  SQL. The script does the same (`col BETWEEN '<from>' AND '<to>'`), so the
  timed SQL is what PostgreSQL really receives.
- **`SET LOCAL ROLE` + rollback.** Inside one transaction that is always
  rolled back (`force_rollback=True`), the session switches to
  `dashboard_reader`. Every permission the dashboard lacks would fail here
  too, and nothing can change.
- **Partition pruning.** `EXPLAIN (FORMAT JSON)` lists every relation the
  plan scans. Counting the distinct `fact_auth_events_YYYYMMDD` names, against
  how many partitions exist, shows pruning working: one register book per
  day, and only the needed books opened.

## Block by block
- `expand(query)`: the three macro replacements.
- The partition count comes from `pg_inherits` (the children of the
  partitioned table).
- Each panel target runs `--repeat` times, timed around execute and fetch on
  one open connection, then p50 / p95 / max in milliseconds.
- No settings are changed (no `SET jit`, no session tuning): the timings are
  what Grafana gets from the server as configured.

## Results (16:47 UTC, after the session, 3-day range, 20 runs each)
- All 12 panel queries ran as `dashboard_reader`.
- The three stat panels over the fact table (Logins, Failed logins, Failure
  rate, 24 h) are the slowest: p50 3.0–11.0 ms, p95 up to 13.8 ms. They read
  **2 of 5** day partitions: the 24 hours span today and yesterday.
- The panels over the summary tables and `pipeline_runs` take p50
  0.17–0.33 ms. That is why the summaries exist.

Raw output: `bench/results/2026-12-23-m8-measurements/dashboard_queries.txt`.

## What would break if removed
"The dashboard is fast" would be an impression, not a measurement. The
pruning claim in DATA_MODEL would be shown only in M4's EXPLAIN on test data.
