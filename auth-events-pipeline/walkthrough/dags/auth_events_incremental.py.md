# `dags/auth_events_incremental.py`, `dags/_shared.py`, `dags/.airflowignore`

## What these files are for
The 15-minute DAG and the helpers it shares with the maintenance DAG. They are
the only files in the project that import Airflow.

**Analogy.** The alarm clock (the schedule) rings at 10:45 and hands the clerk
a slip: "your shift covers 10:30–10:45". The clerk photocopies the logbook
(`extract`), then writes the neat copy and moves the bookmark (`load`). If the
clerk fails, they try again after 1, 2 and 4 minutes. After the third retry
fails, the warden's phone rings (the alert).

```mermaid
flowchart LR
    S["CronDataIntervalTimetable */15 UTC"] -->|"10:45: run owns [10:30, 10:45)"| E[extract]
    E -->|"XCom: counts"| L[load]
    E -. "fails: retry after 1, 2, 4 min" .-> E
    L -. "fails: retry after 1, 2, 4 min" .-> L
    E -. "4th failure" .-> A[alert_on_failure]
    L -. "4th failure" .-> A
```

## Concepts met here for the first time
- **DAG.** "Directed acyclic graph": tasks plus arrows saying which runs after
  which, with no loops. Here: `extract → load`.
- **TaskFlow API.** `@dag` and `@task` decorators on plain functions. Calling
  `load(extract())` inside the DAG function does not run anything. It
  *declares* the dependency, and Airflow wires the return value through XCom.
- **DAG parsing vs task execution.** The DAG processor imports the file often
  (about every 30 seconds) just to learn its structure. Task code runs later,
  in a worker process. So top-level code must be cheap and must not touch
  secrets or networks. That's why Connections are read *inside* tasks.
- **Connection / Variable.** Airflow's stores for credentials and settings.
  `Connection.get("warehouse")` returns host, port, login, password and so
  on. `AIRFLOW_CONN_<ID>` and `AIRFLOW_VAR_<KEY>` environment variables
  define them without the database. Airflow masks their secret values in task
  logs.
- **catchup.** If True, when a DAG is switched on, Airflow creates one run for
  every interval since `start_date` that never ran.
- **max_active_runs.** How many runs of this DAG may be in progress at once.
- **Retries with exponential backoff.** Each retry waits longer: 1 → 2 → 4
  minutes, capped by `max_retry_delay`.
- **`.airflowignore`.** Regex patterns of files in the DAGs folder that Airflow
  must not parse as DAG files.

## `_shared.py`, block by block
- **Docstring.** It names the four Airflow objects the pipeline reads and
  where they come from (`.env` → Compose → `AIRFLOW_CONN_*`/`AIRFLOW_VAR_*`).
- **`pipeline_settings()`.** It calls `settings_env(os.environ,
  Connection.get("keycloak_pipeline"), Connection.get("warehouse"),
  Variable.get("ip_hash_key"))` and passes the result to `load_settings`.
  *If it were called at module top level:* every parse would fetch secrets,
  and a missing secret would show up as a DAG import error instead of a clear
  task failure.
- **`alert_on_failure(context)`.** It builds a `Failure` from the callback
  context: `ti` (the task instance: dag_id, task_id, try_number, log_url),
  `run_id`, and `exception`. Then it calls `send_alert` with the optional
  Variable `alert_webhook_url` (default `""`). `getattr(..., default)` keeps
  it working even if an attribute is missing.
- **`DEFAULT_ARGS`.** These apply to every task.
  - `retries=3`, `retry_delay=1 min`, `retry_exponential_backoff=True`,
    `max_retry_delay=10 min`.
  - `execution_timeout=10 min`.
  - `on_failure_callback=alert_on_failure`.
  - *Why 3 retries?* Enough to ride out a Keycloak or Postgres restart (both
    take well under a minute), and short enough that the next run is not
    blocked for long (one active run at a time).

## `auth_events_incremental.py`, block by block
- **Module docstring = `doc_md`.** It is shown on the DAG page in the Airflow
  UI: schedule, tasks, how to backfill, what happens on failure.
- **Imports.** `from _shared import ...` works because Airflow puts the DAGs
  folder on `sys.path`. Pipeline imports come from the package baked into the
  image.
- **`@dag(...)` arguments.**
  - `schedule=CronDataIntervalTimetable("*/15 * * * *", timezone="UTC")`. A
    plain `"*/15 * * * *"` would give `CronTriggerTimetable` in Airflow 3
    (start == end). The DAG test and `run_interval()` both guard this.
  - `start_date=2026-12-01 UTC`. A fixed past date; with catchup off, it only
    bounds history.
  - `catchup=False`. After a pause, the first run's window starts at the
    watermark anyway, so gaps refill themselves without hundreds of runs.
  - `max_active_runs=1`. Runs happen in order.
  - `dagrun_timeout=30 min`. A whole run that hangs is failed.
  - `params={"backfill": Param(False, type="boolean")}`. A manual trigger can
    tick "ignore the watermark" in the UI form.
  - `tags` group it in the UI.
- **`extract()` task.**
  - `get_current_context()` gives `data_interval_start/end`, `run_id`,
    `dag_run.run_type`, `dag_run.run_after` and `params`.
  - `context.get(...)` (not `[...]`) for the interval, because manual runs
    don't have one in Airflow 3. `run_interval` then uses `run_after`.
  - `run_interval` makes them plain UTC and non-empty.
  - `is_backfill` decides whether to ignore the watermark.
  - It opens a connection with `with connect(settings) as conn` (closed even
    on error) and returns `extract_step(...)`'s small dict.
