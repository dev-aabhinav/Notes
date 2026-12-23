# `sql/summaries/summary_admin_actions_daily.sql`

## What this file is for
It fills `summary_admin_actions_daily`: per day, staff member and action, how many changes and how many distinct accounts changed. It is one `INSERT ... SELECT` over `fact_auth_events` for the days
`%(first_day)s..%(last_day)s`. `pipeline/summaries.py` runs it right after
deleting those days, inside the rebuild transaction (ADR 0027).

**Plain English.** The page listing which staff member changed which accounts today: "one admin disabled 40 accounts" stands out here.

Concepts used here (`INSERT ... SELECT`, `count(*) FILTER`, `count(DISTINCT)`, `coalesce`, partition pruning) are explained in [summary_logins_hourly.sql.md](summary_logins_hourly.sql.md).

## Block by block
- **`category = 'admin_action'`** selects admin events. The transform tags
  them, so this file doesn't need its own list of event types.
- **`coalesce(details ->> 'action', lower(event_type))`.** The transform
  writes a readable action (`disable_user`). If an admin event ever lacks
  it, the event type is used instead of a NULL in a key column.
- **`count(DISTINCT details ->> 'target_user_id')`** gives the distinct
  accounts changed.

## Edge cases and the tests that cover them
| Case | Test (`tests/integration/test_summaries.py`) |
|---|---|
| Admin actions per actor and action, distinct targets | `test_admin_actions_per_actor_and_action` |
| Each file filters on the rebuilt days | `tests/unit/test_summaries.py::test_every_summary_table_has_its_sql_and_filters_on_the_days` |

## What would break if removed
- **`category = 'admin_action'`.** Every event would be counted as an
  admin action.
- **The coalesce on `action`.** An admin event without a readable action
  would put NULL into a primary-key column and fail the rebuild.
