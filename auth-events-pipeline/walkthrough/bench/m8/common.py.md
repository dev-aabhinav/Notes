# `bench/m8/common.py`

## What this file is for
These are the small helpers shared by every M8 measurement script:
- pipeline settings pointed at the host ports;
- a way to run SQL inside Keycloak's own database;
- percentiles;
- a one-line machine description, stamped on every result.

**Plain English.** This is the inspector's kit. The inspector checks the
clerk's work against the guard's **original logbook** (Keycloak's database),
not against the clerk's own copy.

## Concepts (first time they appear)
- **Ground truth.** An independent source of what really happened. Here it is
  Keycloak's `event_entity` and `admin_event_entity` tables: every event
  Keycloak stored, before any pipeline code touched it. Comparing the
  warehouse with it proves "no loss, no duplicates" directly, instead of
  trusting the pipeline's own counters.
- **Nearest-rank percentile.** p95 = the smallest value with at least 95% of
  the values at or below it. With 16 runs, p95 is the 16th value (the
  maximum), because ceil(16 × 0.95) = 16. The bench says so instead of
  pretending to more precision than 16 samples give.

## Block by block
- `ROOT`: the repository root, two folders up from this file.
- `dotenv()`: reads `.env` the same way as `tests/integration/conftest.py`.
- `settings(db)`: the real `load_settings`, with Keycloak on
  `localhost:8080` and the warehouse on `localhost:5433` (the host side of
  Compose's port mappings), and any database name. The bench can use scratch
  databases next to the live one.
- `keycloak_sql(query)`:
  - Runs `psql` inside the `keycloak-db` container
    (`docker compose exec -T keycloak-db ...`). keycloak-db is **not
    published** to the host on purpose, and the bench doesn't change that.
  - `-At -F "\t"` gives unaligned output with tabs and no headers, so each
    line splits into fields.
  - `ON_ERROR_STOP=1` plus `check=True` means a SQL error raises instead of
    returning nothing.
  - The query goes on stdin (`-f -`), so no shell quoting of the SQL.
- `realm_id()`: the demo realm's internal id (events store the id, not the
  name).
- `epoch_ms()`: Keycloak stores epoch milliseconds.
- `percentile()`: nearest-rank, explained above. `-(-a // b)` is integer
  ceiling division.
- `machine()`: vCPUs, RAM from `/proc/meminfo`, kernel, Docker server version
  and Python version.

## What would break if removed
Every result file would lose its machine line, and every script would
re-invent the Keycloak access. The honesty rule (date, machine, command and
raw output with every number) relies on these helpers.
