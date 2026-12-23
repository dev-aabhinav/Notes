# `sql/005_summaries.sql`

## What this file is for
Migration 005 creates the four summary tables, and the read-only database
role `dashboard_reader` that Grafana uses. `python -m pipeline migrate` runs
it once, inside a transaction, and records it in `schema_migrations` (applied
on the live stack at 2026-12-23 09:56:31 UTC).

**Plain English.** Two things happen here:
- The warden gets four new **report sheets**.
- The building gets a **notice board** (Grafana). The person who pins things
  on it may *read* the register but has no pen. They also can't open the
  drawer that holds the raw scribbles with real addresses (`raw_events`).

```mermaid
erDiagram
    fact_auth_events ||--o{ summary_logins_hourly : "rebuilt from"
    fact_auth_events ||--o{ summary_user_failures_daily : "rebuilt from"
    fact_auth_events ||--o{ summary_admin_actions_daily : "rebuilt from"
    fact_auth_events ||--o{ suspicious_activity : "rebuilt from"
    summary_logins_hourly {
        date event_date PK
        timestamptz hour_start PK "UTC hour"
        text realm PK
        int logins
        int login_failures
        int users_logged_in
    }
    summary_user_failures_daily {
        date event_date PK
        text realm PK
        text user_key PK "user_id or unknown:hash"
        int failures
        numeric failure_rate "0..1"
    }
    summary_admin_actions_daily {
        date event_date PK
        text realm PK
        text actor_user_id PK
        text action PK
        int actions
    }
    suspicious_activity {
        date event_date PK
        text rule PK
        text realm PK
        text subject PK "user_key or ip_hash"
        int peak
        bool succeeded_after
    }
```

## Concepts (first time they appear)
- **CHECK constraint.** A rule every row must satisfy, enforced by the
  database. An INSERT that breaks it fails. It is the last line of defence
  against a bug in the SQL that fills the table.
- **Composite primary key.** Several columns that together are unique, for
  example `(event_date, hour_start, realm)`. It also creates an index whose
  first column is `event_date`, which makes `DELETE ... WHERE event_date
  BETWEEN` fast.
- **Role.** PostgreSQL's single concept for users and groups. `LOGIN` means
  it can connect. Roles belong to the whole server (*cluster*), not to one
  database.
- **GRANT.** Gives a role a privilege on an object. PostgreSQL denies by
  default, so a role can do nothing until granted. A **column-level** GRANT,
  `GRANT SELECT (col, ...) ON table`, allows only the listed columns.
- **`DO $$ ... $$`.** An anonymous PL/pgSQL block: procedural code (here an
  IF) run once, inline, without creating a function.

## Block by block

### Header comment
- The plain-English picture.
- Why every table starts with `event_date`: the rebuild works in whole days.

