# `dags/auth_events_maintenance.py`

## What this file is for
A daily DAG (00:30 UTC) with three independent tasks: reconcile yesterday,
check health, apply retention. The logic is in `pipeline/maintenance.py`
(see its walkthrough).

**Analogy.** The warden's morning round. Re-copy yesterday's logbook in case
the guard wrote something late. Check the clerk's bookmark is fresh. Shred
month-old photocopies. If one chore fails, the others still get done.

```mermaid
flowchart LR
    T["CronTriggerTimetable '30 0 * * *' UTC<br/>logical_date = 00:30 today"] --> R[reconcile_previous_day]
    T --> H["health_check (retries=1)"]
    T --> X[retention]
```

## Concepts met here for the first time
- **Trigger timetable on purpose.** This DAG needs a moment ("now, once a
  day"), not an interval. It computes "yesterday" itself from `logical_date`,
  so `CronTriggerTimetable` is right here, while it would be wrong for the
  incremental DAG. Same library, two different choices, each for a reason.
- **Independent tasks.** No arrows between them, so Airflow may run them in
  parallel. One failing does not mark the others "upstream_failed".
- **Per-task override.** `@task(retries=1)` overrides `DEFAULT_ARGS` for just
  that task.

## Block by block
- **Docstring.** It becomes the DAG's page text in the UI.
- **`schedule=CronTriggerTimetable("30 0 * * *", timezone="UTC")`.** 00:30
  gives the last 15-minute run of the day (23:45–00:00, which runs at 00:00)
  time to finish before yesterday is reconciled.
- **`catchup=False`, `max_active_runs=1`, `dagrun_timeout=1 h`.** A day of
  events is a few thousand rows, well within that.
- **`reconcile_previous_day`.**
  - `reference_time(context.get("logical_date"), dag_run.run_after)` picks
    the time. Manual runs in Airflow 3 have no logical date; the first manual
    trigger failed with `KeyError: 'logical_date'`.
  - `previous_day(...)` gives `(day, start, end)`.
  - It calls `run_pipeline(..., reconcile_run_id(day), start, end,
    backfill=True)`, which records its own `pipeline_runs` row.
  - If `rows_inserted > 0`, it logs a warning. That is not an error, but many
    late rows would mean the 10-minute overlap is too short.
  - It returns the day and the metrics (XCom, visible in the UI).
- **`health_check` (`retries=1`).** `check_health(conn, now)` raises if a
  watermark is more than 1 h behind or the default partition has rows. One
  retry only: a stale watermark won't fix itself in minutes. The failure
  callback then alerts.
- **`retention`.** `apply_retention(conn, now)` returns the deleted counts as
  a dict, so they show in the UI.
- **The three calls with no `>>`.** They are independent on purpose. *If they
  were chained* (`reconcile >> health`), a Keycloak outage that broke
  reconciliation would also skip the health check, the very check that should
  report the outage.

## What happened on the first start (and why ADR 0025 exists)
With catchup off, Airflow ran the most recent missed interval as soon as the
DAG appeared: it reconciled Dec 22 at once. At that moment the 15-minute DAG
had not run yet. The watermark was still Dec 21 09:46, from M4. The
reconciliation's load moved it to Dec 23 00:00, skipping 14 hours. Fixed in
`state.advance_watermark` and repaired with a backfill (866 events).

## Real behaviour (2026-12-23)
- **Reconcile of Dec 22.** 0 events (the stack was down that whole day). Its
  run row is `reconcile__2026-12-22`, status success.
- **Health check on first start: a true positive.** At 07:29 the watermark
  was 2,742 minutes behind, because the stack had been down for two days.
  The task failed and alerted, as it should. Its retry saw 449 minutes:
  by then the bug had moved the watermark to Dec 23 00:00.
- **Manual trigger after the fixes (08:21).** All three tasks succeeded: both
  watermarks were fresh, retention found nothing older than 30 days, and the
  reconciliation of Dec 22 found 0 events.

## Tests
- `tests/dags/test_dag_integrity.py::test_maintenance_runs_daily_with_three_independent_tasks`:
  `CronTriggerTimetable`, `30 0 * * *`, no upstream tasks, health_check
  retries = 1.
- The task bodies' logic: `tests/integration/test_orchestration_steps.py`
  (health and retention) and `tests/unit/test_orchestration.py`
  (`previous_day`).

## What I'd say in an interview
"A daily DAG re-reads yesterday as a backfill to catch events later than the
overlap. It also alerts if the watermark is stale, which catches failures
that never raise, like a paused DAG, and deletes raw data after 30 days for
privacy. The three tasks are independent, so one failure can't hide another."
