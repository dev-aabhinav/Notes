# M2 summary: write-ahead log and crash recovery

## What was built and why
Before M2 a crash lost everything not yet written by the buffer pool, and a crash in the middle of a
B+ tree split could leave a broken tree. Now:

- **Page LSN** in the first 8 bytes of every page (ADR 0018).
- **Write-ahead log** (`LogManager`): CRC-checked records, LSN = byte offset, 1 MiB buffer, `FlushUntil`
  = write + fsync.
- **Logging without touching every line of the tree**: `PageGuard::BeginWrite(txn)` snapshots a page and
  logs the changed byte range on release (ADR 0017). The B+ tree declares every write and ends each
  Insert/Remove with an `OP_END` record.
- **The WAL rule** in the buffer pool (`WriteBack`).
- **Transactions**: begin, commit (COMMIT + fsync = durable), abort (rollback with CLRs).
- **ARIES-style recovery** (`RecoveryManager`): analysis (log end, torn tail, losers), redo (repeat
  history, page LSN check), undo (all losers newest-first; physical for unfinished operations, logical for
  finished ones; CLRs never undone).
- **Sharp checkpoints** and an atomically replaced **master record** (ADR 0019); `Database` facade.
- **`CheckIntegrity()`** on the B+ tree (for tests now, the dashboard later).
- **Crash testing for real** (ADR 0020): fork + SIGKILL at exact records and at random times, chained on the
  same files; power-loss mode cuts the unsynced log tail at a random point.

```mermaid
flowchart LR
    T[B+ tree] -->|BeginWrite + edit| G[PageGuard] -->|PAGE_WRITE| L[LogManager]
    T -->|OP_END| L
    TM[TransactionManager] -->|BEGIN / COMMIT + fsync / ABORT| L
    B[BufferPool] -->|WAL rule: FlushUntil page_lsn| L
    B --> D[(data file)]
    L --> W[(log file)]
    DB[Database open] --> R[RecoveryManager: analysis, redo, undo] --> CK[checkpoint + master record]
```

## Verified results (measured in this milestone)
| Check | Result | Source |
|---|---|---|
| Unit tests (Release, ASan+UBSan, TSan, GitHub CI) | 127 / 127 each | CI run on `c8e6636` |
| Every intermediate commit builds and passes | yes (103 -> 115 -> 127 tests) | checked locally |
| Random kills, kill only | 1,000 / 1,000 recoveries correct | `bench/results/crash_test_2026-12-08.md` |
| Random kills + simulated power loss | 1,000 / 1,000 correct (744 torn tails, 145 kills mid-operation) | same |
| Recovery time in those runs (median / p99) | 1.147 / 3.202 ms (kill only) | same |
| Recovery, 8.0 MB log after checkpoint, nothing flushed, 1,000-op loser | 67.8 ms | `bench/results/recovery_2026-12-08.md` |
| Same at 71.0 MB | 388.0 ms | same |
| Log bytes per random insert | 7,170 (2.05 records) | same |

All on a shared 4-vCPU cloud VM.

## Bugs found during M2 (and how)
| Bug | Found by |
|---|---|
| Recovery read `txn->id` after destroying the transaction (use-after-free) | ASan build; Release passed by luck |
| Crash tests were closing the database cleanly before "crashing" (local variable destructor) | the assertion `redo_applied > 0` failing |
| Recovery time looked log-size dependent (64 ms median) | per-phase timing: the verifier's file copy was still dirty in the OS cache; copies are now fsynced (1.1 ms) |
| Mutation script left stale object files (restored sources had older timestamps) | inconsistent results between builds; forced rebuild |
| Expected `sizeof(InternalNode) == 4092` | the test: it is 4096 because of tail padding |

## Key design decisions and trade-offs
| Decision | Trade-off accepted |
|---|---|
| Byte-range page records via snapshot + diff | Simple and automatic, but **7.2 KB of log per insert** (sorted arrays shift). Physiological per-slot records would be ~50 bytes. |
| Logical undo for finished operations, physical for unfinished | Correct even after pages were split/merged since; needs the M3 rule "writers keep write latches until their operation ends". |
| Repeat history (redo losers too) | Extra redo work for losers, but one undo code path for runtime aborts and recovery. |
| Sharp checkpoints | A pause to flush all dirty pages; no dirty page table needed. |
| Log never truncated | Simple; the log file grows forever (planned fix). |
| Hash index not logged | It refuses writes under a log manager instead of silently being unsafe. |
| Power loss simulated only for the log | Unsynced data-file writes and torn data pages are not simulated (documented gap). |

