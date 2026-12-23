# `tests/integration/test_summaries.py`

## What this file is for
It holds 15 integration tests for M7, run against a real PostgreSQL (the
test database of the Compose stack): `pytest -m integration`. They cover:
- the summary SQL;
- the two suspicious-activity rules;
- the rebuild's guarantees (idempotent, lookback only, atomic, lock
  released);
- the dashboard role's privileges;
- password setting.

**Plain English.** For each test, the examiner writes a few register entries
by hand, at exact times, asks the warden to write the report, and checks
every number against the answer worked out on paper.

## Concepts (first time they appear)
- **Hand-computable fixtures.** Rows are inserted directly into
  `fact_auth_events`, with no Keycloak and no simulator, at times relative
  to `T0 = 2026-12-22 10:00 UTC`. Every expected value can be checked by
  hand, and nothing depends on the clock or on randomness.
- **`autouse` fixture.** A pytest fixture that runs for every test without
  being requested. `empty_tables` truncates the fact and summary tables
  before and after each test, and resets the session time zone.
- **`SET LOCAL ROLE`.** Switches the current role until the end of the
  transaction. The pipeline user is a superuser, so the test can *become*
  `dashboard_reader` without its password.
- **`conn.transaction(force_rollback=True)`.** A psycopg block that always
  rolls back, so the test leaves nothing behind, even on success.
- **`pg_authid` vs `pg_roles`.** Both are catalogs of roles. `pg_authid`
  includes the stored password hash, and only superusers can read it.

## Helpers
- `add(conn, when, event_type="LOGIN", user="u1", ip="ip-a", error=None,
  attempt_hash=None, details="{}")` inserts one fact row:
  - it creates the day's partition first (`ensure_partitions`);
  - it takes `category` from the real transform function, so the tests
    can't drift from the pipeline's tagging;
  - `event_key` comes from a counter, so it is unique.
- `fail(...)` is a `LOGIN_ERROR` with `invalid_user_credentials`.
- `rebuild(conn, first=DAY, last=DAY)` returns the row counts.
- `suspicious(conn)` returns `(rule, subject, failures, peak, distinct
  users, succeeded_after)` per finding.
- `snapshot(conn)` returns every summary row without `computed_at`, which
  changes on each rebuild by design.

## The tests
| Test | What it proves |
|---|---|
| `test_logins_per_hour_count_each_kind_in_utc_hours` | Each column of the hourly table, two users / three logins, and **UTC hours while the session is in Asia/Kolkata** (+05:30, so a wrong truncation shows as :30) |
| `test_hourly_totals_add_up_to_the_fact_table` | Nothing is lost or double-counted |
| `test_user_failure_rate_and_error_breakdown` | 1 login + 3 failures → rate 0.75; unknown names grouped as `unknown:<hash>` |
| `test_admin_actions_per_actor_and_action` | Counts per staff member and action; distinct target users |
| `test_brute_force_needs_ten_failures_within_ten_minutes` | 10 in 9 minutes → flagged; 9 → not; 12 spaced 4 minutes apart → not |
| `test_brute_force_window_slides_across_clock_boundaries` | 5 failures at 10:06–10:09 and 5 at 10:10–10:13 → flagged. No fixed bucket holds 10 |
| `test_brute_force_followed_by_a_successful_login_is_marked` | `succeeded_after` is true |
| `test_password_spray_needs_five_accounts_from_one_ip_within_an_hour` | 5 accounts in 50 minutes → flagged; 4 → not; 6 over 2.5 hours → not |
| `test_a_disabled_account_still_being_used_is_not_brute_force` | 15 `user_disabled` failures in 7 minutes, plus 6 disabled accounts from one IP → no finding, still counted per user. Written after the live false positive |
| `test_normal_failures_flag_nothing` | 20 people × 3 wrong passwords (the simulator's worst normal case) → nothing |
| `test_rebuilding_twice_gives_the_same_rows` | Idempotence: same counts, same rows |
| `test_only_the_lookback_days_are_rebuilt_and_late_events_are_picked_up` | A day outside the lookback keeps its old summary; a late event inside it is counted |
| `test_a_rebuild_that_fails_keeps_the_previous_summaries` | `summary_sql` is monkeypatched to return `SELECT 1/0` for the last table → DivisionByZero; the first tables' DELETE + INSERT rolled back with it, and `pg_locks` shows the lock free |
| `test_dashboard_reader_can_read_summaries_but_not_raw_data_or_write` | Can read: fact, summaries, allowed quarantine columns. Refused: `raw_events`, `quarantine_events.event`, INSERT, DELETE, CREATE |
| `test_set_dashboard_password_quotes_safely` | Password `it's'; DROP ROLE pipeline; --` set on a throwaway role → stored as SCRAM hash; role `pipeline` still exists; empty password refused |

### Why the boundary cases matter
Each rule test has a case just under the threshold:
- 9 failures;
- 4 accounts;
- the same 12 failures but spread out;
- 6 accounts but over 2.5 hours.

A rule that flagged everything would pass a test with only the positive
case. These negative cases are what make the threshold *tested*.

### Why a throwaway role for the password test
`dashboard_reader` is cluster-wide and shared with the running stack.
Changing its password in a test would break the live Grafana until the next
`migrate`.

## Mutation results (`bench/results/2026-12-23-m7-summaries/mutations.txt`)
Each deliberate bug makes at least one of these tests fail:
1. 2-argument `date_trunc`;
2. a whole-day window;
3. no spray window;
4. the lock never released;
5. no DELETE;
6. `user_disabled` counted again.

## What would break if removed
- **The `empty_tables` fixture.** Rows from one test would leak into the
  next, and expected numbers would depend on test order.
- **`RESET TIME ZONE`.** The Kolkata zone would leak into later tests on
  the same connection.
- **The negative cases.** The thresholds would be untested.
