# `tests/integration/test_dashboard_queries.py`

## What this file is for
It runs **every SQL query of the Grafana dashboard** against a migrated test
database, **as the `dashboard_reader` role**. A typo, a renamed column or a
missing GRANT fails a test here, instead of appearing as a red panel after
deploy.

**Plain English.** Before the notice board goes up, someone stands in the
reader's shoes, without a pen and without the key to the raw-scribbles drawer,
and checks that every notice can actually be read.

## Concepts (first time they appear)
- **Parametrised test.** `@pytest.mark.parametrize` runs one test function
  once per input. There are 12 test cases here, one per panel query, each
  named after the panel's title (`ids=`). A failure says which panel.
- **Macro expansion in the test.** Grafana replaces `$__timeFilter(col)`,
  `$__timeFrom()` and `$__timeTo()` before running a query. PostgreSQL
  doesn't know them, so `expand_macros` does the same substitution with a
  fixed 3-day range. It also **asserts that no `$__` is left**, so a new
  macro in the dashboard fails loudly instead of being sent to PostgreSQL.

## Block by block
- `panel_queries()` reads the dashboard JSON and returns
  `(title, rawSql)` for every target of every panel.
- **Module fixture `conn`:**
  1. Migrate.
  2. Create today's partition.
  3. Insert one `LOGIN` a minute ago.
  4. Rebuild the summaries for the last 3 days, so the summary panels have
     something to read.
  5. Truncate afterwards.
- **`test_panel_query_runs_as_the_dashboard_role`:** inside
  `transaction(force_rollback=True)`, `SET LOCAL ROLE dashboard_reader`,
  then the query, then `fetchall()`.
- **`test_the_logins_panel_sees_the_row`:** the "Logins (24 h)" tile must
  return exactly `(1,)`. This checks the result, not just that the query
  runs.

## What would break if removed
A dashboard change that needs a new table (or a column the role can't read)
would pass CI and fail only in the browser. The unit tests can't catch it,
because grants live in the database.
