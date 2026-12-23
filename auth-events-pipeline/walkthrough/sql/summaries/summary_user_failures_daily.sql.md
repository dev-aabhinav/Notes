# `sql/summaries/summary_user_failures_daily.sql`

## What this file is for
It fills `summary_user_failures_daily`: per user and day, logins, failures, failure rate, failures by Keycloak error, distinct IPs. It is one `INSERT ... SELECT` over `fact_auth_events` for the days
`%(first_day)s..%(last_day)s`. `pipeline/summaries.py` runs it right after
deleting those days, inside the rebuild transaction (ADR 0027).

**Plain English.** The page listing everyone who got their password wrong today, how often, and why (wrong password, disabled account, no such name).

Concepts used here (`INSERT ... SELECT`, `count(*) FILTER`, `count(DISTINCT)`, `coalesce`, partition pruning) are explained in [summary_logins_hourly.sql.md](summary_logins_hourly.sql.md).

## Block by block
- **`user_key = coalesce(user_id, 'unknown:' || username_attempt_hash,
  'unknown')`.**
  - The third fallback `'unknown'` covers a failure with neither a user ID
    nor a hash. Validation normally prevents that, but the key column is
    NOT NULL, so the SQL must never produce NULL.
  - Note: `'unknown:' || NULL` is NULL in SQL, which is why the plain
    `'unknown'` is needed as a separate fallback.
- **`max(username)`.** `username` is the same for every row of a user, but
  SQL needs an aggregate for a non-grouped column; `max` picks it.
- **`failure_rate = round(failures::numeric / count(*), 4)`.**
  - `::numeric` before dividing: integer / integer in SQL truncates
    (3 / 4 = 0).
  - `count(*)` is never 0 in a group, so there is no division by zero (the
    comment says so).
- **`AND event_type IN ('LOGIN', 'LOGIN_ERROR')`.** The rate is failures out
  of login attempts. Token refreshes and logouts would dilute it.

## Edge cases and the tests that cover them
| Case | Test (`tests/integration/test_summaries.py`) |
|---|---|
| Failure rate 0.75 for 1 login + 3 failures; unknown names grouped by hash | `test_user_failure_rate_and_error_breakdown` |
| Each file filters on the rebuilt days | `tests/unit/test_summaries.py::test_every_summary_table_has_its_sql_and_filters_on_the_days` |

## What would break if removed
- **`::numeric`.** Integer division: every failure rate below 1 becomes 0.
- **The final `'unknown'` fallback.** One malformed row would fail the
  whole rebuild with a NOT NULL violation.
- **`event_type IN ('LOGIN','LOGIN_ERROR')`.** Token refreshes and logouts
  would dilute the rate. A user with 3 failures and 50 refreshes would look
  healthy.
