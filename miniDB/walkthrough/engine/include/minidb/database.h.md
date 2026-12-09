# Walkthrough: `engine/include/minidb/database.h` (M2)

## What it is for
The front door of the storage engine. One `Database` object = three files with a common prefix, plus the
disk manager, log manager, buffer pool and transaction manager wired together. **Opening runs recovery.**

```
<prefix>.db      data pages
<prefix>.wal     write-ahead log
<prefix>.master  LSN of the last complete checkpoint (24 bytes, replaced atomically)
```

## Options
```cpp
struct DatabaseOptions {
    std::size_t pool_frames = 1024;                      // 4 MB
    ReplacementPolicy policy = ReplacementPolicy::kLRU2; // scan-resistant by default
    bool fsync = true;                                   // false: benchmarks only
    std::function<void(lsn_t)> durable_observer;         // tests
    LogManager::AppendObserver append_observer;          // tests
};
```
The observers are installed on the log manager **before** recovery runs, so tests can observe and even
crash recovery itself.

## Members and why their ORDER matters
```cpp
std::unique_ptr<DiskManager> disk_;
std::unique_ptr<LogManager> log_;
std::unique_ptr<BufferPoolManager> bpm_;
std::unique_ptr<TransactionManager> txns_;
RecoveryStats recovery_;
```
**C++ rule: members are destroyed in reverse declaration order.** On shutdown the buffer pool flushes its
dirty pages, and every page write first calls the log manager (WAL rule) and then the disk manager. So the
buffer pool must die **before** both: declared after them. Swap `log_` and `bpm_` and the pool's
destructor would call into a destroyed log manager (use-after-free, which ASan would report).

## API
`Begin/Commit/Abort` forward to the transaction manager. `Checkpoint()` (see `.cpp.md`).
`Bpm()/Log()/Disk()/Txns()` give the layers above access. `LastRecovery()` returns what the opening
recovery did. `ReadMasterRecord/WriteMasterRecord` are `static` (they do not need an open database) and
public for tests and tools.

## M4 changes
- `DatabaseOptions::deadlock_detection_interval` (default 20 ms; 0 = no detector thread).
- `Begin(IsolationLevel)`, `Locks()`.
- Member order: `locks_` is declared before `txns_`, so it is destroyed after it (the transaction manager
  points to the lock manager).
## M5
`Catalog()` returns the catalog (page 0 + system tables). `catalog_` is declared after `txns_`, so it
is destroyed first (its heaps and trees use the buffer pool and the transaction manager).

## M6
`Stats()`: the planner's `sql::StatsManager`, shared by all sessions (declared after `catalog_`).

## M7 changes
`EventLog events_` is declared **first** among the members (line 93). Members are destroyed in reverse
order, so the event log is destroyed last, after every component that holds a pointer to it.
`Events()` gives the server access.

## M9 changes
`DatabaseOptions::truncate_log` (default true; off for tests that need the whole history) and
`restart_observer` (tests kill the process at each step of a truncation). `truncate_log_` keeps the option.