### `summary_logins_hourly`
- One row per (day, UTC hour, realm).
- People's `LOGIN`s are counted apart from `CLIENT_LOGIN`, which is a
  machine (the pipeline's own service account). Mixing them would make a
  quiet night look busy.
- `users_logged_in` and `users_failed` are **distinct counts**. This is
  exactly why the table is rebuilt from raw rows (see `summaries.py.md`).
- **CHECK `event_date = (hour_start AT TIME ZONE 'UTC')::date`.** The hour
  must belong to the day it is filed under. `AT TIME ZONE 'UTC'` turns the
  `timestamptz` into the UTC wall-clock time, and `::date` takes its day. If
  the hour were ever computed in another time zone, 23:30 UTC could be filed
  under the next day; this constraint would reject that row.

### `summary_user_failures_daily`
- **`user_key`** is `user_id`. When someone typed a username that doesn't
  exist, there is no `user_id`; the key is then `'unknown:' || <keyed hash
  of the typed name>`.
  - Repeated attempts at the same non-existent name group together.
  - The typed text is never stored (it could be a password typed into the
    wrong box; ADR 0020).
- **`failure_rate numeric(5,4)`** has 4 decimal places, with a CHECK
  keeping it between 0 and 1. `numeric` is exact decimal, so `0.7500` is
  stored exactly. A float might store 0.74999999.
- The failures are split by Keycloak error into three columns:
  - `invalid_user_credentials`: wrong password;
  - `user_disabled`: the account is switched off;
  - `user_not_found`: the name doesn't exist.

### `summary_admin_actions_daily`
- Who changed what: per staff member (`actor_user_id`) and action
  (`create_user`, `disable_user`, `grant_realm_roles`, ...).
- `target_users` = distinct accounts changed.
- "One admin disabled 40 accounts today" is a row you want to see.

### `suspicious_activity`
- `rule` and `subject_type` have **CHECK ... IN (...)** lists. A typo in a
  rule name can't create a third kind of finding silently.
- `failures` vs `peak`:
  - `failures` is everything that day.
  - `peak` is the number that crossed the threshold (most failures in any
    10 minutes, or most accounts in any hour).
  - Example: 51 failures in the day, peak 45 in 10 minutes.
- `succeeded_after` marks brute force followed by a successful login. The
  attacker probably got in.
- `CHECK (first_seen <= last_seen)` is a cheap sanity check.

### The role, `DO $$ ... $$`
```sql
IF NOT EXISTS (SELECT FROM pg_roles WHERE rolname = 'dashboard_reader') THEN
    CREATE ROLE dashboard_reader LOGIN;
END IF;
```
- `CREATE ROLE` has no `IF NOT EXISTS`, hence the block.
- **Why it must tolerate an existing role:** roles are cluster-wide, and
  the test database lives in the same PostgreSQL server as the real
  warehouse. Migrating the test database would otherwise fail with "role
  already exists".
- **Created without a password.** A LOGIN role with no password can't
  authenticate with a password at all, so it is safe until
  `migrate` sets one from `DASHBOARD_DB_PASSWORD`. That is why the password
  isn't in this file, which is in git.

### The grants
- `GRANT USAGE ON SCHEMA public` lets the role look *into* the schema.
  Without it, every table is invisible even with SELECT granted.
- **SELECT, listed table by table:** fact, runs, state, BigQuery state and
  the four summaries.
  - There is deliberately no `GRANT SELECT ON ALL TABLES` and no
    `ALTER DEFAULT PRIVILEGES`.
  - A table added in a future migration stays invisible to the dashboard
    until someone decides it should be visible (*deny by default*).
- **`quarantine_events`: listed columns only.** The dashboard can count and
  explain quarantined events (`rule_ids`, `event_time`). It can't read
  `event`, the JSON as received, which holds the raw IP and typed username.
- **`raw_events`: nothing.** It holds Keycloak's raw responses, raw IPs
  included.

## Edge cases and the tests that cover them
| Case | Test |
|---|---|
| Reader can read the fact, summaries and the allowed quarantine columns | `tests/integration/test_summaries.py::test_dashboard_reader_can_read_summaries_but_not_raw_data_or_write` |
| Reader is refused `raw_events`, `quarantine_events.event`, INSERT, DELETE, CREATE | same test |
| Every dashboard panel's query works under this role | `tests/integration/test_dashboard_queries.py` (12 panel queries) |
| Migration applied twice in one cluster (test database + live) | every integration test run migrates the test database while the live role exists |
| Live check | `bench/results/2026-12-23-m7-summaries/output.txt`: the role reads 10,696 fact rows, `permission denied for table raw_events` |

## What would break if removed
- **The IF NOT EXISTS block.** Migrating a second database in the same
  server fails.
- **USAGE on the schema.** Every dashboard query fails with "permission
  denied for schema public".
- **The column list on `quarantine_events`.** Raw IPs become readable by
  anyone with the dashboard's credentials.
- **The CHECK on `event_date` vs `hour_start`.** A time-zone bug in the hourly
  SQL would be stored silently instead of failing.
