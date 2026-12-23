# M5 summary: Airflow schedules the pipeline

Date: 2026-12-23. All data is synthetic.

## What was built and why
**Plain English.** Until M4 the clerk copied the logbook only when someone
told them to (the command line). Now there is an alarm clock that rings
every 15 minutes, hands the clerk a slip with the shift's time range, and
gives them three more tries if something goes wrong. If all tries fail, the
warden's phone rings. Once a day the warden also re-copies yesterday in case
the guard wrote late, checks the bookmark is fresh, and shreds month-old
photocopies.

```mermaid
flowchart LR
    subgraph AF[Airflow 3.4.1, LocalExecutor]
        I["auth_events_incremental<br/>*/15, CronDataIntervalTimetable"] --> E[extract] --> L[load]
        M["auth_events_maintenance<br/>00:30 UTC"] --> R[reconcile_previous_day]
        M --> H[health_check]
        M --> T[retention]
    end
    E & L & R & H & T -. final failure .-> A["alert_on_failure<br/>log + optional webhook"]
    E --> RAW[(raw_events)]
    L --> FACT[(fact_auth_events<br/>+ watermark, same txn)]
```

1. **Airflow in Docker Compose (ADR 0024).**
   - An image built `FROM apache/airflow:3.4.1-python3.12` with the pipeline
     installed `--no-deps` and checked with `pip check`.
   - Services: a separate metadata Postgres, a one-shot init (schema + admin
     user), api-server on port 8081, scheduler, DAG processor, and a one-shot
     `pipeline-migrate`. `docker compose up` starts the schedule.
2. **Secrets as Airflow Connections/Variables.** `AIRFLOW_CONN_*` and
   `AIRFLOW_VAR_*` are built from `.env`, so they are never in git and never
   in the metadata DB. They are read inside tasks, never at parse time.
3. **Thin DAGs, logic in `pipeline/`.** `orchestration.py` holds the
   interval rules and the two task bodies, `alerts.py` the alert, and
   `maintenance.py` the reconciliation day, health check and retention. All
   of it is tested without Airflow.
