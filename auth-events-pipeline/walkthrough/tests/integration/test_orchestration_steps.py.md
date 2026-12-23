# `tests/integration/test_orchestration_steps.py`

## What this file is for
It calls the Airflow task bodies (`extract_step`, `load_step`) and the
maintenance functions against the real warehouse test database, in the
sequences Airflow produces: a retry of one task, a load that fails, a
cleared run, a backfill ahead of the watermark. `FakeKeycloakWithUsers` (now
shared in `tests/unit/fakes.py`) serves known events, so every count is
exact.

**Analogy.** A fire drill: rather than wait for a real Keycloak outage, we
pull the alarm on purpose, in every way that matters, and check the shift
log says what happened.

## Block by block
- **Fixtures.** The module-scoped `conn` migrates the `warehouse_test`
  database. The autouse `empty_tables` truncates the five tables before and
  after each test, so tests never see each other's rows.
- **`api()`.** 4 user events + 1 admin event, 5–6 minutes into the interval.
- **`UsersDown`.** Its `list_users` raises `ConnectionError`. This simulates
  Keycloak going away between the extract and load tasks.
- **`run_row` / `facts`.** These read back `pipeline_runs` and the
  fact-table count.
- **`test_extract_then_load_like_airflow`.** After extract the run is
  `running`; after load it is `success, attempt 1, 5 extracted, 5 inserted`.
  The four step timings are present, and the watermark = interval end.
- **`test_load_failure_marks_run_failed_and_its_retry_succeeds`.** The load
  fails, giving `failed` with `ConnectionError: keycloak restarting`. No fact
  rows, no watermark: the transaction rolled back. Retrying load ends in
  `success` with attempt still 1 (`resume_run`).
- **`test_rerunning_a_finished_run_changes_nothing`.** Both tasks run twice
  (like *Clear* in the UI). The result is attempt 2, 0 inserted, 5 unchanged,
  still 5 rows.
- **`test_extract_failure_is_recorded`.** `get_admin` raises `TimeoutError`,
  so the run is `failed` with that message. `[0::5]` picks status and error
  from the 6-tuple.
- **`test_load_without_extract_is_refused`.** `resume_run` on an unknown run
  raises `LookupError`.
- **`test_backfill_step_does_not_jump_the_watermark_over_a_gap`.** The bug
  from ADR 0025, end to end through the task bodies. The watermark is 10:45; a
  backfill of the next day loads; the watermark is still 10:45.
- **Health tests.**
  - No watermarks gives two problems.
  - One stale stream (2 h) gives exactly one problem with the minutes.
  - A hand-inserted row in the default partition gives `HealthCheckError`.
    The first version used category `login_success`, which the table's CHECK
    constraint rejects; the real category is `success`.
  - All fresh gives no exception.
- **Retention test.** Rows 31 and 29 days old in both tables: only the
  31-day ones go. A second run deletes 0, so it is idempotent.

## What would break if removed
The Airflow-specific failure paths (retrying just one task, clearing a run,
backfilling ahead of the watermark) would be tested only by hand in the live
stack.
