# Walkthrough: `engine/tests/concurrency_test.cpp` (M3)

Multi-threaded stress tests. Run in CI under ThreadSanitizer, which reports any data race (two threads
touching the same memory, at least one writing, without synchronization) even when the result happens
to be right.

**The trick that makes them exact:** every writer thread owns its keys (`key % 4 == thread id`, or a key
range). Threads share pages, splits and merges, but each thread always knows exactly what *its* keys must
look like, so it can check them while the others are rearranging the tree.

`RunThreads(n, fn)`: start `n` `std::thread`s running `fn(thread_id)`, then `join` all.
**C++ feature: `std::thread`**: a thread starts running in its constructor; `join()` waits for it to finish.
A `std::thread` destroyed while still joinable calls `std::terminate`, so always join.

| Test | What it does | What would make it fail |
|---|---|---|
| `BufferPoolCountersUnderWriteLatches` | 64 pages each hold a counter, 32 frames (constant eviction); 4 threads increment random counters under write latches, 1 in 4 accesses only read | lost updates if the pool or the latch let two writers in, or eviction lost a dirty page; exact total = 60,000 |
| `BPlusTreeConcurrentInsertsInterleavedKeys` | 4 threads insert every 4th key (all hit the same leaves, nodes of 4 entries) | lost keys, broken splits; checks full scan 0..19,999 and integrity |
| `BPlusTreeMixedWorkloadOptimisticAndScans` | 4 writers: 50% insert, 30% remove, 20% find of their own keys, each checked against a per-thread `std::set`; 2 scanners walk the whole tree continuously, keys must be strictly increasing with correct values | any wrong Find, scan out of order, final contents != union of models; also asserts optimistic retries happened |
| `BPlusTreeMixedWorkloadPessimisticOnly` | same with `SetOptimisticWrites(false)` | exercises the pessimistic paths heavily |
| `BPlusTreeMixedWorkloadUnderEviction` | same with 160 frames and LRU-2 | latching + eviction interplay; asserts misses happened |
| `HashTableConcurrentInsertRemoveFind` | bucket size 8 (thousands of splits, > 5 doublings) | lost keys during splits; exact key count |
| `ConcurrentTransactionsCommitAndAbort` | 4 threads run 150 transactions each (25% abort) through one `Database` | rollbacks running while other threads split/merge the same pages must still restore exactly |

`std::atomic<int> writers_done`: scanners loop until all writers finished; atomics are the right tool for
a flag shared between threads (a plain `int` would be a data race, and TSan would report it).

Op counts were reduced after a first version took 14 s in Release (it would take minutes under TSan).

## M4 change
Scanner loops are `do { ... } while (writers running)`: with a plain `while`, a scanner that started after the
writers finished would scan zero times and the `scans > 0` assertion would depend on thread timing.