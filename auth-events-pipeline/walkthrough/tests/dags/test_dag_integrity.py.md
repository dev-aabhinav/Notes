# `tests/dags/test_dag_integrity.py`

## What this file is for
It parses `dags/` the way Airflow's DAG processor does, inside the real
Airflow image, and checks the settings correctness depends on. It runs in the
CI job `dags`, and is skipped anywhere Airflow isn't installed.

**Analogy.** Before the new duty roster is pinned up, someone reads it once:
are the names spelled right, does every shift have a start and an end, does
every clerk have the warden's number?

## Concepts met here for the first time
- **`DagBag`.** Airflow's class that imports every file in a folder and
  collects the DAGs and any import errors. It is what the DAG processor uses.
- **`pytest.importorskip("airflow")`.** It skips the whole module if Airflow
  can't be imported. That is why the plain `pytest` run (venv, CI `python`
  job) reports it as skipped.
- **`# noqa: E402`.** It tells ruff that "module-level import not at top of
  file" is intended here: the imports must come after `importorskip`.

## Block by block
- **Docstring.** It carries the exact docker command to run the tests, so
  nobody has to reverse-engineer CI.
- **`coerce_to_core_timetable`.** In Airflow 3 the DAG author's timetable
  object (from `airflow.sdk`) is a *definition*. The scheduler's version
  computes intervals, and this helper converts one to the other. It is
  internal (not public API), so a comment says it is used in tests only.
- **`dagbag` fixture (module scope).** It parses once for all tests. It
  relies on `PYTHONPATH=/repo/dags`, as Airflow does with `sys.path`.
- **`test_no_import_errors`.** `dagbag.import_errors == {}`. This is the
  classic "DAG import test". The parse runs without any Connection or
  Variable defined, so it also proves no DAG reads secrets at import time.
- **`test_expected_dags_and_no_helper_parsed_as_a_dag`.** Exactly the two
  DAG ids exist, and `_shared.py` is not in the parse stats (`.airflowignore`
  works).
- **`test_incremental_owns_real_15_minute_intervals`.** The core timetable is
  a `CronDataIntervalTimetable` with summary `*/15 * * * *`, and a manual
  trigger at 10:52 owns `[10:30, 10:45)`. **Mutation-tested:** with
  `schedule="*/15 * * * *"` this test fails.
- **`test_incremental_run_settings`.** `catchup=False`, `max_active_runs=1`,
  the backfill param defaults to False, and the wiring is `extract → load`.
- **`test_maintenance_runs_daily_with_three_independent_tasks`.**
  `CronTriggerTimetable`, `30 0 * * *`, no upstream tasks, health_check
  retries = 1.
- **`test_every_task_retries_with_backoff_and_a_timeout` /
  `..._alerts_on_final_failure`.** These loop over every task of every DAG,
  so a future task that forgets `DEFAULT_ARGS` fails CI.
- **`dagbag.dags[...]`, not `dagbag.get_dag(...)`.** `get_dag` queries
  Airflow's metadata database (it failed with `no such table: dag` in the
  first try). `.dags` is the in-memory parse result.

## Problems hit while writing it
1. `DagBag(include_examples=False)`: that argument no longer exists in
   Airflow 3.4. Removed it.
2. `ModuleNotFoundError: _shared` when parsing outside Airflow. Fixed by
   adding the DAGs folder to `PYTHONPATH`, mirroring Airflow.
3. `get_dag` needs a metadata DB. Switched to `.dags[...]`.
4. `pip install --user` refused inside the image ("not visible in this
   virtualenv"). Plain `pip install` works.

## What would break if removed
CI would pass with a DAG that fails to import (it silently disappears from
the scheduler) or with a schedule that gives empty intervals.

## M6: `sync_bigquery` (added 2026-12-23)
- The wiring assertion now expects `load → sync_bigquery`, and nothing after
  it.
- **`test_sync_bigquery_is_skipped_when_bigquery_is_not_configured`.**
  - `task.python_callable` is the plain function behind `@task`.
  - `body.__globals__` is the DAG file's module namespace. DagBag imports DAG
    files under generated module names, so `sys.modules["auth_events_incremental"]`
    doesn't work.
  - `monkeypatch.setitem(body.__globals__, "pipeline_settings", ...)` swaps
    the settings reader for one returning settings without BigQuery.
    `monkeypatch` restores it after the test.
  - Calling `body({})` must raise `AirflowSkipException` mentioning
    "not configured".
- 8 tests pass inside the rebuilt image
  (`bench/results/2026-12-23-m6-bigquery/output.txt`).

## M7 (added 2026-12-23)
- `test_expected_dags_and_no_helper_parsed_as_a_dag` now expects three DAG
  ids, including `auth_events_daily_summary`.
- `test_summary_rebuilds_hourly_one_run_at_a_time` checks:
  - the timetable is a `CronTriggerTimetable` with summary `7 * * * *`;
  - `catchup` is False and `max_active_runs` is 1;
  - the only task is `rebuild`.
- The retry/backoff/timeout and alert tests loop over every task of every
  DAG, so they cover the new task without changes.
- 9 DAG tests in the Airflow image, all pass
  (`bench/results/2026-12-23-m7-summaries/checks.txt`).
