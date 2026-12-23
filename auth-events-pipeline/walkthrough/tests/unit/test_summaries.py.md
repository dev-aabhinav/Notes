# `tests/unit/test_summaries.py`

## What this file is for
These are the fast tests (no database) of `pipeline/summaries.py`. The SQL
itself is tested in `tests/integration/test_summaries.py`.

| Test | What it proves |
|---|---|
| `test_lookback_is_three_days_ending_with_the_day` | Dec 23 → Dec 21..23; across a month end (Mar 1 → Feb 27); 1 day; 0 days → `ValueError` |
| `test_every_summary_table_has_its_sql_and_filters_on_the_days` | Each table in `TABLES` has a file that inserts into that table **and** contains `event_date BETWEEN %(first_day)s AND %(last_day)s`. The DELETE removes exactly those days, so an INSERT writing other days would pile up rows |
| `test_unknown_table_is_refused` | `summary_sql("fact_auth_events")` → `ValueError` (the allow-list) |
| `test_rebuild_refuses_a_reversed_range` | Fails before touching the connection (`None` is passed as the connection to prove it) |
| `test_thresholds_sit_above_normal_behaviour` | Brute-force threshold > 3 (normal people give up after 3) and spray > 1 |

**Plain English.** These check the report writer's instructions on paper,
without opening a register.

## What would break if removed
A new summary table whose SQL forgot the day filter would be caught only by
the slower integration tests, or not at all, if no test inserted rows on
other days.
