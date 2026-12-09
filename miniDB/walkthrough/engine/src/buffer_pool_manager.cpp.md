# Walkthrough: `engine/src/buffer_pool_manager.cpp`

Read `buffer_pool_manager.h.md` first. The full sequence diagram of `FetchPage` is in
`miniDB/docs/ARCHITECTURE.md` section 4.1.

## Constructor (line 10)
```cpp
    : disk_manager_(disk_manager), memory_(pool_size * kPageSize), pages_(pool_size) {
    if (policy == ReplacementPolicy::kLRU2) replacer_ = std::make_unique<LRUKReplacer>(pool_size, 2);
    else replacer_ = std::make_unique<LRUReplacer>(pool_size);
    if (pool_size == 0) throw std::invalid_argument("pool size must be > 0");
```
- `memory_(n)` value-initialises `n` chars to zero.
- **C++ feature: `std::make_unique<T>(args)`** creates a `T` on the heap and returns a `unique_ptr<T>`;
  it converts to `unique_ptr<Replacer>` because `LRUReplacer` derives from `Replacer`.
- Small oddity: the replacer is built before the `pool_size == 0` check. Harmless (a 0-frame replacer
  is valid and is destroyed when the exception propagates, because fully-constructed members are
  destroyed even if the constructor body throws), but checking first would read better.

```cpp
    page_table_.reserve(pool_size);
    free_list_.reserve(pool_size);
    for (std::size_t f = 0; f < pool_size; ++f) pages_[f].data_ = memory_.data() + f * kPageSize;
    for (std::size_t f = pool_size; f-- > 0;) free_list_.push_back(static_cast<frame_id_t>(f));
```
- `reserve` avoids rehash/regrowth pauses later.
- Frame `f`'s data starts at byte `f * 4096` of the slab.
- `for (f = pool_size; f-- > 0;)` counts **down** from `pool_size - 1` to 0 (the `f-- > 0` test
  happens before the body, so it also works for unsigned `size_t` without wrapping). The free list is
  used as a stack (`back()`/`pop_back()`), so pushing in reverse hands out frame 0 first. Purely for
  predictability in tests and the dashboard.

## Destructor (line 41)
```cpp
    try { FlushAllPages(); } catch (...) {}
```
**C++ feature: destructors are `noexcept`.** If an exception escapes a destructor, the program calls
`std::terminate` and dies. So we catch everything (`catch (...)`) and drop it. Callers that care about
I/O errors call `FlushAllPages()` themselves first. **This destructor flush is the only reason data
survives a clean shutdown today**; after M2 durability will come from the WAL instead.

## GetFreeFrame (line 51): where eviction happens
```cpp
    if (!free_list_.empty()) { f = free_list_.back(); free_list_.pop_back(); return f; }  // 1
    std::optional<frame_id_t> victim = replacer_->Victim();                               // 2
    if (!victim) throw BufferPoolFullError(...);
    frame_id_t f = *victim;
    Page& old = pages_[f];
    if (old.is_dirty_) disk_manager_->WritePage(old.page_id_, old.data_);                 // 3
    page_table_.erase(old.page_id_);                                                      // 4
    old.page_id_ = kInvalidPageId; old.pin_count_ = 0; old.is_dirty_ = false;             // 5
    return f;
```
1. Never-used frames first: no eviction cost while the pool is warming up.
2. Ask the policy. `*victim` reads the value out of the `optional` (only after checking it has one).
3. **Write-back of a dirty victim.** Its changes exist only in memory. **Remove this line** and every
   change to an evicted page is silently lost (test `DirtyVictimIsWrittenBackAndReadAgain` fails).
   **M2 adds the WAL rule here:** before writing a dirty page, the log must be flushed up to that page's
   LSN; otherwise a crash could leave a change on disk with no log record to undo it.
4. The old page is no longer in memory. **Forget this** and a later `FetchPage(old id)` would "hit" a
   frame that now holds a different page: wrong data returned with no error. One of the nastiest bugs
   a buffer pool can have.
5. Reset metadata. **C++ feature: reference (`Page& old`)**: an alias to the element inside `pages_`, not
   a copy; writing `old.pin_count_ = 0` changes the real frame.

## FetchPage (line 84)
**Hit:**
```cpp
    ++hits_;
    Page& page = pages_[found->second];
    ++page.pin_count_;
    replacer_->RecordAccess(found->second);
    replacer_->Pin(found->second);
    return &page;
```
`Pin` matters even on a hit: the page may be sitting in the replacer as evictable (pin count was 0).
**Without `Pin`**, it stays a candidate while someone uses it, and the next `NewPage` could evict it
under their feet. Test `HitOnEvictablePageMakesItUnevictable` guards exactly this.

