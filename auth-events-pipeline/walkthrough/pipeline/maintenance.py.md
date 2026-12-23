# `pipeline/maintenance.py`

## What this file is for
The daily housekeeping run by the `auth_events_maintenance` DAG: decide which
day to reconcile, check health, and delete expired raw and quarantined data.

**Analogy.**
- **Health check:** every morning the warden checks two things. Is the clerk's
  bookmark recent, meaning nobody stopped copying? And is anything filed in
  the "no date" folder?
- **Reconciliation:** the clerk re-copies all of yesterday's logbook. Copying
  twice never makes two entries, so this only adds lines the guard wrote very
  late.
- **Retention:** photocopies and the "check later" tray are shredded after 30
  days. The neat register, which has no raw IPs, is kept.

```mermaid
flowchart LR
    subgraph DAG[auth_events_maintenance, 00:30 UTC]
        R[reconcile_previous_day] 
        H[health_check]
        T[retention]
    end
    R --> PD["previous_day(logical_date)<br/>→ [D-1 00:00, D 00:00)"] --> RP["run_pipeline(backfill=True,<br/>run_id=reconcile__D-1)"]
    H --> HP["health_problems: watermark lag ≤ 1 h?<br/>default partition empty?"] -->|"any problem"| HE[HealthCheckError → alert]
    T --> AR["apply_retention: DELETE raw_events,<br/>quarantine_events older than 30 days<br/>(one transaction)"]
```

## Concepts met here for the first time
- **Reconciliation.** Periodically re-processing a wider range to catch what
  the fast incremental path missed. It is safe only because the load is
  idempotent.
- **Freshness / data lag.** How far behind "now" the newest loaded data is. A
  growing lag is the symptom of a silent failure: a paused DAG, or a scheduler
  that is down.
- **Retention policy.** How long data is kept. Here 30 days for raw payloads,
  which contain real IPs and usernames (ADR 0020).

## Block by block
- **Constants.**
  - `RAW_RETENTION_DAYS = QUARANTINE_RETENTION_DAYS = 30`, from ADR 0020.
  - `MAX_WATERMARK_LAG = 1 h`. A healthy watermark is up to about 15 minutes
    behind, plus run time. An hour means about four runs in a row did not
    load.
  - These are deliberately constants, not settings: nothing needs to change
    them yet (YAGNI). They are parameters of the functions, so tests can pass
    other values.
- **`previous_day(logical_date)`.** Converts to UTC, takes `.date()`, and
  subtracts one day. The interval is built with `datetime.combine(day,
  time(0), UTC)`, which returns a standard `datetime` even when Airflow passes
  a pendulum object.
  - *UTC matters:* 01:00 in India on Dec 23 is 19:30 UTC on Dec 22, so
    "yesterday" is Dec 21. The test covers it.
- **`reconcile_run_id(day)`.** Returns `reconcile__YYYY-MM-DD`. It is stable,
  so a re-run of the task reuses the run id: raw pages are replaced, and
  `attempt` goes up.
- **`health_problems(conn, now, max_lag)`.** Returns a list of sentences, one
  per problem. An empty list means healthy.
  - For each stream: no watermark, or a lag over the limit (in minutes).
  - Then `SELECT count(*) FROM fact_auth_events_default`. The load always
    creates the day's partition first, so rows there mean a bug or a manual
    insert. Those rows would also block creating that day's partition later.
  - It returns all problems, not just the first, so one alert tells the whole
    story.
- **`check_health`.** Raises `HealthCheckError("; ".join(problems))`. Raising
  is how a task fails in Airflow, which triggers the alert callback.
- **`apply_retention`.** Two `DELETE … WHERE ts < now - N days` statements,
  using indexed columns (`raw_events.fetched_at`, `quarantined_at`), inside
  one `conn.transaction()`. `rowcount` gives the numbers deleted.
  - *Why one transaction?* So a crash leaves both done or neither. Either way,
    tomorrow's run finishes the job; deletes by age are idempotent.
  - *What it never touches:* `fact_auth_events`, which holds only hashed IPs.
  - *If removed:* raw IPs would be kept for ever, against ADR 0020's privacy
    promise.

## The reconciliation and the watermark (the M5 bug)
On the first start, the reconcile task ran immediately, for Dec 22. Its load
moved the watermark from Dec 21 09:46 to Dec 23 00:00. That jumped over 14
unloaded hours, which turned out to hold 866 events. The fix is in
`state.advance_watermark` (ADR 0025): a window may only move the watermark if
it starts at or before it. Reconciliation is safe now in any state.

## Edge cases and the tests that cover them
| Case | Expected | Test |
|---|---|---|
| "Yesterday" across time zones and a year end | Correct UTC day, plain datetimes, 24 h interval | `test_previous_day` (3 cases, pendulum-like subclass) |
| No watermarks yet | Two "no watermark" problems | `test_health_reports_missing_and_stale_watermarks_and_default_rows` |
| One stream 2 h behind | One problem, "120 min behind (limit 60 min)" | same |
| A row in the default partition | `HealthCheckError` mentioning it | same |
| Everything fresh | No exception | `test_health_passes_when_everything_is_fresh` |
| Rows 31 and 29 days old | Only the 31-day ones deleted, in both tables; a second run deletes 0 | `test_retention_deletes_only_expired_raw_pages_and_quarantine` |

## What I'd say in an interview
"Incremental runs are fast but can miss very late events, so a daily job
re-reads yesterday as a backfill. The idempotent load turns that into 'insert
only what's missing'. The same DAG alerts on stale watermarks, which catches
silent failures where nothing errors, and enforces the 30-day retention on raw
data."
