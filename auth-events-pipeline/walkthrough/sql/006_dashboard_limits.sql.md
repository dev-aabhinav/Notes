# `sql/006_dashboard_limits.sql`

## What this file is for
Two limits on the read-only role `dashboard_reader`, which Grafana uses:
- every query stops after **5 seconds**;
- the role can hold at most **10 connections**.

They matter once Grafana is public (the demo VM, ADR 0029).

**Plain English.** The notice board now stands outside the gate, where
anyone can read it. Visitors may also ask the board-keeper to look something
up in the register, but only in the pages the keeper is allowed to see
(migration 005), and now:
- each lookup gets 5 seconds;
- at most 10 visitors can be served at once.

Nobody can tie the keeper up all day.

## Block by block
```sql
ALTER ROLE dashboard_reader SET statement_timeout = '5s';
```
- **`statement_timeout`**: a PostgreSQL setting. Any single statement that
  runs longer is cancelled, with error `57014 canceling statement due to
  statement timeout`.
- **`ALTER ROLE ... SET`** stores the setting on the role, so it applies to
  every new connection that **logs in** as that role.
- Edge case: `SET ROLE dashboard_reader` inside an existing session does
  **not** apply it. That's why the test reads the catalog (`pg_roles`)
  instead of using `SET LOCAL ROLE` like the panel tests.

```sql
ALTER ROLE dashboard_reader CONNECTION LIMIT 10;
```
- **`CONNECTION LIMIT`**: the most sessions the role can hold at once. The
  11th login is refused.
- Grafana's data source opens at most 5 (`maxOpenConns: 5`), so the
  dashboard itself never hits the limit. It bounds anything else.

## Why these numbers
- The slowest dashboard query measured in M8 took 13.81 ms (p95). 5 s is
  more than 300× that, so a real panel never times out.
- 10 is twice what Grafana uses.

## Why it's needed: a viewer can run SQL
- Grafana's query endpoint (`/api/ds/query`) takes raw SQL from anyone
  allowed to view a dashboard that uses the data source, including an
  anonymous viewer.
- Tested on the local copy of the VM setup:
  - `SELECT pg_sleep(30)` sent anonymously was cancelled after **5.0 s**;
  - `SELECT * FROM raw_events` was refused (`permission denied`, from
    migration 005).

## Tests
`tests/integration/test_dashboard_queries.py::test_the_dashboard_role_has_a_query_timeout_and_connection_cap`
reads `rolconfig` and `rolconnlimit` from `pg_roles` and expects
`statement_timeout=5s` and 10.

## What breaks if you remove it
- One visitor could run a query for hours, or open hundreds of
  connections, and slow the warehouse that the pipeline also writes to.
  That is a denial of service from a read-only account.
- The data stays safe either way (SELECT only, no raw data); this file
  protects **availability**, not secrecy.
