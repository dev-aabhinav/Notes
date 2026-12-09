# Walkthrough: `engine/tests/sql_policy_test.cpp` (M7)

Fixture (line 20): a fresh database with a shared `users` table (10 rows), an unrestricted admin session,
and two visitor sessions `a_` (`v_aaaa0001_`) and `b_` (`v_bbbb0002_`) with tight limits: 2 tables,
5 rows per table, 3 result rows, 200 ms. Small limits make each limit reachable in a few statements.

| Test | What it proves |
|---|---|
| `SharedTablesAreReadableButNotWritable` (line 68) | Visitors can SELECT `users` but INSERT / UPDATE / DELETE / CREATE INDEX / DROP on it fail with the read-only message. |
| `VisitorsHaveTheirOwnInvisibleTables` (line 80) | `a` and `b` can both create `notes`; each sees only their own rows; neither can reach the other by the internal name; messages never contain the prefix; `v_` names are reserved. |
| `LimitsAreEnforced` (line 103) | Third table refused; sixth row refused; SELECT returns 3 rows with `truncated`; DROP frees a table slot; a dropped table is gone. |
| `LongStatementsTimeOut` (line 118) | A 9-million-pair join stops at 200 ms (in < 2 s total); the session still works; inside BEGIN the timeout rolls the transaction back (the inserted row is gone). |
| `DropTableIsDurableAndStalePointersAreRefused` (line 142) | DROP removes the table and its indexes, also after reopening the database; a `TableInfo*` taken before the drop makes `Insert` throw instead of writing into dropped pages; DROP is refused inside a transaction; the name can be reused. |

**Why the join in `LongStatementsTimeOut` matches nothing:** `b1.x = b2.x + 100000` is never true for
x < 3000, so the join compares all 9 million pairs and returns nothing. This tests the `CheckDeadline`
call *inside* one `Next()` of the join (`executor.cpp`), not only between returned rows.
