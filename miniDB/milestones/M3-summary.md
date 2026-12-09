# M3 summary: concurrency

## What was built and why
Until M3 one thread at a time. The API server (M7) will serve many requests at once, so every shared
structure now has a rule for who may touch it when:

- **Page latches:** a `std::shared_mutex` per buffer-pool frame (readers share, one writer). Guards take
  them in read, write or no-latch mode; rule "pin, then latch; unlatch, then unpin".
- **Buffer pool:** one mutex around the page table, free list, replacer and frame metadata; atomic counters.
- **B+ tree latch crabbing (ADR 0022):** readers crab with shared latches; writers try **optimistically**
  (shared latches, exclusive only on the leaf) and fall back to **pessimistic** crabbing (exclusive from the
  header, ancestors released above the lowest safe node). Scans move right with a try-latch and re-descend
  on contention.
- **The rule that ties M2 and M3 together:** an operation keeps every page it changed write-latched until
  its page records and its OP_END (or closing CLR) are in the log; a failed operation restores its pages
  before releasing them. Otherwise physical undo after a crash could overwrite another thread's work.
- **Log and transaction managers:** mutexes; the checkpoint lists running transactions and appends its record
  inside the same critical section (a COMMIT can no longer slip between).
- **Checkpoints** wait for running write operations (checkpoint latch).
- **Hash table (ADR 0023):** shared directory latch + bucket latches; exclusive directory latch for splits.
- **Tests:** 7 multi-threaded stress tests; 4-thread crash tests; everything under TSan in CI with page-latch
  lock-order reports suppressed (frames are reused for different pages; tree order is the real order).
- **Benchmarks:** B+ tree throughput at 1/2/4 threads (optimistic vs pessimistic) and the buffer pool alone.

```mermaid
flowchart TD
    CK["checkpoint latch (shared per write op, exclusive per checkpoint)"] --> HD["hash directory latch"]
    HD --> PL["page latches, in tree order"]
    PL --> BM["buffer pool mutex"]
    BM --> LM["log mutex"]
```
(the lock hierarchy: locks are only ever taken top to bottom)

## Verified results (measured in this milestone, shared 4-vCPU cloud VM)
| Check | Result | Source |
|---|---|---|
| Tests (Release, ASan+UBSan, TSan), each test in its own process | 136 / 136 each, twice | local; CI |
| Every M3 commit builds and passes on its own | yes (127 -> 136 tests) | checked |
| 4-thread random kills | 1,000 / 1,000 correct (160 mid-operation) | `bench/results/crash_test_threads_2026-12-09.md` |
| 4-thread kills + simulated power loss | 1,000 / 1,000 correct (221 mid-operation, 433 torn tails) | same |
| B+ tree ops/s, 1 thread (read-heavy / mixed / write-heavy, optimistic) | 1.89M / 1.62M / 1.76M | `bench/results/concurrency_2026-12-09.md` |
| Same at 4 threads | 412k / 318k / 263k | same |
| Optimistic vs pessimistic at 4 threads | 1.9x / 3.8x / 2.4x faster; 0.6-2.9% retries | same |
| Buffer pool alone, 1 -> 2 threads | 22.6M -> 2.25M page accesses/s | same |

## The honest headline
The engine is **correct** under concurrency but **does not scale**: more threads means less throughput.
I measured why: the single buffer pool mutex, taken about 8 times per tree operation, loses 90% of its
throughput as soon as a second thread competes (contended mutexes sleep in the kernel).

## Things that went wrong and how they were found
| Problem | Found by | Fix |
|---|---|---|
| Checkpoint could list a just-committed transaction as running (recovery would undo a commit) | reasoning about the race while adding locks | list taken inside the log's critical section that appends the checkpoint |
| Logging after releasing latches would corrupt the tree on crash | design (ADR 0017 rule), then an experiment: seed 1 failed on its first kill | OP_END logged before any latch is released |
| Tiny-pool tests failed with BufferPoolFullError | the tests | crabbing holds more pins (about 3 x height); pools resized with measured heights |
| TSan lock-order reports on page latches | TSan | analysed (frame reuse), suppressed for page latches only, every test in its own process clean |
| A 4-thread crash test failed under TSan with "0 transactions" | the test's own progress assertion | children were killed before doing anything (TSan is slow): the loop now waits for progress on half the iterations |
| One unexplained ASan failure of the same test (output not captured) | full-suite run | not reproduced in 4 full runs, 26 stress runs, 900 ASan kills, 3,000+ Release kills; likely the same no-progress cause; failure messages improved |
| A commit that did not build on its own | per-commit build check | history rebuilt before pushing |

## Key decisions and trade-offs
| Decision | Trade-off accepted |
|---|---|
| One pool mutex | Simple and correct; measured bottleneck (ADR 0021). |
| Optimistic then pessimistic crabbing | More code; 2-4x faster than pessimistic alone. |
| Keep changed pages latched until OP_END | Longer latch hold times; required for correct physical undo. |
| Try-latch scans that re-descend | A scan may restart under contention; never deadlocks with right-to-left writers. |
| Fail fast when the pool is full | Pools must be sized for threads x ~3 x height pins. |
| TSan suppression for page-latch lock order | Relies on the tree-order argument instead of the tool for page latches. |

