# Walkthrough: `engine/src/page_guard.cpp` (M2)

New in M2: the parts of `PageGuard` that log. Read `page_guard.h.md` first.

## The idea in one picture

```mermaid
sequenceDiagram
    participant Code as B+ tree
    participant G as PageGuard
    participant L as LogManager
    Code->>G: BeginWrite(txn)
    G->>G: snapshot = copy of the 4 KB page
    Code->>G: change bytes (structs, std::copy, ...)
    Code->>G: (scope ends) Release()
    G->>G: find first and last byte that differ (skipping the page LSN)
    G->>L: Append PAGE_WRITE(offset, before = snapshot range, after = page range)
    G->>G: page_lsn = returned LSN, dirty = true
    G->>G: UnpinPage
```
The index code never builds log records itself: it declares intent, edits, and the guard logs the
difference. A change made without `BeginWrite` is refused (`MarkDirty` throws under logging).

## BeginWrite (line 11)
```cpp
if (writing_) return;                                  // keep the ORIGINAL snapshot
if (log manager) {
    if (txn == nullptr) throw std::logic_error(...);
    snapshot_ = std::make_unique<char[]>(kPageSize);
    std::memcpy(snapshot_.get(), page_->GetData(), kPageSize);
}
writing_ = true; txn_ = txn;
```
- **Idempotent:** a second call must not re-snapshot, or changes made between the two calls would vanish
  from the log (the diff would only cover changes after the second snapshot). Test-relevant in
  `FixLeafUnderflow`, which calls `parent.BeginWrite` on a guard its caller may already have declared.
- **C++ feature: `std::make_unique<char[]>(n)`** allocates an array owned by a `unique_ptr<char[]>`, which
  calls `delete[]` (not `delete`) when destroyed. Using `unique_ptr<char>` for an array would call the
  wrong delete: undefined behaviour.
- 4 KB copy per written page: a few hundred nanoseconds, only on writes, and only when logging is on.

## MarkDirty (line 30)
Under a log manager, without `BeginWrite`: throw. This turns "forgot to log a change" from silent data loss
after a crash into an immediate, loud error in tests. Without a log manager it behaves as in M1.

## LogChanges (line 38)
```cpp
first = kPageHeaderSize; while (first < kPageSize && now[first] == old[first]) ++first;
if (first == kPageSize) return false;                  // nothing changed
last = kPageSize - 1;   while (now[last] == old[last]) --last;
record: kPageWrite, page id, offset = first, before = old[first..last], after = now[first..last]
lsn = Append(record, txn_); SetPageLsn(page, lsn); return true;
```
- One contiguous range covering all changes. Two changes far apart (e.g. a key at the start and a value
  at the end of the arrays) produce one big range, including unchanged bytes in between. That plus the
  shifting of sorted arrays is why a random insert costs about **7.2 KB of log** (measured; ADR 0017).
- The page LSN bytes (0-7) are excluded from the diff: they are about to be overwritten with the new LSN,
  and they are not "data".
- `while (now[last] == old[last])` cannot run past `first`, because at least byte `first` differs.

## Release (line 71)
```cpp
if (page_ == nullptr) return;
if (writing_) { if (snapshot_) { if (LogChanges()) dirty_ = true; } else dirty_ = true; }
bpm_->UnpinPage(page_->GetPageId(), dirty_);
reset all fields, snapshot_.reset();
```
- With logging, the page is dirty **only if bytes changed**: declaring a write and then not writing (e.g.
  a sibling that could not lend a key) costs nothing.
- Logging happens **before** unpinning: while pinned, the page cannot be evicted, so its new bytes never
  reach disk before their log record exists (and the WAL rule then ensures the record is durable first).
- If `Append` throws (log file unwritable), the exception leaves a noexcept destructor and the process
  terminates. Deliberate: see the comment in `page_guard.h` (Postgres also PANICs on WAL write failure).

## M3 changes
- `LogPending()` (line 33): if something changed since the snapshot, append the record now, mark dirty and
  re-snapshot. Called by the B+ tree for every changed page at the end of an operation, **before** the
  OP_END and before any latch is released.
- `RestoreSnapshot()` (line 42): copy the snapshot back. Used when an operation throws half-way.
- `Release()` (line 90): after logging, `RUnlatch()` or `WUnlatch()` according to the mode, then unpin.
- `BeginWrite()` (line 11) refuses a read-latched guard.