**Miss:**
```cpp
    ++misses_;
    frame_id_t f = GetFreeFrame();
    Page& page = pages_[f];
    try { disk_manager_->ReadPage(page_id, page.data_); }
    catch (...) { free_list_.push_back(f); throw; }
    page.page_id_ = page_id; page.pin_count_ = 1; page.is_dirty_ = false;
    page_table_[page_id] = f;
    replacer_->RecordAccess(f);
    return &page;
```
- If `ReadPage` throws (bad page id), the frame is returned to the free list and the exception is
  re-thrown (`throw;` with no argument re-throws the current exception). Without this, the frame would
  be lost forever: not in the free list, not in the page table, not in the replacer.
- No `Pin` call needed: the frame came from the free list or was just removed from the replacer by
  `Victim()`, so it is not a candidate.

## NewPage (line 123)
```cpp
    frame_id_t f = GetFreeFrame();          // FIRST
    *page_id = disk_manager_->AllocatePage();
    std::memset(page.data_, 0, kPageSize);
    page.is_dirty_ = true;                  // must reach disk even if the caller never writes
```
- **Frame first, then page id.** If the pool is full, we throw before allocating, so no page id is
  wasted (test `AllPinnedFailsFastWithoutLeakingPageIds` checks `NumPages()` stays 2).
- Zeroing: the frame still holds the previous page's bytes. A new page must not leak them (a fresh
  B+ tree node must read as `kInvalid` type, size 0).
- **Dirty from birth:** `AllocatePage` does not extend the file. If a new page were evicted clean and
  never written, the file would never grow to include it, and the next `FetchPage` of that id after a
  restart would throw "invalid page id".

## UnpinPage (line 144)
```cpp
    if (page.pin_count_ <= 0) return false;   // unpin without fetch: caller bug
    page.is_dirty_ = page.is_dirty_ || is_dirty;
    --page.pin_count_;
    if (page.pin_count_ == 0) replacer_->Unpin(found->second);
```
**The OR is critical.** Two users hold the page; A modifies it and unpins with `true`, B only read it
and unpins with `false`. With `=` instead of `||`, B's unpin would clear the dirty flag and A's change
would be dropped at eviction. Test `DirtyFlagIsNotClearedByALaterCleanUnpin`.

## FlushPage (line 171) / FlushAllPages (line 187)
`FlushPage` writes unconditionally (even if clean) and clears dirty. `FlushAllPages` writes only dirty
pages:
```cpp
for (auto& [pid, f] : page_table_) { ... }
```
**C++ feature: structured bindings** (C++17): unpacks each `std::pair<const page_id_t, frame_id_t>`
from the map into two named variables.

Neither checks the pin count: flushing a pinned page is fine (it just writes the current bytes).
After M3, a concurrent writer could be changing those bytes mid-write, so flushing will need the page's latch.

## DeletePage (line 199)
- Not in memory: return `true` (nothing to do; the disk page id is never reused).
- Pinned: return `false` (someone is using it).
- Otherwise: `replacer_->Forget(f)`, erase from the page table, reset metadata **including
  `is_dirty_ = false`** (we are throwing the contents away; writing them back would be wasted I/O),
  and return the frame to the free list. Test `DeletePageOnlyWhenUnpinned` checks no write happens.

## What this class does NOT do yet (by design, later milestones)
| Missing | Milestone |
|---|---|
| WAL rule before writing a dirty page; page LSNs | M2 |
| Mutex / latches; waiting instead of throwing when full | M3 |
| Reusing freed disk pages | not planned (documented limitation) |
| Events for the dashboard (hit/miss/evict stream) | M7 |

## Tests (`buffer_pool_manager_test.cpp`)
| Test | Edge case / bug it would catch |
|---|---|
| `NewPageIsPinnedDirtyAndZeroed` | NewPage contract |
| `HitDoesNotTouchDisk` | hits counted, no ReadPage |
| `DirtyVictimIsWrittenBackAndReadAgain` | write-back on eviction (2-frame pool, 3 pages) |
| `CleanVictimIsNotWrittenBack` | no wasted writes (exactly 2 writes) |
| `PinnedPageIsNeverEvicted` | victim selection skips pinned |
| `HitOnEvictablePageMakesItUnevictable` | the `Pin` on the hit path |
| `AllPinnedFailsFastWithoutLeakingPageIds` | frame-before-id ordering |
| `FetchFailsFastWhenAllPinned` | miss path when full |
| `PinCountTracksMultipleUsers` | pin count > 1 |
| `DirtyFlagIsNotClearedByALaterCleanUnpin` | the OR in UnpinPage |
| `UnpinErrorsReturnFalse` | double unpin, unknown page |
| `DeletePageOnlyWhenUnpinned` | delete contract, no write-back |
| `DataSurvivesRestart` | destructor flush |
| `ContentsCorrectUnderHeavyEviction` | 200 pages through 8 frames, 50,000 random reads/writes vs a `std::map` |

