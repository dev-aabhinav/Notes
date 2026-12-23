# `dags/auth_events_daily_summary.py`

## What this file is for
This is Airflow DAG 2. **Every hour at :07 UTC** it rebuilds the last 3 days
of the summary tables and `suspicious_activity`. It has one task, `rebuild`,
which calls `pipeline.summaries`. All the logic is there; this file only
wires it to a schedule.

**Plain English.** The warden asks the report writer to rewrite the last
three days of the report every hour, a few minutes after the clerk has copied
the newest page. Today's report fills in during the day, and a late entry
reaches its day within the hour.

```mermaid
sequenceDiagram
    participant S as Scheduler
    participant T as task rebuild
    participant P as pipeline.summaries
    participant DB as warehouse
    Note over S: :00 auth_events_incremental loads new events
    S->>T: :07 trigger (logical_date = 10:07)
    T->>T: when = reference_time(logical_date, run_after)
    T->>P: lookback(when.date()) → (D-2, D)
    T->>P: rebuild_summaries(conn, D-2, D)
    P->>DB: lock, one REPEATABLE READ transaction, DELETE + INSERT x4, COMMIT, unlock
    P-->>T: RebuildResult
    T-->>S: return summary() (shown in the UI as the task's return value)
```

## Concepts (first time they appear)
- **Daily-grain table refreshed hourly.** The *grain* is what one row
  represents (a day, or a user-day). How often you recompute it is a
  separate choice. Recomputing hourly lets today's partial day appear on the
  dashboard and keeps late data fresh.
- **`CronTriggerTimetable` vs `CronDataIntervalTimetable`** (both seen in
  M5):
  - The trigger timetable runs *at* the cron time, and `logical_date` is
    that time.
  - The data-interval timetable runs at the *end* of an interval, and
    `logical_date` is the interval's *start*.
  - DAG 2 needs a point in time ("now, rebuild the last 3 days"), not an
    interval of data, so it uses the trigger timetable.

## Block by block

### Docstring (`doc_md=__doc__`)
It lists the four tables and explains the hourly choice. Airflow shows it on
the DAG's page, so an operator reads the "why" where they look.

### Imports
- `_shared` provides `DEFAULT_ARGS` (2 retries, exponential backoff, a
  timeout, failure alert) and `pipeline_settings()` (secrets from Airflow
  Connections/Variables).
- `pipeline.orchestration.reference_time` is the same helper the maintenance
  DAG uses.
- `pipeline.summaries` holds the logic.

### `@dag(...)`
| Argument | Value | Why |
|---|---|---|
| `schedule` | `CronTriggerTimetable("7 * * * *", timezone="UTC")` | :07 is after the :00 incremental run has loaded |
| `start_date` | 2026-12-01 UTC | In the past, so the schedule is active immediately |
| `catchup` | False | Every run recomputes the same days from scratch; replaying missed hours would add nothing |
| `max_active_runs` | 1 | One rebuild at a time (the advisory lock also guarantees it) |
| `dagrun_timeout` | 30 min | A rebuild takes well under a second; 30 minutes means something is stuck |
| `default_args` | `DEFAULT_ARGS` | Retries, backoff and the failure alert, as for the other DAGs |

### The task `rebuild`
```python
when = reference_time(context.get("logical_date"), context["dag_run"].run_after)
```
- Scheduled runs have a `logical_date` (the trigger time).
- **Manual runs in Airflow 3 have none**, so `reference_time` falls back to
  `run_after` (when it was triggered).
- `.date()` is the UTC day (the timetable is in UTC).
- Settings are read **inside** the task, not at the top of the file, so
  parsing the DAG never touches secrets.
- The return value (a small JSON-able dict) is pushed to XCom and shown in
  the UI, for example
  `{'first_day': '2026-12-21', ..., 'rows': {...}, 'seconds': 0.036}`.

## Edge cases and the tests that cover them
| Case | Test |
|---|---|
| DAG parses; no helper parsed as a DAG; three DAG ids | `tests/dags/test_dag_integrity.py::test_expected_dags_and_no_helper_parsed_as_a_dag` |
| Trigger timetable `7 * * * *`, no catchup, one run at a time, one task | `test_summary_rebuilds_hourly_one_run_at_a_time` |
| Retries with backoff and a timeout; failure alert | `test_every_task_retries_with_backoff_and_a_timeout`, `test_every_task_alerts_on_final_failure` (they loop over every task of every DAG) |
| Live: scheduled 10:07 run and a manual run, both successful | `bench/results/2026-12-23-m7-summaries/output.txt` |

## What would break if removed
- **The `run_after` fallback.** "Trigger DAG" in the UI fails with no date
  (this happened in M5 for the maintenance DAG, hence the shared helper).
- **`catchup=False`.** After a day's downtime, Airflow would queue 24
  identical rebuilds.
- **Reading settings inside the task.** A missing secret would break the
  DAG *parse*, and the DAG would disappear from the UI instead of failing
  one task visibly.
