# Walkthrough: `engine/include/minidb/sql/session.h` (M6)

**Library analogy.** One counter clerk per visitor. Each request is handled on its own (autocommit) unless
the visitor says "start a batch" (BEGIN); then nothing is final until "done" (COMMIT) or "forget it"
(ROLLBACK). If anything in a batch fails, the whole batch is undone and the visitor is told.

## Behaviour (ADR 0031)
- Autocommit outside BEGIN; BEGIN [ISOLATION LEVEL ...] / COMMIT / ROLLBACK; default SERIALIZABLE.
- Any failure inside a transaction (error, duplicate key, deadlock victim) rolls back the whole transaction.
- CREATE is refused inside a transaction (it commits on its own).
- `Execute` returns a `QueryResult` (ok/error + position, columns, rows, message, plan, affected, time); it
  does not throw for SQL or data problems. `Format()` prints an ASCII table.

## DML
- INSERT: values bound with an empty scope (constants), placed by the column list, validated, inserted.
- DELETE / UPDATE: access path for the WHERE -> collect RIDs -> per RID `DeleteIf` (X lock, re-read,
  re-check WHERE) -> UPDATE inserts the new version computed from the LOCKED row (no lost updates).
- Statistics are told about inserted / deleted rows.

## Measured consequence (SERIALIZABLE default)
Concurrent UPDATE transactions on one table: each scan holds S, then needs X: one becomes a deadlock victim
and the client retries (139 commits, 153 retries in the transfer test). Correct, contended.

## M7 changes: `SessionPolicy`, visitor namespaces

**Library analogy.** A visitor gets a personal shelf labelled with their badge number. When they ask for
"notes", the clerk looks on their shelf first ("v_3fa94c1e_notes"), then on the public shelves. Public books
can be read, not written in. The clerk never says the badge number out loud.

- `SessionPolicy`: `table_prefix`, `shared_tables_read_only`, `max_tables`, `max_rows_per_table`,
  `max_result_rows`, `statement_timeout`. The default (all zero / empty) is unrestricted, so the shell,
  the tests and the server's seeding behave exactly as in M6.
- `QueryResult::truncated`: the result was cut at `max_result_rows`.
- `ResolveTable(name, for_write)`: own table first, then shared; refuses names starting with `v_` (other
  visitors' internals) and writes to shared tables.
- `InternalName`: what CREATE stores (`prefix + name`).
- `HidePrefix`: removes the prefix from the error, message, plan and column names before returning.
- `RollbackOpenTransaction()`: used by the server's sweeper for a transaction left open too long.

```mermaid
flowchart TD
    Q["visitor writes: SELECT * FROM notes"] --> R{"ResolveTable('notes')"}
    R -->|"v_3fa94c1e_notes exists"| OWN["own table"]
    R -->|"else: 'notes' exists and has no v_ prefix"| SH["shared table (read-only)"]
    R -->|"else, or name starts with v_"| E["QueryError: no table 'notes'"]
```

**Design point (ADR 0032):** namespacing is done by *names in the SQL layer*, not by separate storage.
It is simple and everything stays in one database (so one dashboard shows everyone's activity), but it is
a naming rule, not a wall: a bug in `ResolveTable` could expose another visitor's table. The tests
(`sql_policy_test`, and `VisitorsAreIsolatedOverHttp` in the server tests) are the guard.
