# `tests/integration/test_extract_pipeline.py` (and the M2 additions to `conftest.py`)

## What this file is for
Proves the extract path end to end on the real stack: real Keycloak, real
PostgreSQL, real transactions.

## `conftest.py` additions
- **`settings` fixture**: pipeline settings pointed at the host-mapped ports
  (Keycloak `localhost:8080`, warehouse `localhost:5433`) and the database
  `warehouse_test`.
- **`test_database` fixture**: connects to the real warehouse database only to
  run `DROP DATABASE IF EXISTS warehouse_test WITH (FORCE)` and `CREATE
  DATABASE warehouse_test` (with **autocommit**, because PostgreSQL refuses
  `CREATE DATABASE` inside a transaction), yields, then drops it. Tests start from
  an empty database every session and never touch the real watermark or raw
  data. `WITH (FORCE)` disconnects leftover sessions from a crashed earlier run.

## The tests
| Test | Proves |
|---|---|
| `test_migrations_apply_once_and_are_idempotent` | Second `migrate` applies nothing; the three tables exist |
| `test_extract_matches_a_single_unpaged_read_of_the_same_window` (page sizes 7, 100) | **Completeness on real data**: time-based paging returns exactly the ids of one `max=-1` read of a closed 6-hour window, with no duplicates; page size 7 really produced > 10 responses |
| `test_run_extract_lands_raw_pages_and_replay_gives_the_same_events` | Raw rows = responses; replay from raw gives the same unique-event counts as the live run |
| `test_rerunning_the_same_run_id_replaces_its_raw_pages` | An Airflow-style retry replaces, not doubles |
| `test_watermark_only_moves_forward` | Insert, refuse to go back, go forward |
| `test_watermark_update_rolls_back_with_its_transaction` | Exception before commit → watermark unchanged (the crash case, in miniature) |
| `test_scheduled_run_reads_from_watermark_minus_overlap` | With a watermark 30 min old, a run reads from watermark − 10 min: self-healing gap fill |

## Why a "closed" window
The completeness test compares two reads of the same window. If the window
included "now", new events could arrive between the two reads and the test
would flake. A window that ended a minute ago can't change (except for events
committed more than a minute late, which ADR 0015 shows is not a realistic
delay), so the comparison is deterministic.
