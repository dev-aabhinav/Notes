# `pipeline/orchestration.py`

## What this file is for
These are the two Airflow task bodies (`extract_step`, `load_step`) and the
small rules around them. Airflow itself is never imported here, so every line
is unit-tested in CI without installing Airflow. The DAG files only read
Airflow's context and call these functions.

**Analogy.** Airflow is the alarm clock that rings every 15 minutes and says
"copy the logbook for 10:30–10:45 now". This file is the instruction card
pinned next to the clock:
1. Write "started" in the shift log.
2. Photocopy the pages.
3. Hand the clerk a sticky note with only the page count (not the pages).
4. The clerk copies the photocopies neatly into the register, moves the
   bookmark, and writes "done" in the shift log.

```mermaid
flowchart TD
    A["Airflow context<br/>data_interval_start / end (absent for manual runs),<br/>run_after, run_id, run_type, params"] --> RI["run_interval()<br/>plain UTC datetimes; manual run →<br/>last full 15 min; refuse an empty interval"]
    A --> IB["is_backfill()<br/>run_type == backfill or params.backfill"]
    C["Connections keycloak_pipeline, warehouse<br/>Variable ip_hash_key"] --> SE["settings_env() → load_settings()"]
    RI --> EX["extract_step<br/>start_run → run_extract<br/>(fail_run on error)"]
    IB --> EX
    SE --> EX
    EX -->|"XCom: {attempt, events_extracted,<br/>extract_seconds, streams}"| LO["load_step<br/>resume_run → user lookup → run_load<br/>→ finish_run (fail_run on error)"]
```

## Concepts met here for the first time
- **Data interval.** In Airflow, every scheduled run "owns" a time range
  `[data_interval_start, data_interval_end)`. The run for 10:30–10:45 is
  *created* at 10:45, when that range is complete. The **logical date** is the
  interval start (10:30). This is why the incremental DAG knows exactly which
  window to read.
- **Timetable.** The object that decides when runs happen and which interval
  each owns. `CronDataIntervalTimetable` gives intervals between cron ticks.
  `CronTriggerTimetable` gives a point in time (start == end). Airflow 3 uses
  the trigger kind for a plain cron string. That is the trap `run_interval`
  guards against.
- **pendulum.** A datetime library; Airflow gives tasks `pendulum.DateTime`
  objects (a subclass of `datetime`). Subclasses can behave differently.
  Here, subtracting two of them returns a pendulum `Interval`, and
  `Interval // timedelta(...)` raises.
- **Protocol (typing).** "Anything with these attributes fits." `ConnectionLike`
  describes the fields of an Airflow Connection, so tests can pass a small fake
  object, and mypy still checks the code.
- **XCom.** "Cross-communication": a small value one task returns and the next
  task receives. Airflow stores it in its metadata DB, so it must be small and
  JSON-able. Data never goes through XCom here, only counts.
- **Run type.** Airflow labels each run: `scheduled`, `manual`, `backfill`,
  `asset_triggered`. `airflow backfill create` produces `backfill` runs.

## Block by block
- **Module docstring.** It lists what lives here and why Airflow is kept out
  (ADR 0001). *If removed:* nothing breaks, but the reason for the split is no
  longer written down next to the code.
- **`BACKFILL_RUN_TYPE = "backfill"`.** The value of Airflow's
  `DagRunType.BACKFILL_JOB`, as a plain string, so this module doesn't import
  Airflow.
- **`class ConnectionLike(Protocol)`.** `host`, `port`, `login`, `password`,
  `schema`, `extra_dejson`. These are the names Airflow's `Connection` uses.
  `schema` is confusingly named: for postgres it holds the **database name**,
  and for http it holds the **URL scheme** ("http"/"https").
  `extra_dejson` is the JSON "extra" field already parsed into a dict.
- **`plain_utc(value)`.** Converts to UTC, then rebuilds a standard
  `datetime` field by field (year … microsecond).
  - *Why not `value.replace(...)`?* On a subclass, `replace` returns the
    subclass again.
  - *Why not `datetime.fromtimestamp(value.timestamp(), UTC)`?* `timestamp()`
    is a float and can lose a microsecond.
  - *If removed:* the first real Airflow run failed exactly like that
    (`'datetime.timedelta' object has no attribute '_to_microseconds'`, from
    `window.to_epoch_ms`).