## Decision for you
**Log volume.** 7,170 bytes per insert means the log, not the data file, is the main I/O cost.
Options: (a) keep byte-range logging until M9 and measure WAL overhead first (my recommendation:
correctness is now well tested, and M3/M4 change the same code); (b) switch the B+ tree to physiological
records now (`LEAF_INSERT page, slot, key, value` and friends), which means about 8 new record types, each
with redo and physical-undo code. Tell me which you prefer.

## How to run it
```bash
cmake -B build -G Ninja && cmake --build build && ctest --test-dir build      # 127 tests
./build/crash_test 1000           # 1,000 random kills
./build/crash_test 1000 1         # ... with simulated power loss
./build/bench_recovery 1,4,16,64 3 1000
```

## 10 interview questions (with model answers)

**1. What does "write-ahead" mean, and where exactly do you enforce it?**
A change must be in the durable log before the changed page can reach the data file. In miniDB the buffer
pool's single write path, `WriteBack`, calls `FlushUntil(page_lsn)` before writing any dirty page. Each
page stores the LSN of its newest logged change, so the pool knows how far the log must be flushed.

**2. When is a transaction committed?**
When the fsync that makes its COMMIT record durable returns. The data pages may stay dirty in memory long
after (no-force); after a crash, redo rebuilds them from the log. Removing that fsync makes my
power-loss crash test fail.

**3. Walk me through recovery.**
Read the master record to find the last checkpoint. Analysis scans forward to the first record whose size
or CRC is invalid (that is the end; a torn tail is cut off) and collects transactions without COMMIT or
ABORT. Redo scans again and re-applies every page change whose LSN is newer than the page's LSN, losers
included. Undo rolls all losers back together, always undoing the newest record first, writing a CLR for
each step. Then a checkpoint.

**4. Why redo the losers' changes if you will undo them anyway?**
"Repeat history" puts the database into the exact pre-crash state, which is the state the undo records
describe. Then undo is the same code as a runtime abort, and logical undo (remove key 42) works no matter
how pages were reorganized afterwards.

**5. What is a CLR, and why is it never undone?**
A compensation log record describes one undo step and carries `undo_next`, where undo should continue.
If recovery itself crashes, the next recovery redoes the CLRs and continues from their `undo_next`, so
nothing is undone twice and rollback always makes progress. I test it by killing a recovery after its
30th CLR: the next recovery performs exactly the remaining 70 undos.

**6. Why do you undo finished operations logically but unfinished ones physically?**
A finished insert's key may have moved to another page through later splits, so byte before-images would
be wrong; removing the key is right wherever it lives. An unfinished operation (killed mid-split) has no
OP_END; its page writes are the newest records and nothing touched those pages afterwards, so restoring
before-images is safe and returns the tree to a valid shape. That is ARIES's nested top action idea.

**7. How do you make redo idempotent?**
Every page stores its page LSN. Redo applies a record only if the page's LSN is smaller than the record's,
then sets the page LSN. Applying the log twice changes nothing the second time, which also makes a crash
during recovery harmless.

**8. How do you detect the end of the log after a crash?**
Each record has a size field and a CRC-32 over the whole record. Decoding is bounds-checked and requires
the payload to match the type exactly. The first record that fails any check is the end; recovery
truncates the file there. My power-loss test cuts the log at random points, and 744 of 1,000 recoveries
had to do this.

**9. How did you test crash recovery, and how do you know the tests are meaningful?**
A forked child does real work and is SIGKILLed: at exact log records (mid-split, mid-rollback,
mid-recovery) and at random times over 1,000 chained crashes on the same files. A deterministic workload
tells the parent exactly which data must exist, and the tree's integrity check must pass. A power-loss mode
also discards unsynced log bytes. I injected four bugs (no commit fsync, no WAL rule, broken redo, skipped
undo) and each was caught by several tests.

**10. What are the weaknesses of your recovery design?**
The log is big (7.2 KB per insert, because I log byte ranges of sorted arrays; real engines log per-slot
operations), it is never truncated, checkpoints pause to flush everything (ARIES uses fuzzy checkpoints),
I do not protect against torn data pages (Postgres uses full-page images, InnoDB a doublewrite buffer),
and the crash tests do not simulate lost data-file writes.

## 5 teach-back questions for you (answer in chat)
1. A page in the buffer pool has page_lsn 5,000 and the log is durable up to 4,000. The pool wants to evict this page. What exactly must happen, in which order, and what could go wrong if it did not?
2. Transaction T inserted key 7 (finished, OP_END written), then started inserting key 9, and the machine crashed in the middle of a leaf split. List what recovery's undo pass does for T, record type by record type.
3. Why is the master record replaced with write-temp + fsync + rename + fsync-directory instead of overwriting it in place?
4. My first crash tests passed but were not testing crashes at all. What was wrong, and which assertion exposed it?
5. Recovery redo re-applies changes of transactions that will be rolled back a moment later. Give two reasons ARIES does this instead of skipping losers during redo.