- **`load(extract_summary)` task.** It receives that dict through XCom and
  calls `load_step` with the same run id.
- **`load(extract())`.** Declares `extract → load` and passes the value.
- **`auth_events_incremental()`.** Calling the decorated function registers
  the DAG. *If removed:* Airflow finds no DAG in the file.

## `.airflowignore`
`_shared\.py`. *If removed:* Airflow parses `_shared.py` too (it contains the
words "airflow" and "dag", which is the heuristic Airflow uses to pick
files). It finds no DAG, which wastes time and could show confusing warnings.
`test_expected_dags_and_no_helper_parsed_as_a_dag` checks it is skipped.

## Real behaviour (2026-12-23, `bench/results/2026-12-23-m5-airflow/`)
- **First run (07:15 interval).** It failed with the pendulum error and was
  retried by Airflow (tries 1–3 failed, `pipeline_runs.attempt` = 3). After
  the fix and an image rebuild, try 4 succeeded.
- **07:30 and 07:45 runs.** They ran on schedule. The 07:45 run read
  `[07:20, 07:45)`: 1,234 events, 747 inserted, 487 unchanged (the overlap).
- **`airflow backfill create` over Dec 21 09:00–10:00.** It created 4 runs with
  run type `backfill`. All were detected as backfills: 0 inserted, 1,768
  unchanged, watermark untouched.
- **Manual triggers.** The first one failed with
  `KeyError: 'data_interval_start'`. After the fix, a trigger at 08:21 ran
  `[08:00, 08:15)`: 149 events, all unchanged, because the 08:15 run had
  loaded them.
- **Keycloak stopped.** The 08:00 run failed 4 times and the alert arrived at
  the webhook. After Keycloak restarted, the next run's window started at the
  old watermark and loaded the missed interval.

## Edge cases and the tests that cover them (`tests/dags/`, inside the image)
| Check | Test |
|---|---|
| No import errors; exactly the two DAGs; `_shared.py` not parsed | `test_no_import_errors`, `test_expected_dags_and_no_helper_parsed_as_a_dag` |
| Timetable is `CronDataIntervalTimetable`; a trigger at 10:52 owns [10:30, 10:45) | `test_incremental_owns_real_15_minute_intervals` (fails if the schedule becomes a cron string: mutation-tested) |
| catchup off, one active run, backfill param false, extract → load | `test_incremental_run_settings` |
| Every task: ≥1 retry, backoff, 10-min timeout, the alert callback | `test_every_task_retries_with_backoff_and_a_timeout`, `test_every_task_alerts_on_final_failure` |

## What I'd say in an interview
"The DAG is twenty lines of wiring. Each run owns a real 15-minute data
interval, which in Airflow 3 means choosing `CronDataIntervalTimetable`.
Secrets come from Connections read inside tasks, never at parse time. Retries
back off exponentially and only the last failure alerts. Backfills are native
`airflow backfill create` runs, and the task recognises them by run type and
ignores the watermark."

## M6: the `sync_bigquery` task (added 2026-12-23)
```python
@task
def sync_bigquery(load_summary: dict[str, Any]) -> dict[str, Any]:
    settings = pipeline_settings()
    if not settings.bigquery_enabled:
        raise AirflowSkipException("BigQuery not configured (BIGQUERY_PROJECT is empty)")
    from pipeline import bigquery_sync as bq
    ...
sync_bigquery(load(extract()))
```
- **`load_summary` is unused.** Taking `load`'s return value is how TaskFlow
  wires "run after load". A failed load therefore marks this task
  `upstream_failed`, and nothing is copied from a failed load.
- **`AirflowSkipException`.** Ends the task as *skipped* (pink), not
  *success*.
  - "Success" would claim a copy happened.
  - Skipped tasks don't fail the run, so a stack without BigQuery stays
    green.
  - It lives in `airflow.sdk.exceptions` in Airflow 3.
- **The check comes before the import.** With BigQuery off, the Google
  libraries are never loaded in the task.
- **Retries, timeout and alert** come from `DEFAULT_ARGS`, like the other
  tasks. If the copy fails for good:
  - the alert fires;
  - PostgreSQL is already loaded and the watermark has moved;
  - the next run copies the day again, because its fingerprint wasn't
    recorded.
- **`today=datetime.now(UTC).date()`.** Not the data interval: the sync isn't
  about this run's interval but about every changed day in the lookback.

### Real behaviour (2026-12-23)
- The DAG file is mounted live, so the 09:15 run, scheduled minutes after the
  edit, already had the new task.
- Result: extract success, load success, `sync_bigquery` skipped with
  "BigQuery not configured (BIGQUERY_PROJECT is empty)".
- That run's containers still had the M5 image without
  `pipeline/bigquery_sync.py`. It worked because the import comes after the
  skip.

### Test
- `tests/dags/test_dag_integrity.py::test_incremental_run_settings` checks
  the wiring `extract → load → sync_bigquery`.
- `test_sync_bigquery_is_skipped_when_bigquery_is_not_configured` calls the
  task body with BigQuery off and expects `AirflowSkipException`.