- **`run_interval(start, end, run_after)`.**
  - If `start` or `end` is `None`, this is a **manual run**. In Airflow 3 a run
    triggered by hand has no logical date and no data interval (the first
    manual trigger failed with `KeyError: 'data_interval_start'`). It then
    owns `last_full_interval(run_after)`, the same rule the CLI uses
    (`window.last_full_interval`, moved there from `__main__.py` so both share
    it).
  - Otherwise it applies `plain_utc` to both, then
    `if end <= start: raise EmptyIntervalError(...)`. The error message names
    the fix (use `CronDataIntervalTimetable`).
  - `run_after` is the moment Airflow was allowed to start the run. For a
    manual run, that's the click.
  - *If the check were removed* and someone switched the schedule to a cron
    string, every run would have `start == end`. The extract window
    `[min(watermark, start) - overlap, end)` would still be non-empty because
    of the overlap, so runs would *seem* fine, while each window ends at the
    run's own logical time and the meaning of "interval" is lost. A loud
    failure is better.
- **`reference_time(logical_date, run_after)`.** The logical date if there is
  one, else `run_after`, as a plain UTC datetime. The maintenance DAG uses it
  to decide "yesterday" for manual runs too (before the fix:
  `KeyError: 'logical_date'`).
- **`is_backfill(run_type, params)`.**
  `str(getattr(run_type, "value", run_type))` handles both a plain string and
  Airflow's str-enum. Then `== "backfill"` or `params["backfill"]` is true.
  - *Why `.value`?* How a str-enum prints (`str()`) differs between Python
    versions and libraries; `.value` is always the raw string.
- **`settings_env(base, keycloak, warehouse, ip_hash_key)`.** It starts from
  `base` (the container's environment: overlap, page size, …) and overwrites
  the address and secret keys with values from the Connections and the
  Variable. The result is a plain dict, fed to the same `load_settings()` the
  CLI uses, so the validation rules (missing secret → `ConfigError`) are
  shared.
  - The Keycloak URL is built as `scheme://host[:port]`.
  - The realm defaults to `demo` if the Connection's extra has none.
  - *If Connections did not override `base`:* a stale `WAREHOUSE_PASSWORD`
    left in the container's env could win. The unit test sets one and checks
    the Connection's value wins.
- **`extract_step(...)`.**
  - `start_run` first: the run row exists (status `running`, attempt counted)
    before any network call.
  - Then `run_extract` inside `try`. On any `BaseException`, `fail_run`
    records `Type: message`, and `raise` hands the error back to Airflow,
    which retries.
  - It returns a small dict: `attempt`, `events_extracted`,
    `extract_seconds`, and per-stream counts.
- **`load_step(...)`.**
  - `resume_run` sets the row back to `running` without counting an attempt:
    a retry of *load* is not a new extraction.
  - The user lookup is timed separately (`step_seconds.user_lookup`). Then
    `run_load` (transform → validate → quarantine → `commit_load`).
  - `LoadResult.metrics(...)` combines the load's counts with the numbers the
    extract step passed in. Then `finish_run`.
  - Errors → `fail_run` + re-raise, same as above.

## Edge cases and the tests that cover them
| Case | Expected | Test |
|---|---|---|
| Airflow passes pendulum datetimes | Plain `datetime`, exact to the µs | `test_plain_utc_returns_a_standard_datetime_exactly` (a subclass whose `-` raises) |
| Interval start == end (trigger timetable) or reversed | `EmptyIntervalError` naming the fix | `test_run_interval_refuses_an_empty_or_reversed_interval` |
| Manual run: no data interval | Last full 15 minutes before `run_after` (08:18:17 → [08:00, 08:15)) | `test_a_manual_run_without_data_interval_owns_the_last_full_interval` |
| No logical date | `run_after`, converted to UTC | `test_reference_time_prefers_logical_date_then_run_after` |
| Run type as string or str-enum; param true/false | Correct boolean | `test_is_backfill` (6 cases) |
| Connection fields missing port/schema/extra | `http://host`, realm `demo` | `test_settings_env_defaults_for_optional_connection_fields` |
| Client secret missing in the Connection | `ConfigError` naming it | `test_settings_env_missing_secret_still_fails_in_load_settings` |
| Extract then load, like Airflow | Run `running` after extract, `success` after load; watermark = interval end | `test_extract_then_load_like_airflow` |
| Load fails (Keycloak user list down), then Airflow retries load | `failed` with the error, nothing half-loaded; retry → `success`, attempt still 1 | `test_load_failure_marks_run_failed_and_its_retry_succeeds` |
| A finished run is cleared and re-run | attempt 2, 0 inserted, 5 unchanged | `test_rerunning_a_finished_run_changes_nothing` |
| Extract fails | `failed`, `TimeoutError: read timed out` | `test_extract_failure_is_recorded` |
| Load without extract | `LookupError` | `test_load_without_extract_is_refused` |

## What I'd say in an interview
"The task bodies are plain functions with the database connection and API
client passed in, so I test retries and failures without Airflow. Airflow
only supplies the interval and the run id. Three Airflow-specific traps are
handled at the boundary: Airflow 3's default cron timetable has empty
intervals, manual runs have no interval at all, and Airflow's pendulum
datetimes don't mix with stdlib timedelta maths."