4. **The incremental DAG.**
   - Each run owns a real data interval (`CronDataIntervalTimetable`, since
     Airflow 3's default gives empty ones).
   - Tasks `extract → load`, so a load retry replays raw pages instead of
     calling Keycloak.
   - `catchup=False`, `max_active_runs=1`.
   - 3 retries with exponential backoff, a 10-minute timeout, and an alert on
     final failure.
   - Backfills via `airflow backfill create` ignore the watermark.
5. **The maintenance DAG.** Three independent daily tasks. This delivers the
   M4 promises: the 30-day retention (ADR 0020) and the reconciliation of the
   previous day.
6. **The watermark gap fix (ADR 0025).** It is found and fixed in this
   milestone; see problem 2.
7. **Tests.** 24 new unit tests (`test_orchestration.py`), 9 new integration
   tests (`test_orchestration_steps.py`), 1 new state test (the gap rule; 1
   updated), and 7 DAG integrity tests that run inside the image in a new CI
   job (`dags`).
8. **Docs.** ADRs 0024 and 0025, the new `docs/RUNBOOK.md`, and updates to
   ARCHITECTURE, IDEMPOTENCY_AND_LATE_DATA, DATA_MODEL, DATA_QUALITY, README
   and the ADR notes on 0018 and 0020.

## Problems hit and how they were solved
1. **The first real run failed:** `AttributeError: 'datetime.timedelta'
   object has no attribute '_to_microseconds'`.
   - Cause: Airflow gives tasks pendulum `DateTime`s. Subtracting two gives a
     pendulum `Interval`, and `Interval // timedelta(milliseconds=1)` raises
     inside `window.to_epoch_ms`.
   - Fix: `plain_utc()` converts at the Airflow boundary, field by field
     (exact). A test uses a datetime subclass whose `-` raises.
   - Airflow retried the run 3 times; after the rebuild, try 4 succeeded.
2. **The watermark jumped over 14 unloaded hours. This was the important
   one.**
   - On first start, the maintenance DAG reconciled Dec 22 as a backfill
     while the watermark was still Dec 21 09:46.
   - `GREATEST` moved it to Dec 23 00:00. Nothing would ever have read
     `[Dec 21 09:46, Dec 21 23:50)` again.
   - Fix: the watermark moves only if the loaded window starts at or before
     it (`ON CONFLICT … DO UPDATE … WHERE`).
   - Repair: a CLI backfill of the range inserted **866 events** that would
     otherwise have been lost silently.
   - A mutation check (rule removed → test fails) proves the test.
3. **Manual triggers failed:** `KeyError: 'data_interval_start'` and
   `KeyError: 'logical_date'`.
   - In Airflow 3 a manual run has neither.
   - Fix: a manual incremental run owns the last full 15-minute interval
     before `run_after` (the CLI's rule, now shared in `window.py`), and the
     maintenance DAG falls back to `run_after`.
4. **The image build tried to download setuptools** (build isolation), which
   failed through this environment's TLS proxy. `--no-build-isolation` uses
   the image's own setuptools 84, so the build needs no network anywhere.
5. **DAG test API surprises in Airflow 3.4:**
   - `DagBag(include_examples=...)` is gone.
   - `get_dag()` needs a metadata DB (use `.dags[...]`).
   - The SDK timetable has no `.summary` (convert with
     `coerce_to_core_timetable`).
   - Parsing outside Airflow needs the DAGs folder on `PYTHONPATH`.
6. **Smaller test fixes.**
   - A new state test inherited a watermark from an earlier test in the same
     module, so it now clears the row first.
   - A health test used category `login_success`, which the table's CHECK
     rejects; the real category is `success`.

## Verified results (2026-12-23, 4 vCPU / 15 GiB, Docker 29.9.3; `bench/results/2026-12-23-m5-airflow/`)
| Check | Result |
|---|---|
| Stack | 8 services healthy or up, `airflow-init` and `pipeline-migrate` exit 0, Airflow 3.4.1, both DAGs unpaused, no import errors |
| Scheduled runs | 07:30 → 553 inserted; 07:45 → 1,234 extracted, 747 inserted, 487 unchanged (overlap) |
| Retries | First run: tries 1–3 failed (bug), try 4 succeeded (`attempt = 4`) |
| Airflow backfill, Dec 21 09:00–10:00 | 4 runs with run type backfill; 0 inserted, 1,768 unchanged; watermark untouched |
| Watermark bug repair | 1,428 extracted, 866 inserted, 562 unchanged; watermark not moved by the backfill |
| Keycloak stopped 07:50 | 08:00 run tries at 08:00:00, 08:01:41, 08:04:14, 08:08:48; webhook received the alert (DAG, task, run, try 4, error, log link); `pipeline_runs` = failed, attempt 4, `KeycloakUnavailableError` |
| Self-healing | 08:15 run read `[07:35, 08:15)`, covering the failed interval: 409 inserted, 504 unchanged |
| Health check | First start: failed correctly (watermark 2,742 min behind). After the fixes: passed |
| Retention | Returned `{'raw_events_deleted': 0, 'quarantine_events_deleted': 0}` (nothing older than 30 days) |
| Manual triggers after the fix | Incremental run owned `[08:00, 08:15)` (149 unchanged); maintenance: 3/3 tasks succeeded |
| Fact table | 6,545 rows = 6,545 distinct keys; default partition 0 |
| Tests | 261 passed, 1 skipped (host); 7 passed (DAG tests inside the image) |

These are functional checks, not performance measurements. Timings are
single runs.

## Key decisions and trade-offs
- **`--no-deps` + `pip check`** instead of letting pip resolve: Airflow's
  pinned libraries stay intact, and a mismatch fails the build. The cost is
  that a new pipeline dependency must also be in Airflow's constraints (or be
  added deliberately).
- **Two tasks, not one or five.** Retrying the load doesn't touch Keycloak,
  and the UI shows which step failed. More tasks would need big XComs or more
  staging tables.
- **`catchup=False`.** The watermark refills gaps; history uses
  `airflow backfill create`.
- **Env-var Connections** instead of UI-created ones: reproducible from
  `.env`. A secrets backend is the production swap.
- **FAB auth** instead of Airflow 3's SimpleAuthManager: a fixed login from
  `.env`.
- **No triggerer:** no deferrable tasks.
- **Health check limit of 1 hour:** about four missed runs. The check runs on
  the same scheduler, so a dead scheduler needs an external heartbeat (noted
  for SYSTEM_DESIGN).
- **Contiguous watermark rule** rather than tracking loaded ranges: one
  timestamp stays enough, because scheduled runs always load contiguous time.

## How to run it
```bash
cp .env.example .env          # fill every CHANGE_ME (generators in the comments)
docker compose up -d --build
docker compose ps             # all healthy; airflow-init / pipeline-migrate exited 0
# UI: http://localhost:8081  (AIRFLOW_ADMIN_USERNAME / AIRFLOW_ADMIN_PASSWORD)
docker compose exec airflow-scheduler airflow dags list-runs auth_events_incremental
docker compose exec airflow-scheduler airflow backfill create --dag-id auth_events_incremental \
  --from-date 2026-12-21T09:00:00+00:00 --to-date 2026-12-21T09:45:00+00:00
pytest && pytest -m integration
# DAG tests inside the image: command at the top of tests/dags/test_dag_integrity.py
```
Operating it: `docs/RUNBOOK.md` in the project repo.

## 10 interview questions with model answers
1. **How does each Airflow run know what data to read?**
   It owns its data interval `[start, end)`, and the extract window is
   `[min(watermark, start) - overlap, end)`. In Airflow 3, a cron string
   gives `CronTriggerTimetable` with zero-length intervals, so I set
   `CronDataIntervalTimetable` explicitly and fail any run whose interval is
   empty.
2. **Why keep DAGs thin?**
   Airflow decides when and which interval; plain functions do the work with
   the connection and client passed in. I test retries, failures and
   backfills without Airflow, and the DAG files are just wiring.
3. **Why split extract and load into two tasks?**
   The raw API responses are stored first, so a failed load retries from raw
   without calling Keycloak again, and the UI shows which step broke. The
   transform stays inside load, because passing a DataFrame between tasks
   would mean a big XCom or another staging table.
4. **What happens when Keycloak goes down?**
   The extract task retries 3 times with exponential backoff. I measured
   tries at 0, +1.7, +4.2 and +8.8 minutes. After the last try an alert goes
   to the log and a webhook, and the run is recorded as failed. The watermark
   didn't move, so the next run's window started at the old watermark and
   loaded the missed interval: 409 new rows.
5. **How do you backfill?**
   `airflow backfill create --from-date --to-date`. The task sees run type
   `backfill` and ignores the watermark. The idempotent load reports
   already-loaded rows as unchanged: 1,768 unchanged, 0 inserted in my test.
   It never moves the watermark backwards or across a gap.
6. **What's the most serious bug you found in M5?**
   A backfill of a later day moved the watermark forward over 14 unloaded
   hours. `GREATEST` prevents backwards moves, not forward jumps. The fix:
   the watermark only moves if the loaded window starts at or before it. A
   backfill recovered 866 events that would have been lost silently.
7. **How do secrets get to the tasks?**
   As Airflow Connections and Variables defined by `AIRFLOW_CONN_*` /
   `AIRFLOW_VAR_*` env vars from an untracked `.env`. They are read inside
   tasks, not at parse time, and masked in logs. Production would use a
   secrets backend; that is a config change.
8. **How do you make sure Airflow's dependencies don't break?**
   I extend the official image and install my package with `--no-deps`, so
   nothing Airflow pinned changes. Then `pip check` fails the build if my
   version ranges aren't satisfied.
9. **How are the DAGs tested?**
   CI builds the real image and runs pytest inside it. It checks: no import
   errors, the timetable type and a computed interval, catchup and
   max_active_runs, and retries, timeout and alert callback on every task.
   Turning the schedule back into a cron string makes the test fail.
10. **How do you catch late events and silent failures?**
    A daily DAG reconciles yesterday as a backfill, and the idempotent load
    only inserts what's missing. A health check alerts if a watermark is more
    than an hour behind (it fired correctly on first start, 2,742 minutes).
    The same DAG enforces 30-day retention on raw data.

## 5 teach-back questions for you (answer in chat)
1. In your own words, why does Airflow 3's `schedule="*/15 * * * *"` break an
   incremental extract, and what two things in this project protect against
   it?
2. Draw (or describe) the watermark before and after the bad reconciliation
   on first start. Which exact condition in the new SQL stops it, and why do
   scheduled runs always pass that condition?
3. Keycloak is down from 10:05 to 10:40. Walk through what Airflow, the
   alert, `pipeline_runs` and the watermark do for the 10:15, 10:30 and 10:45
   runs.
4. Why does the `load` task call `resume_run` instead of `start_run`, and
   what would `pipeline_runs.attempt` show for "extract succeeded, load
   failed twice, then succeeded"?
5. Why is the Airflow image built with `--no-deps` followed by `pip check`?
   What would go wrong with each one removed?
