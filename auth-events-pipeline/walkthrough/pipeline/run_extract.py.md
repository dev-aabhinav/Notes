# `pipeline/run_extract.py` and `pipeline/__main__.py`

## `run_extract.py`: one extract run
Ties the pieces together for both streams:

```mermaid
flowchart LR
    S[for stream in user, admin] --> W[get_watermark]
    W --> C[compute_window<br/>backfill: ignore watermark and lookback]
    C --> F[fetch_window]
    F --> L["land_pages<br/>(own transaction, committed)"]
    L --> R[StreamExtract: window, pages, events, seconds]
```

- **`StreamExtract`**: what the run did per stream: window, the watermark it
  saw, pages, unique events, seconds. Becomes run metrics in M4.
- **`run_extract(settings, conn, api, run_id, interval_start, interval_end,
  backfill=False)`**:
  - `backfill=True` passes `None` as watermark and no initial lookback, so a
    backfill reads exactly its interval (minus overlap).
  - Raw pages are committed **per stream** right after fetching: if the admin
    fetch fails, the user pages are already safely landed.
  - It **does not move the watermark**. That is the load's job (M4). Re-running
    an extract just re-reads the same window: safe by design.
  - `time.monotonic()` for durations: unaffected by wall-clock changes.

> **Correction (M4, 2026-12-21).** The "committed per stream" claim above was
> false until M4. psycopg connections were not in autocommit mode, so
> `get_watermark`'s SELECT silently opened a transaction and each
> `with conn.transaction():` became only a *savepoint* inside it. Nothing was
> committed until the connection closed; an admin-stream failure would have
> discarded the user pages too. Fixed by opening connections with
> `autocommit=True` (ADR 0023); regression test
> `test_raw_pages_of_a_finished_stream_survive_a_later_failure`. See
> `pipeline/db.py.md` (M4 section).

## `__main__.py`: the CLI
`python -m pipeline migrate` and `python -m pipeline extract [--start --end]
[--run-id] [--backfill]`.

- **`last_full_interval(now)`**: floors `now` to a quarter hour, returns the
  15 minutes before it. At 10:52 → `[10:30, 10:45)`; at exactly 10:45 →
  `[10:30, 10:45)`; at 00:03 → `[23:45, 00:00)` of the previous day (tested,
  `tests/unit/test_pipeline_cli.py`). This mimics what Airflow's schedule will
  hand each run.
- **`_utc(text)`**: parses ISO 8601 and **requires a time zone**
  (`2026-12-20T10:30:00Z`); converts to UTC.
- **`main`**: loads settings (fails fast on missing secrets), opens one
  connection (`with connect(...)` commits on success, rolls back and closes on
  error), builds the `KeycloakClient` from settings, generates a run id
  `manual__YYYYMMDDTHHMMSSZ` unless given, and prints one JSON line per stream.

## Real run (2026-12-20, saved in the project's `bench/results/2026-12-20-m2-extract-cli/`)
First run, no watermark → 24 h lookback window. User stream: 27 responses
(13 full pages, 13 tie requests, 1 short page) → 1,396 unique events; admin: 1
page, 86 events. The same run id again → identical counts, and the raw table
still holds one copy (27 + 1 rows). A functional check, not a benchmark.
