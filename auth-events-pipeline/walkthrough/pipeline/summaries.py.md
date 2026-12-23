# `pipeline/summaries.py`

## What this file is for
It rebuilds the four **summary tables** for a range of days:
- `summary_logins_hourly`
- `summary_user_failures_daily`
- `summary_admin_actions_daily`
- `suspicious_activity`

Three things call it:
- the hourly Airflow DAG `auth_events_daily_summary`, for the last 3 days;
- the CLI: `docker compose run --rm pipeline summaries --day D --days N`;
- the integration tests.

**Plain English.** This is the **warden's report**. The register
(`fact_auth_events`) has one book per day. Every hour the warden tears out the
last 3 days of the report and rewrites them from the books. Suppose the guard
wrote an entry late, or a whole day was re-copied by a backfill. Either way it
lands in the right day of the report at the next rewrite. Rewriting the same
days twice gives exactly the same report.

```mermaid
flowchart TD
    C[rebuild_summaries conn, first_day, last_day] --> V{last_day before first_day?}
    V -->|yes| E[ValueError]
    V -->|no| L[pg_advisory_lock 7_201_004<br/>session level, waits]
    L --> T[BEGIN<br/>SET TRANSACTION ISOLATION LEVEL REPEATABLE READ]
    T --> LOOP[for each of the 4 tables]
    LOOP --> D[DELETE rows WHERE event_date BETWEEN]
    D --> I[INSERT ... SELECT from fact_auth_events<br/>sql/summaries/table.sql]
    I --> LOOP
    LOOP -->|done| CM[COMMIT: readers switch to the new days at once]
    LOOP -.->|any error| RB[ROLLBACK: old days stay]
    CM --> U[finally: pg_advisory_unlock]
    RB --> U
```

## Why rebuild instead of update (ADR 0027)
There are two ways to keep a summary current:
- **Incremental.** Add each 15-minute run's rows to the counters.
- **Rebuild.** Throw the days away and compute them again.

Incremental looks cheaper, but it breaks in three ways:
1. **Retries double-count.** If a run is retried after adding its rows, the
   counters go up twice. Making that safe needs a ledger of which runs were
   added.
2. **Distinct counts can't be added.** Say 30 users logged in this hour,
   with 20 in the first half and 15 in the second. "Distinct users this hour"
   is not 20 + 15, because someone who logged in twice is counted once. You
   need the raw rows.
3. **Late data and backfills** change past days. Incremental counters would
   need their own correction path.

Rebuild has none of these problems, and here it costs about **0.04 seconds**
for 3 days (`bench/results/2026-12-23-m7-summaries/`).

## Concepts (first time they appear)
- **Summary table / aggregate table.** A small table of precomputed totals.
  Dashboards read it instead of scanning millions of fact rows on every
  refresh.
- **Lookback.** How many recent days are recomputed each run. Here 3: today,
  yesterday, the day before.
- **REPEATABLE READ.** A PostgreSQL isolation level. The default level, READ
  COMMITTED, takes a fresh snapshot for every statement. REPEATABLE READ takes
  **one snapshot** at the first query of the transaction and uses it to the
  end. A load can commit new rows halfway through the rebuild; with one
  snapshot, all four tables are still computed from the same set of facts.
- **Snapshot.** The set of committed rows a query is allowed to see. Rows
  committed later are invisible to it. PostgreSQL does this with MVCC (rows
  carry the transaction IDs that created and deleted them).
- **Serialization failure.** The error `could not serialize access due to
  concurrent update`, raised under REPEATABLE READ when you try to change a
  row that someone else changed after your snapshot was taken.
- **Session-level advisory lock.** `pg_advisory_lock(n)` holds lock *n*
  until `pg_advisory_unlock(n)` or until the connection closes, across
  transactions. Compare `pg_advisory_xact_lock`, which the load uses and which
  ends with the transaction.

## Block by block

### Module docstring
States the idea in plain English, then the mechanism (one transaction,
DELETE + INSERT ... SELECT, readers see old or new). Anyone opening the file
learns the contract before the code.

### Constants
```python
SUMMARY_SQL_DIR = SQL_DIR / "summaries"
TABLES = ("summary_logins_hourly", "summary_user_failures_daily",
          "summary_admin_actions_daily", "suspicious_activity")
```
- The SQL lives in `.sql` files next to the migrations, not in Python
  strings. That way it can be read, diffed and pasted into `psql` as is.
- `TABLES` is also an **allow-list**. `summary_sql()` refuses any other name,
  and the DELETE uses these names as identifiers.

```python
LOOKBACK_DAYS = 3
```
Three days cover the ways an event can arrive late:
- a late commit (minutes);
- the 00:30 reconciliation of yesterday;
- a pipeline outage of a day or so.
Anything older needs a manual rebuild (RUNBOOK).

```python
SUMMARY_LOCK_ID = 7_201_004
```
The project's advisory lock numbers:

| Lock | Used by |
|---|---|
| `7_201_001` | migrate |
| `7_201_002` | partitions and load |
| `7_201_003` | BigQuery sync |
| `7_201_004` | summaries |

The comment explains the subtle part. Why is the lock taken *before* the
transaction? Suppose rebuild B waits for the lock *inside* its own REPEATABLE
READ transaction:
1. B's snapshot was taken before rebuild A committed.
2. When A finishes, B wakes up and tries to DELETE rows that A inserted after
   B's snapshot.
3. B gets a serialization failure.

Taking the lock first means B's snapshot starts after A has committed.

```python
BRUTE_FORCE_FAILURES = 10
BRUTE_FORCE_WINDOW = timedelta(minutes=10)
SPRAY_ACCOUNTS = 5
SPRAY_WINDOW = timedelta(hours=1)
```
The rule thresholds. They are Python values passed as query parameters, so a
test or a future setting can change them without touching the SQL. They sit
well above normal simulator behaviour, where a person gives up after at most
3 wrong passwords. `timedelta` values reach PostgreSQL as `interval` values
through psycopg.

### `RebuildResult`
```python
@dataclass
class RebuildResult:
    first_day: date
    last_day: date
    rows: dict[str, int] = field(default_factory=dict)
    seconds: float = 0.0
```
What happened, for logs, for the CLI's JSON output and for the Airflow
task's return value (visible in the UI).
- `field(default_factory=dict)` gives each result its own dict. Writing
  `= {}` would share one dict between all instances, the classic mutable
  default bug.
- `summary()` turns dates into ISO strings so the result is JSON-friendly.

### `lookback(day, days=3)`
```python
return day - timedelta(days=days - 1), day
```
- **Why `days - 1`:** 3 days ending on Dec 23 are Dec 21, 22, 23. Dec 23
  minus 2 days is Dec 21.
- `days < 1` is refused, because 0 days would give `first_day > last_day`.

### `summary_sql(table)`
Reads `sql/summaries/<table>.sql`, but only for the names in `TABLES`. A typo
gives a clear `ValueError` rather than a missing file deeper down.

### `rebuild_summaries(conn, first_day, last_day)`
1. **Guard:** a reversed range raises immediately.
2. **`params`:** one dict for every query. Each SQL file uses only the keys it
   needs; psycopg ignores the others.
3. **Lock** (session level, waits for a running rebuild).
4. **`with conn.transaction():`** The connection is in autocommit mode
   (`pipeline/db.py`), so this block is the transaction: BEGIN at the start,
   COMMIT at the end, ROLLBACK if an exception escapes.
5. **`SET TRANSACTION ISOLATION LEVEL REPEATABLE READ`** must be the first
   statement in the transaction, before any query takes the snapshot.
6. **For each table:**
   - `DELETE FROM {table} WHERE event_date BETWEEN ...`, then the INSERT
     from the file.
   - `sql.Identifier(table)` quotes the table name safely. Values (dates)
     are bound as parameters; names can't be, so they go through
     `sql.Identifier`.
   - `cur.rowcount` is the number of rows the INSERT wrote.
7. **`finally:` unlock.** This happens even after an error, otherwise the
   next rebuild would wait forever on this connection's lock.
8. Time and log the result.

## Edge cases and the tests that cover them
| Case | Test |
|---|---|
| 3-day window, month boundary, 1 day, 0 days refused | `tests/unit/test_summaries.py::test_lookback_is_three_days_ending_with_the_day` |
| Every table has its SQL file, filtered to the rebuilt days | `test_every_summary_table_has_its_sql_and_filters_on_the_days` |
| Unknown table name | `test_unknown_table_is_refused` |
| Reversed range | `test_rebuild_refuses_a_reversed_range` |
| Thresholds above normal behaviour | `test_thresholds_sit_above_normal_behaviour` |
| Rebuild twice, same rows | `tests/integration/test_summaries.py::test_rebuilding_twice_gives_the_same_rows` |
| Only the lookback days change; a late event is picked up | `test_only_the_lookback_days_are_rebuilt_and_late_events_are_picked_up` |
| A failing rebuild keeps the old rows and frees the lock | `test_a_rebuild_that_fails_keeps_the_previous_summaries` |

## What would break if removed
- **The DELETE.** Rows would pile up on each rebuild, or hit the primary key.
  Mutation 5 in the bench fails 3 tests.
- **The `finally` unlock.** One failed rebuild would block every later
  rebuild on that connection. Mutation 4 fails the failed-rebuild test.
- **REPEATABLE READ.** The four tables could disagree, for example the
  hourly totals counting a load that the per-user table missed. No test
  catches this: it is a race, hard to force deterministically. The guarantee
  comes from PostgreSQL's documented behaviour.
- **Taking the lock outside the transaction.** Two overlapping rebuilds
  (a manual one during the scheduled one) would fail with a serialization
  error instead of queueing.
- **The `TABLES` allow-list.** A caller could pass any table name into the
  DELETE.
