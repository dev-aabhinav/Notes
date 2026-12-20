# `pipeline/raw_landing.py`

## What this file is for
Stores every API response unchanged in `raw_events`, and reads them back for
replay (ADR 0019).

**Analogy.** Photocopy every page the guard hands over, label it with the
shift and page number, and file it before rewriting anything. If tomorrow you
discover a rule for rewriting was wrong, redo it from the photocopies; the guard
throws his own pages away after 7 days.

## Concepts
- **`Jsonb(...)`**: psycopg wrapper telling it to send a Python object as
  PostgreSQL `jsonb`.
- **`executemany`**: run one statement with many parameter tuples.
- **`= ANY(%s)`**: compare with any element of an array parameter (psycopg
  turns a Python list into a PostgreSQL array).
- **Idempotent write**: doing it twice leaves the same state as once.

## Block by block
- **`land_pages(conn, run_id, window, pages)`**:
  1. `DELETE FROM raw_events WHERE run_id = %s AND stream = ANY(%s)`: if this
     run id already landed pages for these streams (an Airflow **retry** of the
     same task), remove them first. Delete + insert in one transaction = the
     run's raw data is *replaced*, never doubled.
  2. `executemany` INSERT, one row per page: run, stream, window, kind, number,
     params, count, payload, fetched_at.
  3. Doesn't commit; `run_extract` wraps it in `with conn.transaction():`.
- **`read_pages(conn, run_id, stream)`**: rows ordered by `page_number`, rebuilt
  into `Page` objects. Feed them to `events_from_pages` and you get exactly the
  events the live run had.

## Tests (integration)
| Case | Test |
|---|---|
| Replay gives the same number of unique events as the live run; rows = pages | `test_run_extract_lands_raw_pages_and_replay_gives_the_same_events` |
| Same run id twice → pages replaced, same counts | `test_rerunning_the_same_run_id_replaces_its_raw_pages` |
| Real CLI: same run id twice → 27 + 1 pages stored, not 56 | `bench/results/2026-12-20-m2-extract-cli/` |

## What would break if we removed...
- **The DELETE**: the `UNIQUE (run_id, stream, page_number)` constraint would
  reject the retry's inserts, so the retry fails instead of succeeding.
- **Storing `request_params`**: you couldn't tell later which requests produced
  which rows, so a paging bug would be hard to prove.