## Interview angles
- "Walk me through a buffer pool miss." (Use the ARCHITECTURE 4.1 diagram.)
- "Why not just mmap the file and let the OS cache it?" The OS decides when to write pages back, so
  the database cannot enforce the WAL rule (log before data); eviction policy and I/O stalls are out of
  its control. (Pavlo et al., "Are You Sure You Want to Use MMAP in Your DBMS?", CIDR 2022.)
- "What happens if every frame is pinned?" We throw `BufferPoolFullError`; a multi-threaded engine could
  wait for an unpin instead.

## M2 changes: `WriteBack` (line 54) enforces the WAL rule

```cpp
void BufferPoolManager::WriteBack(const Page& page) {
    if (log_manager_ != nullptr) {
        lsn_t page_lsn = GetPageLsn(page.data_);
        if (page_lsn != kInvalidLsn && page_lsn >= log_manager_->DurableEnd()) ++wal_forced_flushes_;
        log_manager_->FlushUntil(page_lsn);
    }
    disk_manager_->WritePage(page.page_id_, page.data_);
}
```
All three write paths now go through it: eviction of a dirty victim (`GetFreeFrame`), `FlushPage`, and
`FlushAllPages`. (The note in the GetFreeFrame section above, "M2 adds the WAL rule here", is now done.)

**What breaks without it** (verified by mutation testing): a dirty page with an uncommitted change can
reach the data file while its log record is still only in memory. Kill the process: the change is on
disk, no record describes it, recovery cannot undo it. The power-loss crash test and five deterministic
scenarios fail when this line is removed.

A page with `page_lsn == 0` (never logged, e.g. a hash table page or an M1-style test) flushes nothing.

Test: `WalTest.EvictingADirtyPageForcesTheLogFirst` (1-frame pool; evicting the dirty page moves
`DurableEnd` past its LSN and counts one forced flush).

## M3 change
Every public method begins with `std::lock_guard<std::mutex> lock(latch_);`. `GetFreeFrame` and
`WriteBack` are private and called with the lock held. Evicting a victim reads its bytes without a page
latch: safe, because a victim has pin count 0 and latches are only held while pinned.
## M7 changes
- `WriteBack` (line 69) counts and publishes `page_write`; `GetFreeFrame` (line 98) counts and publishes
  `evict` with the page and the frame. Both run under the pool mutex, so publishing must never take a
  lock that someone holding the event log mutex might wait for. It doesn't: the event log mutex is a leaf.
- **`Snapshot` (line 255).** Under the pool mutex, copy each frame's page id, pin count and dirty flag
  (all protected by that mutex). The page *type* is inside the page's bytes, which are protected by the
  **page latch**, not the pool mutex. The first version read those 4 bytes without the latch, with a
  comment saying "a stale value is fine for a display".
  **That was a bug:** in C++ an unsynchronized read of memory another thread is writing is a *data race*,
  which is undefined behaviour, not merely "a stale value". A test written while documenting M7
  (`EventLogTest.PoolSnapshotsWhileWritersRun`) made TSan report it (`LeafNode::Init` writing,
  `Snapshot` reading). The fix: `TryRLatch()` the page; if a writer holds it, report `kPageTypeBusy`.
  **Why try, not wait:** the lock order is page latch -> pool mutex. Waiting for a page latch while
  holding the pool mutex is the reverse order; a writer holding that latch and asking the pool for
  another page would deadlock with us. A try-lock never waits, so it cannot be part of a cycle.

```mermaid
sequenceDiagram
    participant W as writer thread
    participant S as Snapshot (API thread)
    W->>W: holds page 7 latch (writing)
    S->>S: holds pool mutex
    W->>S: wants pool mutex (FetchPage of a child) - waits
    Note over S: if S now WAITED for page 7's latch: deadlock
    S->>S: TryRLatch(page 7) fails -> "busy", continues
    S->>S: releases pool mutex
    W->>W: gets pool mutex, continues
```
