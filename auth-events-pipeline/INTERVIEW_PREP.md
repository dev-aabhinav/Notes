# Interview prep: auth-events-pipeline

Status: started in M0, grows every milestone. **No numbers yet**: every
number here must come from `bench/results/` in the project repo. All data in
the project is synthetic.

## Why I built this (the story)
Identity servers produce a constant stream of security-relevant events: every
login, failed password, token refresh and admin change. Security and product
teams want to ask questions of that stream ("who failed to log in 20 times in
five minutes?", "who changed roles yesterday?"), but raw events are nested JSON,
in an API that pages, filters by time and keeps them only for a while. I wanted
to build a pipeline that turns them into **trustworthy tables**: one that
handles re-runs, crashes and late-arriving data correctly, so the numbers
don't change depending on how many times a job ran.

## 30-second version (draft, finalised in M9)
"I built a batch pipeline in Airflow that pulls authentication events from
Keycloak's Admin API every 15 minutes, using a watermark with an overlap window
so late events aren't missed. It flattens and validates them, quarantines bad
rows with a reason, and loads them idempotently into a day-partitioned
PostgreSQL table and BigQuery. The watermark moves in the same transaction as
the load, so crashes and re-runs never create duplicates or lose data. A daily
DAG builds security summaries, and Grafana shows them with pipeline health."

## 2-minute and 10-minute versions
To be written once the pipeline exists (M5+), so they describe real behaviour.

## 2-minute demo script
To be written in M9.

## Likely questions (grows each milestone; target 50 by M9)

### M0: decisions
1. **Why Airflow 3 when most tutorials use 2?** Airflow 2 reached end of life
   on 2026-04-22; I checked Airflow's support table. Core concepts (DAG, task,
   data interval, catchup, backfill) are the same; differences: `execution_date`
   is gone (use `logical_date`/data interval), tasks talk to the API server not
   the metadata DB, and backfills are run by the scheduler.
2. **Why keep logic out of DAG files?** Testability (no Airflow in unit tests),
   scheduler parse speed, and reuse from CLIs and benchmarks.
3. **Why Pandas and not Spark?** Thousands of rows per run; Spark's overhead
   only pays off at far larger volumes. The functions are pure, so moving them
   is straightforward.
4. **Why PostgreSQL and not DuckDB/ClickHouse?** I need real multi-statement
   transactions so the load and the watermark commit together, plus a server
   that Grafana and Airflow share.
5. **Why Grafana over Metabase?** Dashboards as code (provisioned from git),
   reproducible with one compose command.
6. **How do you keep secrets out of a public repo?** One config module, env
   vars, `.env` ignored, secrets have no defaults (fail fast), excluded from
   `repr`, least-privilege service account, GCP key in an ignored folder.

## Resume bullets
Not written yet: they will be built only from measured numbers (M8/M9).
