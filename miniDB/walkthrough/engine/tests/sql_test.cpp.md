# Walkthrough: `engine/tests/sql_test.cpp` (M6)

| Test | What it proves |
|---|---|
| `SelectWhereOrderLimitCount` | WHERE, ORDER BY with NULL first / last, LIMIT, COUNT, expressions in the SELECT list |
| `NullSemantics` | `= NULL` matches nothing; `!=` and `NOT` skip NULLs; UNKNOWN OR TRUE = TRUE |
| `JoinsAndAmbiguity` | joins with and without an inner index; NULL join keys never match; ambiguity / alias errors |
| `InsertUpdateDelete` | column lists, UPDATE with expressions, DELETE; indexes stay consistent |
| `UpdateTouchesEachRowOnce` | the Halloween problem: `SET id = id + 1000` over 300 rows updates exactly 300 |
| `ErrorsAreClearAndChangeNothing` | every message; a failing multi-row UPDATE leaves the table unchanged |
| `TransactionsCommitRollbackAndFailure` | ROLLBACK, COMMIT, an error rolls the whole transaction back, DDL refused, scripts stop at the first error |
| `PlannerChoosesIndexesWhenTheyPay` | index for 1% ranges, full scan for 97%; sort elimination; LIMIT budget; EXPLAIN ANALYZE actuals |
| `JoinUsesTheInnerIndexForASelectiveOuter` | index nested loop chosen and both FROM orders agree |
| `StatisticsAreRefreshedWhenTheTableGrows` | re-analysis after growth |
| `ConcurrentTransfersKeepTheTotal` | 4 sessions, UPDATE balance = balance +- x in transactions, deadlock retries, exact total |
