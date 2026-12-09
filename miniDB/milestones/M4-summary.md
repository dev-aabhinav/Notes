# M4 summary: transactions and locking

## What was built and why
Until M4, concurrent transactions could see and overwrite each other's uncommitted work, and logical undo
assumed nobody else touched the same keys. Now:

- **Lock manager** (`lock_manager.*`): IS/IX/S/X modes on trees and key values; per-resource FIFO queues with a
  condition variable each; upgrades (S -> X); a background **deadlock detector** (waits-for graph, every
  20 ms, victim = youngest in the cycle).
- **Strict 2PL** in `TransactionManager`: locks released only after the COMMIT is durable or the rollback is
  done. This also makes M2's logical undo safe under concurrency.
- **`TransactionalTree`**: takes the locks each operation needs for its transaction's **isolation level**
  (READ UNCOMMITTED, READ COMMITTED, SERIALIZABLE), then calls the B+ tree. Locks always before latches.
- **Tests**: 11 lock manager tests, 10 isolation tests (each anomaly shown and prevented), bank-transfer crash
  tests (locks + kills + power loss).

```mermaid
flowchart LR
    App[caller] --> TT[TransactionalTree: locks per isolation level]
    TT --> LM[LockManager: queues, upgrades, deadlock detector]
    TT --> T[BPlusTree: latches, logging]
    App --> TM[TransactionManager: BEGIN, COMMIT+fsync then release, ABORT: undo then release]
    TM --> LM
```

## Verified results
| Check | Result | Source |
|---|---|---|
| Tests in Release, ASan+UBSan, TSan | 160 / 160 after the observer fix (3 Release runs, 1 ASan, 1 TSan); before it, 159 / 159 in 10 Release and 3 runs of each sanitizer | local; CI |
| Every M4 commit builds and passes on its own | yes (147 -> 156 -> 158 -> 159) | checked |
| Injected bugs caught (writes without X lock; scans without tree S lock; no FIFO) | 3 / 3 | mutation runs |
| Bank transfers with locks, 4 threads, random kills | 300 / 300 recoveries with the exact total (4,421 transfers) | `bench/results/bank_crash_test_2026-12-09.md` |
| Same with simulated power loss | 300 / 300 (5,037 transfers) | same |

## Problems found and fixed
| Problem | How it was found | Fix |
|---|---|---|
| Test asserted "a deadlock happened" in a timing-dependent scenario | failed once in a fresh clone (threads barely overlapped; no update was lost) | removed; a deterministic deadlock test added |
| Two more timing-dependent assertions (scans > 0, audits > 0) | audit after the above | do-while loops |
| The M3 "unexplained" 4-thread power-loss crash-test failure | appeared again locally without output, then in CI's ASan job with output: "contents match neither 128 nor 129 finished transactions" | **Solved.** `LogManager::Sync` published `durable_end_` before calling the crash test's observer. Another thread's `FlushUntil` saw the new value, returned without the lock, and its commit was counted; a kill before the observer ran let the simulated power cut remove that commit. The engine was durable; the test's knowledge lagged. Fix: observer first, then publish. A new deterministic test fails on the old order. |

## Key decisions and trade-offs (ADR 0008, 0024)
| Decision | Trade-off |
|---|---|
| Strict 2PL, not MVCC | Readers and writers block each other; simple and serializable. |
| Deadlock detection (youngest victim), not timeouts | A detector thread; only real cycles abort. |
| Key-value locks + whole-tree S for scans | No phantoms, simple; a scan blocks all writers of the tree. |
| No SIX mode (S + IX -> X) | Stricter than necessary in that rare case. |
| Release locks only after the commit fsync | Lock hold time includes the fsync. |

## How to run it
```bash
ctest --test-dir build                                           # 159 tests
./build/unit_tests --gtest_filter='Isolation*'                   # the anomaly demonstrations
MINIDB_BANK_KILLS=300 ./build/unit_tests --gtest_filter='*BankTransfersWithLocks*'
```

## 10 interview questions (with model answers)

**1. What is two-phase locking, and what does "strict" add?**
A transaction acquires locks as it goes and releases none until it has acquired all it needs: that guarantees
serializability. Strict 2PL keeps every lock until commit or abort, which prevents others from reading data
that could still be rolled back (no cascading aborts) and, in my engine, makes logical undo safe.

**2. Why intention locks?**
So a scan can lock a whole tree in S without checking every key. Writers take IX on the tree and X on their
key; S on the tree conflicts with IX, so no writer can change anything inside while the scan holds it, yet two
writers on different keys (IX + IX) do not block each other.

**3. How do you prevent phantoms?**
Point reads lock the key value, which works even for a key that does not exist, so it cannot be inserted.
Range scans take S on the whole tree. InnoDB is finer: it locks the gaps between keys (next-key locking).

**4. How does deadlock detection work, and why the youngest victim?**
A thread builds the waits-for graph every 20 ms (edge T1 -> T2 if T1 waits for a lock T2 holds or requested
earlier) and finds cycles with depth-first search. The youngest transaction has probably done the least work,
so aborting it wastes the least. Its waiting call throws; the caller aborts and retries it.

**5. Give a deadlock that involves only one key.**
Two transactions both read key 1 (S locks), then both want to write it: each upgrade waits for the other's S.
I have a deterministic test for exactly that.

**6. Why can't readers overtake a waiting writer in your lock queue?**
Without FIFO, a steady stream of readers could keep a writer waiting forever (starvation). A request is granted
only if it is compatible with everything granted and everything waiting ahead of it. Upgrades are the
exception: they only wait for other holders.

**7. Show me the difference between READ COMMITTED and SERIALIZABLE.**
Under READ COMMITTED the read lock is released right after the read, so another transaction can update the key
and a second read returns a new value, and a scan can see a phantom. Under SERIALIZABLE locks are held, the
writer blocks, and both reads agree. My tests demonstrate each case.

**8. Why are locks released only after the commit's fsync?**
If another transaction read my data before my COMMIT was durable and the machine crashed, recovery would undo
my changes while the other transaction acted on them. Releasing after the fsync means nobody sees data that can
still disappear. (Early lock release is an optimization that needs extra machinery.)

**9. How do you know isolation works under real concurrency and crashes?**
Bank transfers from 4 threads with an auditor summing all balances in serializable scans: every audit sees the
exact total. The same workload killed 600 times at random, half with simulated power loss, recovered to the
exact total every time. And three injected locking bugs were each caught.

**10. What would you change for a production system?**
MVCC so readers never block writers, key-range locks instead of tree-level S for scans, a SIX mode, deadlock
detection on wait rather than periodically, and group commit to shorten lock hold times.

## 5 teach-back questions for you
1. Using the compatibility matrix, explain why two writers on different keys of the same tree do not block each other, but a scan blocks both.
2. A SERIALIZABLE transaction reads key 99 and finds nothing. Another transaction tries to insert 99. What happens, and which anomaly does that prevent?
3. Walk through the read-then-write deadlock on a single key: who waits for whom, what the detector does, and what the application must do next.
4. Why must TransactionalTree take its locks before touching the B+ tree, never while holding a page latch?
5. One of my tests asserted that a deadlock happened, and it failed once. Why was the assertion wrong even though the code was right?

Bonus (the solved mystery): in `LogManager::Sync`, why must the observer be called before `durable_end_` is
stored, and why could the bug only appear with several threads AND simulated power loss?
