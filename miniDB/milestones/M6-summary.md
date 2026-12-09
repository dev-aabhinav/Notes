# M6 summary: SQL

## What was built and why
Until M6 the engine was a library: tables and indexes driven from C++. Now it speaks SQL.

```mermaid
flowchart LR
    T["SQL text"] --> L["lexer: tokens + positions"] --> P["parser: AST (std::variant)"]
    P --> B["binder: names -> positions, types"]
    B --> PL["planner: statistics + cost model"]
    PL --> E["executors (Volcano) = plan nodes"]
    E --> TM["TableManager: locks, heap, indexes"]
    S["Session: autocommit / BEGIN..COMMIT, errors as results"] --> P
```

- **Parser** (ADR 0006): CREATE TABLE / INDEX, INSERT, SELECT with WHERE, two-table JOIN, ORDER BY, LIMIT,
  COUNT(*), UPDATE, DELETE, BEGIN / COMMIT / ROLLBACK, ANALYZE, EXPLAIN [ANALYZE]; errors with line and column.
- **Binder + expressions**: name resolution, type checks, three-valued logic, overflow checks.
- **Planner** (ADR 0029): statistics, selectivity, a cost model; access path, join order and method, sort
  elimination, LIMIT budgets.
- **Executors** (ADR 0030): SeqScan, IndexScan, Filter, NestedLoopJoin, IndexNestedLoopJoin, Sort, Limit,
  Count, Project; DML finds rows first, then changes each under its X lock after re-checking the WHERE.
- **Sessions** (ADR 0031): autocommit, explicit transactions, any failure rolls the transaction back.
- **`minidb_sql`** shell.

## Verified results
| Check | Result | Source |
|---|---|---|
| Tests in Release, ASan+UBSan, TSan | 225 / 225 | local; CI |
| Differential tests: random queries vs an independent reference, 40 seeds | ~40,000 queries, all equal | `sql_differential_test` |
| Planner's index-vs-scan choice within 10% of the faster measured path (0.1% .. 100%) | 10 / 10 after recalibration (9 / 10 before), in-sample | `bench/results/sql_2026-12-09.md` |
| Selective join: index nested loop vs nested loop | 0.9 ms vs 737 ms | same |
| SQL point lookup (parse + plan + execute, autocommit) | 6.8 us | same |
| Single-row INSERT statements | 16,000 / s | same |
| SQL transfers, 4 sessions, UPDATE balance +- x, deadlock retries | exact total; 139 commits, 153 retries | `sql_test` |
| Mutations caught (strict bound as inclusive, DESC ignored, index batch resume) | 3 / 3 | |

## Problems found and fixed
| Problem | How it was found | Fix |
|---|---|---|
| **Upper-bound-only index range included NULLs** (`a < -6` returned rows with NULL a) | the differential test, on its first run | start such ranges at the smallest non-NULL value |
| **Planner cost constant mis-calibrated** (index chosen at 20% where a full scan was 1.7x faster) | `bench_sql`, which times both alternatives | refit from that run (0.08 -> 0.17); the first fit came from a benchmark whose full scan copied every row |
| Statistics: inserts and deletes cancelled out in the staleness counter | while writing it | count changes in absolute terms, track net separately |
| Error positions pointed at the operator (`+`) not the expression | the error-message tests | binary nodes take their left operand's position |
| My test miscounted tokens (13 vs 14) | the test failed | fixed the test |

## Key decisions and trade-offs
| Decision | Trade-off |
|---|---|
| Hand-written recursive descent | Readable, precise errors; grows by hand. |
| Small cost model, one calibrated constant | Right on the measured shapes; assumes uniform, independent columns. |
| Statistics in memory, auto-refreshed | No catalog storage; one scan per table after a restart. |
| Scans buffer their matches in Open (with a LIMIT budget) | Short latches, simple; memory for large unfiltered blocking queries. |
| Any error rolls back the transaction | No savepoints needed; clients retry whole transactions. |
| SERIALIZABLE default | Safest; concurrent UPDATEs on one table deadlock often (S -> X upgrades). |

