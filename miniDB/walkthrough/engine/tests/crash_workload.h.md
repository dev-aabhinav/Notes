# Walkthrough: `engine/tests/crash_workload.h` (M2)

Shared by `recovery_test.cpp`, `crash_recovery_test.cpp`, `tools/crash_test.cpp` and
`bench/bench_recovery.cpp`. Everything needed to crash a database for real and check the result.

## The deterministic workload
```cpp
TxnPlan PlanTxn(seed, index);        // ops (65% insert, 35% remove, keys 0..1499), 20% abort, 10% big (40 ops)
std::map<...> ExpectedAfter(seed, n); // replay plans 0..n-1 against a std::map, skipping aborted ones
void RunTxn(db, tree, seed, index);   // run plan `index` for real
```
`std::mt19937_64 rng(seed * 1000003 + index)`: transaction i's plan depends only on (seed, i). After a
crash the parent only needs **how many** transactions finished to know exactly what the tree must
contain. `ValueOf(key, index) = key * 1000 + index % 1000` makes a re-insert by a later transaction
distinguishable from an old value.

## Real crashes
```cpp
bool RunInChildAndCrash(prefix, options, fn);
```
`fork()`; the child does `Database* db = new Database(prefix, options); fn(*db); kill(getpid(), SIGKILL);`.
- The database is on the heap and **never deleted**. The first version had it as a local inside `fn`: its
  destructor (a clean checkpoint) ran before the kill, so the "crash" tests were testing a clean shutdown.
  The assertion `redo_applied > 0` failed and exposed it. Lesson: a crash test must prove it crashed.
- `std::fflush(nullptr)` before `fork`: otherwise stdout buffered in the parent is copied into the child
  and printed twice.
- The parent checks `WIFSIGNALED && WTERMSIG == SIGKILL`: a child that died of an exception (SIGABRT)
  is a test failure, not a crash.
- **C++ / POSIX: `fork()`** duplicates the process: same memory contents (copy-on-write), same open files.
  It returns 0 in the child and the child's pid in the parent. `_exit` (not `exit`) leaves without running
  destructors or flushing stdio, used where a child must not do any cleanup.

```cpp
[[noreturn]] void FlushLogAndDie(LogManager* log);
```
Used inside append observers: make the log durable (so recovery will see the records so far), then SIGKILL.

## Copies for verification
`CopyFile` fsyncs the copy. Found while measuring: without it, the copy was still dirty in the OS cache and
the first fsync recovery made (at the end of undo) paid for writing the whole copied log, so "recovery
time" grew with log size for no real reason (64 ms median instead of 1.1 ms over 1,000 kills).

## The kill loop: `RunCrashLoop(prefix, CrashLoopOptions)`
```mermaid
sequenceDiagram
    participant P as parent
    participant C as child
    participant S as shared memory
    P->>P: create the tree cleanly (header page known)
    loop iterations
        P->>C: fork (start at transaction `start`)
        C->>C: open (= recovery), run txns, checkpoint every 15
        C->>S: completed = i + 1 after each, durable_end after each fsync
        P->>C: sleep random 0..25 ms, SIGKILL
        opt power loss
            P->>P: cut the log at random in [durable_end, file size]
        end
        P->>P: copy files, recover the copy, CheckIntegrity, contents == Expected(completed) or (completed + 1)?
        P->>P: next start = whichever matched
    end
```
- **Shared memory:** `mmap(MAP_SHARED | MAP_ANONYMOUS)` before `fork` gives memory both processes see.
  `std::atomic<uint64_t>` (lock-free) is safe to use across processes this way. **C++ feature: placement
  new** (`new (shared) SharedProgress{}`) constructs an object in memory we already own.
- **Why "completed or completed + 1":** the child publishes `completed` only after `Commit` returns. If the
  kill lands after the COMMIT record became durable but before the publish, the transaction is committed
  but not acknowledged. Both outcomes are correct; anything else is a bug.
- **Why verify on a copy:** the original keeps its crashed state, so the *next child* runs recovery on it
  and can itself be killed during recovery.
- **Power loss:** bytes before `durable_end` were fsynced and survive; any prefix of the rest may survive.
  Cutting at a random point in between models that and often lands mid-record (a torn tail).
- `CRASH_DEBUG` environment variable: prints per-phase recovery timings every 50 iterations (how the copy
  fsync artifact was found).

## M3 changes
- **Several workload threads:** `CrashLoopOptions::threads`. Thread t uses keys `[t * 1500, (t+1) * 1500)`
  and seed `seed + t * 7919` (thread 0 keeps the old seed). Threads share the tree, its pages, splits and
  merges, but not keys (no isolation until M4). `SharedProgress::completed[t]` per thread; the parent checks
  each thread's key range separately (each may have its own unacknowledged commit).
- **`ensure_progress`:** on every other iteration the parent waits (up to 10 s) until some thread finished
  a transaction before the random delay. Why: under TSan everything is 5-15x slower, children were killed
  before doing anything, and the "made progress" assertion failed. That was a test design flaw (its
  outcome depended on machine speed), so it was removed at the root instead of raising timeouts.
- **Better failure message:** a child that did not die by SIGKILL is reported with its signal or exit code
  ("killed by signal 6" = SIGABRT, usually an uncaught exception such as `BufferPoolFullError`).
  If the child dies while the parent waits for progress, its real status is kept (an early version of this
  change threw it away and would have reported "exited with code 0").
## M5
`DescribeMismatch`: when contents match neither `done` nor `done + 1` transactions, say which count
(if any, within 3) they DO match, the key counts, the first differing key, the plan of the next
transaction and what recovery did; and copy the crashed files aside (`<prefix>_failed.*`). Those
copies replayed the undo-order bug deterministically and led straight to its fix.

## M9 changes: `SimulatePowerLoss` (line 163)
The power-loss simulation used to treat the durable end (an LSN) as a file size. Since truncation, LSN != offset.
The helper now works in LSNs (`LogManager::EndLsnOf`) and converts only for the cut (`FileOffsetOf`). It also
**refuses** a durable end past the file's end instead of "cutting" there: `truncate(2)` beyond the end *extends* a
file with zeros, which is how the old code had silently hidden a real race (see `log_manager.cpp.md`, M9,
`TruncateTo`). The first runs with the strict check failed 3 times in 8; with the race fixed, 8 in 8 passed.
Used by the tree crash loop here and by the bank and table crash tests.