## Decision for you
**Make the engine actually scale?** Options:
(a) **Postgres-style buffer pool now** (partitioned page table with shared locks, atomic pin counts, CLOCK
replacement instead of LRU-2): the real fix; a few days of careful work, all crash/TSan tests re-run.
(b) **Keep it, move on to M4 (transactions and locks)** and do (a) in M9 (benchmarks), where scaling is
measured anyway. My recommendation: **(b)**. Correctness is solid, M4-M8 do not depend on raw throughput,
and the dashboard can *show* this bottleneck honestly. Tell me which you prefer.

## How to run it
```bash
ctest --test-dir build                         # 136 tests
./build/crash_test 1000 0 41 25000 4           # 1,000 kills, 4 threads
./build/bench_pool_contention 1 3
./build/bench_concurrency 2 3 200000
cmake -B build-tsan -G Ninja -DCMAKE_BUILD_TYPE=Debug -DENABLE_TSAN=ON -DMINIDB_BUILD_BENCH=OFF && cmake --build build-tsan && ctest --test-dir build-tsan
```

## 10 interview questions (with model answers)

**1. Latch vs lock?**
A latch protects an in-memory structure (a page's bytes) for microseconds and is held by a thread; a lock
protects logical data (a row) for a whole transaction and is managed by the lock manager. miniDB has latches
since M3; locks come in M4.

**2. Explain latch crabbing.**
Take the child's latch before releasing the parent's, so nobody can change the link between them while you
move. Readers use shared latches. Writers release ancestors only when the current node is safe, meaning the
change cannot propagate up to them (an insert into a non-full node cannot split it).

**3. Why optimistic first?**
Most writes do not split or merge. Optimistic writes take shared latches down and an exclusive latch only on
the leaf, so writers do not serialize on the header and root. If the leaf turns out unsafe, restart
pessimistically. Measured: only 0.6-2.9% of writes restarted, and it was 1.9-3.8x faster at 4 threads.

**4. How do you avoid deadlocks between latches?**
A global order: checkpoint latch, hash directory latch, page latches top-down, pool mutex, log mutex. Within
the tree, siblings are latched only while holding their parent, and scans that move right never wait (they
try-latch and re-descend), so right-to-left sibling latching by writers cannot form a cycle.

**5. Your tree code holds latches longer than textbook crabbing. Why?**
Recovery undoes an unfinished operation by writing back byte images. That is only correct if no other thread
changed those pages in between, so an operation keeps every page it changed latched until its OP_END is
logged. I demonstrated it: logging after releasing made a 4-thread crash run fail on its first kill.

**6. How do you test concurrent code?**
Writers own disjoint keys so they can check exact results while sharing pages; scanner threads check order
continuously; everything also runs under ThreadSanitizer in CI; and 4-thread crash tests kill the process
with several operations half-done (2,000 kills, all recoveries exact).

**7. TSan reported deadlocks on your page latches. How did you handle it?**
I read the reports: TSan names a latch by frame address, frames get reused for other pages, so it saw
inverted orders across time. At any moment the order follows the tree. I suppressed lock-order reports for
page latches only, kept race detection and all other mutexes, and confirmed every test clean in its own process.

**8. Your throughput goes down with more threads. Why, and how would you fix it?**
I isolated the buffer pool: its single mutex drops from 22.6M to 2.25M accesses per second at two threads,
because contended mutexes sleep in the kernel, and a tree operation takes it about 8 times. Fix: what
Postgres does: a partitioned mapping table under shared locks, atomic pin counts, and CLOCK replacement so a
cache hit takes no exclusive lock; B-link trees to relieve hot inner pages.

**9. What can go wrong with a checkpoint in a concurrent system?**
It can capture a half-done operation, or list a transaction as running whose COMMIT lands just before the
checkpoint record, making recovery undo a committed transaction. I wait for running write operations and take
the list of running transactions inside the same log critical section that appends the checkpoint.

**10. Why does a B+ tree scan use a try-latch?**
Writers that borrow or merge may latch a node and then its left sibling. A scan moving right that waited for
the next leaf while holding the current one could deadlock with such a writer. So it tries; on failure it
releases and re-descends to the first key after the last one it returned.

## 5 teach-back questions for you
1. In your own words: what is the difference between the buffer pool mutex and a page latch, and why must a thread never wait for a page latch while holding the pool mutex?
2. An optimistic insert reaches a full leaf. What exactly happens next, and why is it safe that the optimistic attempt changed nothing?
3. Describe the bug that would appear if the tree released its latches before writing the OP_END. Which test can catch it, and why only sometimes?
4. Why does a checkpoint take the list of running transactions inside the log's critical section? Give the bad interleaving step by step.
5. Using the two benchmark tables, explain why 4 threads are slower than 1, and what single number proves the buffer pool mutex is the cause.