## How to run it
```bash
./build/minidb_sql demo
ctest --test-dir build                                    # 225 tests
for i in $(seq 1 40); do MINIDB_SQL_SEED=$i ./build/unit_tests --gtest_filter='SqlDifferential*'; done
./build/bench_sql 100000 5
```

## 10 interview questions (with model answers)

**1. Walk me through what happens to `SELECT name FROM users WHERE age > 30 ORDER BY age LIMIT 5`.**
The lexer makes tokens with positions; the parser builds a SelectStmt; the binder resolves `age` and `name`
to row positions and checks types; the planner estimates selectivity of `age > 30` from min/max, costs a
full scan + sort against an index scan on age that already delivers the order, and with LIMIT 5 the index
plan only reads ~5 rows; executors run Limit -> Project -> IndexScan(stop after 5); autocommit commits.

**2. How does your planner decide between an index scan and a full scan?**
Cost = pages + 0.01 x rows for a full scan, 3 + 0.18 x fetched rows for an index scan; fetched rows come
from selectivity estimates (1/distinct for equality, a fraction of [min, max] for ranges). The 0.17 per
random fetch was fitted on a benchmark that times both paths; the crossover is ~12% of the rows.

**3. Tell me about a time your measurements proved you wrong.**
My first constant came from an M5 benchmark whose full scan copied every row into a vector, so scans looked
2.5x slower than they are in the executor. A benchmark that timed both alternatives showed the planner
picking the index at 20% of rows where a full scan was 1.7x faster. I refit the constant from that run and
noted that the check is in-sample.

**4. Why does `WHERE age != 31` not return rows where age is NULL?**
Three-valued logic: NULL != 31 is UNKNOWN, and WHERE keeps only TRUE. Same for NOT (age = 31).

**5. How did you test the SQL layer?**
Unit tests for each statement and every error message, and differential testing: random data with NULLs,
random nested predicates, ORDER BY / LIMIT / joins / UPDATE / DELETE, compared with a brute-force reference
I wrote separately. It found a NULL bug in index ranges on its first run; 40 seeds (~40,000 queries) pass.

**6. What is the Halloween problem and how do you avoid it?**
An UPDATE that scans an index and moves rows forward in it could meet the same row again and update it
twice. I collect all matching RIDs first, then update; a test updates `id = id + 1000` over 300 rows.

**7. How do UPDATEs avoid lost updates under READ COMMITTED?**
The scan may not hold locks; each row is then X-locked, re-read, the WHERE re-checked, and the new value
computed from the locked row, so `balance = balance - 10` always uses the latest committed balance.

**8. Volcano model: what are blocking operators and why do they matter?**
Sort, count and a nested loop's inner must see all their input first; they hold rows in memory and stop a
LIMIT from cutting work short. The planner only turns LIMIT into a scan budget when nothing blocks.

**9. How do you choose a join strategy?**
Push single-table conditions into each scan, then compare: nested loop (outer cost + inner cost + pairs x
CPU) vs index nested loop (outer cost + outer rows x (descent + rows per key x fetch)) for both join
orders. A selective outer with an index on the inner join column wins by orders of magnitude.

**10. Why does an error inside BEGIN ... COMMIT roll back everything?**
Without savepoints there is no way to undo just the failed statement, and continuing could commit a
half-done change. Rolling back immediately is simple and safe; the message says so.

## 5 teach-back questions for you
1. Parse `a OR b AND NOT c = 1` by hand into a tree and explain which function call produced each node.
2. With 100,000 rows in 1,247 pages and ages 0..999, compute the planner's cost for `age BETWEEN 0 AND 99` both ways and say which it picks.
3. Why did the NULL bug only appear for ranges with an upper bound and no lower bound?
4. In `UPDATE acct SET balance = balance - 10 WHERE id = 3`, list every lock taken and when it is released under SERIALIZABLE.
5. Explain why the first calibration was wrong and why "10 / 10 after recalibration" is weaker evidence than it sounds.
