# M2 summary: incremental extract, watermark, raw landing

Date: 2026-12-20. All data is synthetic (simulator output).

## What was built and why
- **Warehouse database**: a second PostgreSQL 18 container (`warehouse-db`,
  host port 5433), separate from Keycloak's own database, so the pipeline
  never touches the source's storage.
- **Migrations** (`sql/001_...sql`, `pipeline/db.py`): numbered SQL files, each
  applied once, under an advisory lock. Migration 001 creates
  `pipeline_state` (the watermark per stream) and `raw_events` (raw landing).
- **Admin API client** (`pipeline/keycloak_client.py`): client-credentials
  token cached until 30 s before expiry, timeouts on every request,
  exponential backoff with jitter for transient errors, `Retry-After` obeyed,
  one token renewal on 401, immediate failure on 4xx.
- **Extract window** (`pipeline/window.py`): `[min(watermark, interval_start) −
  overlap, interval_end)`. It self-heals after failed runs, a backfill reads
  only its own period, and the first run looks back 24 h.
- **Time-based paging with tie requests** (`pipeline/extract.py`): never offset
  paging for events; a full page triggers a "whole last millisecond" request,
  and the cursor then moves past it. Responses are checked against the API
  contract. Events are deduplicated by **event key** (`keys.py`).
- **Raw landing** (`pipeline/raw_landing.py`): one row per API response, stored
  unchanged; a retried run replaces its pages; replay from raw gives the same
  events as the live run.
- **Forward-only watermark** (`pipeline/state.py`): `GREATEST` upsert that
  never commits on its own, ready for M4 to move it in the load's transaction.
- **Run + CLI** (`run_extract.py`, `python -m pipeline migrate|extract`).
- **Recorded fixtures + `FakeKeycloak`** with tie shuffling for deterministic
  unit tests; 8 integration tests on the real stack.
- **ADRs 0017** (event key), **0018** (watermark and window), **0019** (raw
  landing); new `docs/DATA_MODEL.md`; ARCHITECTURE and README updated.

```mermaid
flowchart LR
    CLI["python -m pipeline extract"] --> RE[run_extract]
    RE -->|read| PS[(pipeline_state<br/>watermark)]
    RE --> CW[compute_window]
    CW --> FW[fetch_window<br/>time paging + tie requests]
    FW -->|KeycloakClient<br/>token, retries, timeouts| KC[Keycloak Admin API]
    FW --> LP[land_pages]
    LP --> RAW[(raw_events<br/>one row per response)]
    RAW -.replay.-> EV[events_from_pages<br/>dedupe by event key]
```

## Problems hit and how they were solved
1. **Placeholder keys for events without an id would double count.** My first
   version gave id-less events a key based on their position in the page, so
   the same event seen on a full page and again in a tie page got two keys. I
   replaced that with a SHA-256 of canonical JSON of identifying fields
   (ADR 0017), and added a test that feeds the same id-less event twice.
2. **mypy strict** flagged `2 ** (attempt - 1)` as `Any`-typed when mixed with
   floats; `2.0 **` fixed it.

## Risks designed around (not incidents, choices made up front)
- **Flaky completeness test.** Comparing a paged read with an unpaged read of a
  window that includes "now" can differ when events arrive between the reads,
  so the integration test uses a closed window that ended in the past.
- **Floating-point milliseconds.** `datetime.timestamp() * 1000` can be off by
  one ms, which matters with inclusive bounds; `window.py` uses exact
  `timedelta` integer division, with a round-trip test.
- **Time zone of returned timestamps.** PostgreSQL returns `timestamptz` in the
  session's time zone and `compute_window` requires UTC, so `state.py`
  normalises with `.astimezone(UTC)`.

## Verified results (run on 2026-12-20, 4 vCPU / 15 GiB, Docker 29.9.3)
| Check | Result |
|---|---|
| `ruff check`, `ruff format --check` | pass |
| `mypy` (strict) | no issues in 18 source files |
| `pytest` (unit) | 92 passed |
| `pytest -m integration` | 19 passed |
| GitHub Actions CI on `ca25aa7` | success (run 50661443343) |
| Mermaid diagrams in project docs | 12 of 12 render |
| CLI: `migrate` twice | applied `001` then nothing |
| CLI: first `extract` (24 h lookback) | user: 27 responses, 1,396 events; admin: 1 page, 86 events |
| CLI: same run id again | same counts; raw pages replaced, not doubled |

