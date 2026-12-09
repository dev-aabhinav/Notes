# Walkthrough: `engine/include/minidb/log_manager.h` (M2)

## What it is for

**Analogy.** The register, plus a clerk with a notepad. The clerk jots new lines on the notepad (fast:
the memory buffer). Copying the notepad into the bound register is slower, and *making sure the ink is
dry* (fsync) is the slowest of all. The clerk only waits for the ink to dry when it matters: when someone
commits, or when the reading desk wants to send a box back to the basement whose changes are still only
on the notepad (the WAL rule).

**Technically.** The append-only log file. A record's **LSN is its byte offset** in the file, so LSNs grow
with every append, and "durable up to LSN x" is a statement about file length.

```
file:  [16-byte header][record @16][record @88][record @1260] ...
                                   ^ durable_end   ^ written_end   ^ next_lsn
          fsynced (survives power loss) | written to the OS only | still in the 1 MiB buffer
```
Invariant: `durable_end <= written_end <= next_lsn`.

## API, line by line

```cpp
explicit LogManager(const std::string& path);
~LogManager();   // FlushAll (write + fsync), errors swallowed
```
Opening an existing log does **not** validate it: recovery scans it and calls `TruncateTo`.

```cpp
lsn_t Append(LogRecord& record, Transaction* txn);
```
Assigns the next LSN, links the record into the transaction's chain (`record.prev_lsn = txn->prev_lsn;
txn->prev_lsn = lsn`), serializes it into the buffer. No I/O unless the buffer is nearly full.

```cpp
void FlushUntil(lsn_t lsn);   // make every record with LSN <= lsn durable
void FlushAll();
```
The only two ways data becomes durable. `FlushUntil` returns immediately if `lsn < durable_end`, so calling
it often is cheap; the WAL rule calls it before every dirty page write.

```cpp
std::optional<LogRecord> ReadRecord(lsn_t lsn);
```
Random access by LSN, from the buffer or the file. Rollback and recovery follow `prev_lsn`/`undo_next`
chains with it.

```cpp
void TruncateTo(lsn_t end);   // recovery: cut off a torn tail
```

```cpp
void SetFsyncEnabled(bool);                           // benchmarks only: commits NOT durable
void SetDurableObserver(std::function<void(lsn_t)>);  // tests: publish durable_end after each fsync
using AppendObserver = std::function<void(LogManager&, const LogRecord&)>;
void SetAppendObserver(AppendObserver);               // tests: kill at an exact record
```
**C++ feature: `std::function<Signature>`**: holds *any* callable (lambda, function pointer, functor) with
that signature. Slightly slower than a template parameter (an indirect call, maybe an allocation), fine
for hooks. The append observer receives the `LogManager&` itself so a test can flush the log before
killing the process, even while the log manager is being constructed inside `Database`.

```cpp
std::uint64_t NumRecords() const; NumFsyncs() const; BytesAppended() const;
static constexpr std::size_t kLogFileHeaderSize = 16;
static constexpr std::size_t kBufferSize = 1 << 20;
```
**C++ feature: `static constexpr` data member**: a class-level constant (C++17 makes it implicitly inline,
so no separate definition in a .cpp is needed).
1 MiB of buffer comfortably exceeds the largest record (~8.2 KB): a record always fits after a flush.

## Not thread-safe
M3 adds a mutex and, later, **group commit** (many transactions' commits share one fsync), which is the
standard way to make commit throughput scale.

## M3 changes: thread safety
- `std::mutex mu_` around appends, flushes, reads and truncation. It is held **during the fsync** in
  `FlushUntil`: while one commit waits for the disk, every other thread's append waits too. Group commit is
  the known next step.
- `next_lsn_`, `durable_end_` and the counters are atomics, so `NextLsn()`/`DurableEnd()` are cheap reads
  without the lock (the buffer pool checks `DurableEnd` often).
- `AppendCheckpoint(fill)`: runs `fill(record)` and appends the record inside ONE critical section (see
  `log_manager.cpp.md`).
## M5
`SetDurableObserver` now calls the observer at once with the current durable end, because the
constructor makes the whole existing file durable (next section of `log_manager.cpp.md`).

## M7 changes
- `RecentLsns()`: the LSNs of the last 64 records appended, oldest first, for `/api/wal`. The API then
  calls `ReadRecord` for each to describe it.
- `SetEventLog`: publishes `log_flush` (the new durable end) after every flush.
- `mu_` became `mutable`: `RecentLsns` is a const reader but must lock.
- `recent_` is a 64-entry ring (`recent_next_ % 64`), the same trick as the event log, under `mu_`.
