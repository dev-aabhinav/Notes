# `tests/integration/test_load.py`, `crash_child.py`, and `tests/unit/test_load_helpers.py`

## Setup
- `empty_tables` (autouse fixture): `TRUNCATE` all pipeline tables before and
  after each test, so every count is exact and tests can't affect each other.
- `land(...)`: puts one hand-made page per stream straight into `raw_events`,
  exactly as the extract would. Small synthetic events from
  `tests/unit/events.py`, so every expected number is known.
- `FakeKeycloakWithUsers`: the M2 `FakeKeycloak` plus `list_users`, so a full
  `run_pipeline` runs offline but against real PostgreSQL.
- `tests/integration/__init__.py` was added so `tests.integration` is a
  package (needed for `python -m tests.integration.crash_child` and for
  importing `tests.unit.events`).

## The tests
| Test | Proves |
|---|---|
| `test_rows_go_to_their_day_partition_and_watermarks_move` | A window spanning midnight creates two partitions; each row is in its UTC day (checked with `tableoid::regclass`, the physical table a row lives in); default partition empty; both watermarks = window end |
| `test_loading_the_same_run_twice_changes_nothing` | 0/0/5, and the rows are byte-for-byte the same (not even `updated_at` moved) |
| `test_overlapping_runs_never_duplicate_an_event` | Re-read event counted as unchanged; 3 rows, not 4 |
| `test_a_late_event_found_in_the_overlap_is_loaded_into_its_own_day` | An event not visible to run 1 is found by run 2's overlap and lands in the previous day's partition |
| `test_changed_content_is_updated_and_counted` | Renamed user → 1 updated; `run_id` moves to r2, `loaded_at` kept, `updated_at` later |
| `test_a_username_is_not_erased_when_the_user_disappears` | COALESCE keeps the name; counted unchanged |
| `test_a_backfill_never_moves_the_watermark_back` | Old rows inserted, watermark stays at the newer value |
| `test_loading_a_run_that_landed_nothing_is_an_error` | `NothingLandedError` |
| `test_quarantined_events_are_not_loaded_but_the_watermark_still_moves` | Bad events don't block progress |
| `test_event_date_must_match_event_time` | The CHECK rejects a mismatched date |
| `test_a_crash_at_any_step_keeps_nothing_and_a_rerun_completes` (×4 checkpoints) | No rows, watermark unchanged, no staging table; rerun inserts all 4 |
| `test_a_killed_process_mid_load_keeps_nothing` (×2) | A child process dies with `os._exit(9)` mid-transaction; nothing kept; rerun works |
| `test_raw_pages_of_a_finished_stream_survive_a_later_failure` | The autocommit regression test, checked from a **second session** (only committed data is visible there) |
| `test_run_pipeline_records_failures_retries_and_success` | Failed attempt 1 recorded with its error; attempt 2 succeeds with exact counts; the next interval re-reads its overlap as unchanged |
| `test_real_keycloak_end_to_end` | Real Keycloak, last 30 minutes: inserted + quarantined = extracted; the same closed window again inserts 0 |

## Why a separate process for the "kill" test
An exception lets Python run `finally` blocks and context managers, and
psycopg may send a ROLLBACK. That's a polite failure. `os._exit(9)` ends the
process immediately: no cleanup at all, like `kill -9`, an OOM kill, or a
container being stopped. Then the only thing that can undo the half-done
transaction is PostgreSQL itself noticing the dropped connection. The test
proves it does, and that is the property production relies on.

## Testing the tests (mutation check)
To be sure the crash tests can actually catch the bug they're for, I briefly
changed `commit_load` to commit rows and watermark in two transactions. The
`watermark_moved` cases (in-process and killed-process) failed; with the
original code back, all pass. A test that can't fail proves nothing.

## `tests/unit/test_load_helpers.py`
No database: NA → None and dict → Jsonb in `rows_for_copy`; content columns
exclude the key and `run_id`; the generated statement has `ON CONFLICT …`,
`IS DISTINCT FROM`, the username COALESCE, and compares every content column;
partition names sort by date.

## Counts
Unit 184 (4 new), integration 43 (19 new). All passed on 2026-12-21; CI green
on `e78cafe`.