Saved in the project repo under `bench/results/2026-12-20-m2-extract-cli/`.
These are functional checks, not performance numbers: no latency or
throughput is claimed yet.

## Key decisions and trade-offs
| Decision | Why | Cost |
|---|---|---|
| Page by time + tie request (not offset) | Offset paging loses/duplicates tied events; a test proves it | One extra request per full page |
| Watermark = end of last loaded window, forward-only | Self-healing after outages; backfills can't rewind it | Backfills don't record progress in it |
| Watermark moved by the load (M4), not the extract | Rows and bookmark committed together, no gap on a crash | Extract re-reads until the load succeeds (cheap) |
| Overlap 10 min, dedupe by event key | Catches late commits; duplicates are harmless | Re-reads ~10 min of events every run |
| Raw landing, one row per response | Replay, audit, debugging paging | Storage (retention planned) |
| Hand-written migrations, no Alembic | ~20 lines, fully explainable | No down-migrations or autogenerate |
| Retries in the client and (M5) in Airflow | Short blips handled cheaply; long outages by the scheduler | Must keep both bounded |

## How to run it
```bash
cp .env.example .env    # fill the CHANGE_ME values
docker compose up -d
python -m pipeline migrate
python -m pipeline extract                      # last full 15-min interval
python -m pipeline extract --start 2026-12-20T09:00:00Z --end 2026-12-20T10:00:00Z --backfill
pytest                                          # unit tests
pytest -m integration                           # needs the stack running
```

## 10 interview questions with model answers
1. **How does your incremental extract work?** Each run gets a 15-minute
   interval. It reads from `min(watermark, interval_start) − 10 min` to the
   interval end, pages through Keycloak by time, lands every response raw,
   and the load (M4) moves the watermark forward in the same transaction as
   the rows.
2. **Why the overlap, and doesn't it create duplicates?** Keycloak stamps an
   event's time before its transaction commits, so an event can become visible
   after a run already read past its timestamp. Re-reading 10 minutes catches
   it. Duplicates are removed by the event key, and the load is idempotent.
3. **What happens if runs fail for two hours?** The watermark stays put. The
   next successful run's window starts at the old watermark, so it reads the
   whole gap. No manual step, as long as the gap is shorter than Keycloak's
   7-day event expiry.
4. **How do backfills interact with the watermark?** A backfill ignores the
   watermark when choosing its window and, because the update uses
   `GREATEST`, can't move it backwards.
5. **Why not offset pagination?** Keycloak orders only by time; events in the
   same millisecond come back in an undefined order. With offsets, a tie split
   across a page boundary can be skipped or repeated. I have a test that shows
   the naive approach losing events on real recorded data.
6. **What if more than 100 events share one millisecond?** The tie request uses
   `max=-1` (no limit) for that single millisecond, so any size works; the
   cursor then moves to the next millisecond, so the loop always terminates.
7. **How do you handle Keycloak being down or slow?** Every request has a
   timeout. Connection errors, timeouts, 429 and 5xx are retried with
   exponential backoff and jitter (or `Retry-After`). After the last attempt
   the task fails, and Airflow retries it later. 4xx errors fail immediately.
8. **Why land raw data at all?** Keycloak deletes events after 7 days. With raw
   responses kept, I can re-run a fixed transform on old data, audit exactly
   what the API returned, and debug paging from the stored request parameters.
9. **How do you test against an external API deterministically?** Recorded real
   responses served by a fake that implements the API's documented rules and
   shuffles tie order with a seed; the HTTP client is tested with a scripted
   session and an injected clock/sleep. Integration tests then confirm on the
   real server.
10. **What makes the migration safe to run from several workers?** A
    transaction-scoped advisory lock serialises migrators, and a
    `schema_migrations` table records what's applied, so the second worker
    finds nothing to do.

## 5 teach-back questions for you (answer in chat)
1. The watermark is at 10:30, the interval is `[10:45, 11:00)`, overlap is 10
   minutes. What window is read, and why does it start there?
2. Why does `advance_watermark` not call `commit()`? Describe the crash that
   would lose data if it did.
3. Walk through what `fetch_window` sends when page size is 100 and 130 events
   share the millisecond at the end of the first page.
4. An Airflow task fails after landing the user pages, and is retried with the
   same run id. What ends up in `raw_events`, and which line makes that true?
5. Which HTTP errors does the client retry and which does it not? Give one
   reason for each side.
