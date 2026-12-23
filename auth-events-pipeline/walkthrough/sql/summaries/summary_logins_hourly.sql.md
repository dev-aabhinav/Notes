# `sql/summaries/summary_logins_hourly.sql`

## What this file is for
It fills `summary_logins_hourly`: logins, failures, machine logins, token events, logouts, admin actions and distinct users per UTC hour and realm. It is one `INSERT ... SELECT` over `fact_auth_events` for the days
`%(first_day)s..%(last_day)s`. `pipeline/summaries.py` runs it right after
deleting those days, inside the rebuild transaction (ADR 0027).

**Plain English.** The page of the warden's report that says how many came and went each hour, always on the UTC clock, never on the clock of whoever is reading.

## Concepts (first time they appear)
- **`INSERT ... SELECT`.** Inserts the result of a query. It stays inside the
  database: no rows travel to Python and back.
- **`count(*) FILTER (WHERE ...)`.** Counts only the rows matching the
  condition, inside a normal `GROUP BY`. One scan computes many counts.
  Without it you would write `sum(CASE WHEN ... THEN 1 ELSE 0 END)`.
- **`count(DISTINCT x)`.** The number of different non-NULL values of x.
- **`date_trunc('hour', t, 'UTC')`.** Rounds a timestamp down to the hour.
  - The 3-argument form (PostgreSQL 12+) does it in the named time zone.
  - The 2-argument form uses the session's `TimeZone` setting. That differs
    between a laptop in India (+05:30) and a server in UTC.
- **`coalesce(a, b, c)`.** The first non-NULL argument.
- **`->>`.** Reads a JSON field as text: `details ->> 'action'`.
- **Partition pruning.** `WHERE event_date BETWEEN ...` on the partition key
  lets PostgreSQL skip every daily partition outside the range. A 3-day
  rebuild reads 3 partitions, however many years are stored.

## Block by block
- **`date_trunc('hour', event_time, 'UTC') AS hour_start`** appears in both
  the SELECT and the GROUP BY. In India, the 2-argument form would group
  10:00–10:59 *India* time, which is 04:30–05:29 UTC. The hours would be
  shifted by 30 minutes.
- **Seven `count(*) FILTER` columns** split the hour's events by type or
  category, all in one pass.
- **`count(DISTINCT user_id) FILTER (WHERE event_type = 'LOGIN')`** gives the
  people who logged in that hour.
- **`users_failed`** counts `coalesce(user_id, 'unknown:' || hash)`, so that
  unknown names also count as distinct "people". Without the coalesce, all
  unknown attempts would be NULL and not counted at all.
- **`WHERE event_date BETWEEN`** limits the read to the rebuilt days
  (pruning), and only those days are written.

## Edge cases and the tests that cover them
| Case | Test (`tests/integration/test_summaries.py`) |
|---|---|
| Hours cut in UTC even when the session is in Asia/Kolkata | `test_logins_per_hour_count_each_kind_in_utc_hours` (it runs `SET TIME ZONE 'Asia/Kolkata'` first) |
| Hourly totals add up to the fact table | `test_hourly_totals_add_up_to_the_fact_table` (live: 4,777 = 4,777) |
| Each file filters on the rebuilt days | `tests/unit/test_summaries.py::test_every_summary_table_has_its_sql_and_filters_on_the_days` |

## What would break if removed
- **`'UTC'` in date_trunc.** For anyone whose session isn't in UTC, hours
  shift. Mutation 1 in `bench/results/2026-12-23-m7-summaries/` fails the
  hourly test: `hour_start` was 09:30 UTC instead of 10:00.
- **The `WHERE event_date BETWEEN`.** Every rebuild would re-insert *all*
  history, colliding with the rows the DELETE didn't remove (primary key
  violation). It would also scan every partition.
- **The coalesce in `users_failed`.** Attempts at unknown names (NULL
  `user_id`) would not be counted as anyone.
