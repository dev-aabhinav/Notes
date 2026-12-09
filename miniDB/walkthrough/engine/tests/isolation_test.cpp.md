# Walkthrough: `engine/tests/isolation_test.cpp` (M4)

Isolation through the whole stack (Database, TransactionalTree, LockManager, B+ tree, WAL). Each anomaly is
shown **happening** at a weak level and **prevented** at a stronger one: the tests double as definitions.

| Anomaly | Shown at | Prevented at | How the test sees it |
|---|---|---|---|
| Dirty read (reading uncommitted data) | READ UNCOMMITTED: reader sees 500, writer aborts, value gone | READ COMMITTED: reader blocks (`NumWaiting() == 1`) until the writer aborts, then sees nothing | |
| Non-repeatable read (same read, two answers) | READ COMMITTED: 70 then 71 | SERIALIZABLE: writer blocks, second read still 70 | |
| Phantom (a new row in a range) | READ COMMITTED scan: 10 then 11 rows | SERIALIZABLE scan: insert into the range blocks | |
| Point phantom | | SERIALIZABLE read of missing key 99 blocks inserting 99 | key-value locks |
| Lost update | | 4 threads x 50 read-modify-write increments: final 200 | upgrade deadlocks -> victims retry |
| Read-then-write deadlock | | two transactions read key 1, both write it: younger aborted, older's write lands | deterministic version of the above |
| Invariant under load | | bank: 4 tellers + an auditor; every audit and the end sum to 20,000, no negative balance | |

**A flaky assertion found and removed:** the increments test first asserted "at least one deadlock happened".
In one fresh-clone run the four threads barely overlapped (9 ms total), no deadlock occurred, and the test
failed although no update was lost. Whether threads overlap is timing, so that assertion was removed and
`ReadThenWriteBySameKeyDeadlocks` forces the deadlock deterministically instead. The audit loop also became a
do-while so "audits > 0" cannot depend on timing.

Retry pattern used everywhere:
```cpp
while (true) {
    Transaction* t = db.Begin();
    try { ...; db.Commit(t); break; }
    catch (const TransactionAbortedError&) { db.Abort(t); }   // victim: undo, release, try again
}
```
