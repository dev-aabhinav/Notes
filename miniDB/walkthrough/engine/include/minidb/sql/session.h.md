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
