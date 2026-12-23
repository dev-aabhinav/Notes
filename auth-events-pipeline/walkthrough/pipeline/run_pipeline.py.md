# `pipeline/run_pipeline.py`, `pipeline/runs.py`, and the `load` / `run` CLI commands

## What they are for
`run_pipeline` is one whole run: extract → transform → validate → load,
recorded in `pipeline_runs`. `run_load` is the second half alone (from raw).

**Analogy.** The shift log at the gate office: when a clerk starts a shift
he writes "started", and at the end "done: 263 new lines, 337 already copied,
0 doubtful", or "failed: why". If he's replaced mid-shift (a retry), the
same log line gets "attempt 2".

```mermaid
flowchart TD
    S["start_run → status running<br/>(attempt+1 on retry, committed)"] --> E[run_extract]
    E --> U["user_lookup(api.list_users())"]
    U --> L["run_load: read windows → run_transform → commit_load"]
    L --> F["finish_run → success + metrics (committed)"]
    E -. error .-> X["fail_run → failed + error (committed), re-raise"]
    U -. error .-> X
    L -. error .-> X
```

## `runs.py`
- `start_run`: `INSERT … ON CONFLICT (run_id) DO UPDATE SET attempt =
  attempt + 1, status = 'running', …`. An Airflow retry reuses the run id, so
  attempts are counted, not duplicated. `COALESCE` keeps the interval if a
  later call (e.g. the CLI `load`) doesn't know it.
- `finish_run`: stores counts, watermarks and step seconds (jsonb).
- `fail_run`: `ExceptionType: message`, capped at 2,000 characters, no
  traceback (tracebacks go to logs, not tables).
- Each is a single statement on an autocommit connection, so it commits on its
  own, **outside** the load's transaction. That's deliberate: when the load
  rolls back, the "failed" status must still be saved.

## `run_pipeline.py`
- `KeycloakReader` Protocol = `AdminApi` + `list_users`. The real client and a
  test fake (`FakeKeycloakWithUsers`) both fit.
- `NothingLandedError`: `load` for a run id with no raw pages fails loudly
  instead of "successfully loading nothing" and moving no watermark silently.
- `run_load`: windows per stream from raw (`read_window`), then transform,
  then `commit_load`. Times each step.
- `PipelineResult.metrics()`: the dict stored in `pipeline_runs`.
- `run_pipeline`: `try` around extract, user lookup and load; on
  `BaseException` (also catches `KeyboardInterrupt`) → `fail_run`, then
  `raise` so the caller (Airflow from M5) sees the failure and retries.
  `finish_run` only after success.

## CLI
- `python -m pipeline run [--start --end] [--run-id] [--backfill]`: the whole
  pipeline; prints the metrics JSON.
- `python -m pipeline load --run-id ID`: transform + load a run already in raw
  (idempotent: run it twice and the second prints `inserted 0, unchanged N`).

## Real runs (2026-12-21, project repo `bench/results/2026-12-21-m4-load-cli/`)
| Command | Result |
|---|---|
| `migrate` | applied `003_fact_and_runs.sql` |
| `run --run-id m4-check-1` (24 h lookback) | 1,888 extracted, 1,888 inserted |
| `load --run-id m4-check-1` again | 0 inserted, 1,888 unchanged |
| `load --run-id m2-check-1` (replay, older run) | 1,482 inserted (Dec 19 events not loaded yet) |
| `load --run-id m3-check-1` (replay) | 0 inserted, 984 unchanged |
| `run --run-id m4-check-2` | 0 events: the whole stack had been down during its interval |
| `run` 09:36–09:41 (`m4-check-3`) | 337 inserted |
| `run` 09:41–09:46 (`m4-check-4`) | 600 extracted: **263 inserted, 337 unchanged** (the overlap) |
| Totals | 3,970 rows = 3,970 distinct keys; default partition empty; watermarks 09:46 |

The `m4-check-4` line is the overlap doing its job in real data: its window
started 10 minutes before its interval, re-read all 337 events of the previous
run, and the upsert recognised every one of them.


## M5 additions (2026-12-23)
- **`runs.resume_run(conn, run_id)`.** `UPDATE pipeline_runs SET status =
  'running', finished_at = NULL, error = NULL WHERE run_id = %s`, raising
  `LookupError` if no row matched (`cur.rowcount != 1`).
  - It is used by the Airflow `load` task. When Airflow retries only `load`,
    the row goes from `failed` back to `running`, and `attempt` (which counts
    extractions) does not change.
  - *Why not reuse `start_run`?* It would add an attempt and also reset
    `backfill` to the caller's value.
- **`LoadResult.metrics(events_extracted, extract_seconds)`.** The dict for
  `pipeline_runs` is now built in one place. `PipelineResult.metrics()` (CLI
  and reconciliation) and `orchestration.load_step` (Airflow) both use it, so
  the CLI and Airflow can't drift apart in what they record.
- **`keycloak_client.client_from_settings(settings)`.** The CLI's private
  `_client` moved into the client module, so the DAGs use the same factory.
