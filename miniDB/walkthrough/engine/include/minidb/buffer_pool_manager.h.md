# Walkthrough: `engine/include/minidb/buffer_pool_manager.h`

## What it is for

**Analogy.** The reading desk. It has a fixed number of spots (frames). Librarians ask the desk for a
box by shelf number; if it is already on the desk, they get it immediately (**hit**). If not (**miss**),
the desk finds a free spot, or sends an unused box back to the basement (writing it back first if
someone wrote in it), and has the porter bring the wanted box up. While a librarian holds a box it is
**pinned** and cannot be sent down.

**Technically.** A fixed-size cache of disk pages in memory, sitting between the indexes and the
`DiskManager`. Every page access in the engine goes through `FetchPage`/`NewPage` and must be matched
by exactly one `UnpinPage`.

```mermaid
flowchart LR
    subgraph BPM [BufferPoolManager]
      PT["page_table_: page id -> frame id"]
      FL["free_list_: never-used frames"]
      RP["replacer_: unpinned frames (LRU or LRU-2)"]
      MEM["memory_: pool_size x 4096 bytes"]
      PG["pages_[f]: metadata of frame f"]
    end
    Tree[B+ tree / hash] -->|Fetch/New/Unpin| BPM
    BPM -->|Read/Write/Allocate| DM[DiskManager]
```

Frame states:
```mermaid
stateDiagram-v2
    [*] --> Free: constructor
    Free --> Pinned: FetchPage miss / NewPage
    Pinned --> Pinned: FetchPage hit (pin++), UnpinPage (pin-- > 0)
    Pinned --> Evictable: UnpinPage (pin reaches 0)
    Evictable --> Pinned: FetchPage hit
    Evictable --> Pinned: chosen as victim, reused for another page
    Evictable --> Free: DeletePage
```

## Line by line

```cpp
class BufferPoolFullError : public std::runtime_error {
public:
    using std::runtime_error::runtime_error;
};
```
- A dedicated exception type so callers can `catch (BufferPoolFullError&)` specifically.
- **C++ feature: inheriting constructors** (`using Base::Base;`): reuse `runtime_error`'s constructor
  that takes a message, without writing one.
- **Why throw instead of waiting** for a frame to be unpinned? Single-threaded: nobody else can unpin,
  so waiting would hang forever. In M3 (multi-threaded) waiting becomes a real option; failing fast
  stays simpler and is what the tests expect.

```cpp
enum class ReplacementPolicy { kLRU, kLRU2 };
```
**C++ feature: scoped enum (`enum class`).** Values must be written `ReplacementPolicy::kLRU`, and they
do not silently convert to `int`. Safer than a plain C `enum`.

```cpp
    BufferPoolManager(std::size_t pool_size, DiskManager* disk_manager,
                      ReplacementPolicy policy = ReplacementPolicy::kLRU);
```
`DiskManager*` is a **non-owning raw pointer**: the pool uses the disk manager but does not own or
delete it. The caller must keep the disk manager alive longer than the pool (in tests, declared first,
so destroyed last: C++ destroys local objects in reverse order of declaration).

```cpp
    ~BufferPoolManager();   // writes back all dirty pages
    BufferPoolManager(const BufferPoolManager&) = delete;
    BufferPoolManager& operator=(const BufferPoolManager&) = delete;
```
Copying a pool would duplicate frames: two caches for the same file that disagree. Forbidden.

```cpp
    Page* FetchPage(page_id_t page_id);
    Page* NewPage(page_id_t* page_id);
    bool UnpinPage(page_id_t page_id, bool is_dirty);
    bool FlushPage(page_id_t page_id);
    void FlushAllPages();
    bool DeletePage(page_id_t page_id);
```
- `NewPage` returns the new page id through an **out-parameter** (`page_id_t*`) because the return value
  is already the `Page*`. (A `std::pair` or struct would also work.)
- Return `bool` for "expected" failures (unpinning something not pinned); throw for exceptional ones
  (pool full, I/O error).
- **The contract** "every Fetch/New must be matched by exactly one Unpin" is easy to break by hand,
  which is why `PageGuard` exists.

```cpp
    std::size_t PoolSize() const { return pages_.size(); }
    std::uint64_t Hits() const { return hits_; }
    std::uint64_t Misses() const { return misses_; }
```
Hit rate = hits / (hits + misses). The dashboard's buffer-pool tab (M8) shows exactly these.

```cpp
private:
    frame_id_t GetFreeFrame();
    DiskManager* disk_manager_;
    std::vector<char> memory_;   // pool_size * kPageSize bytes, one slab
    std::vector<Page> pages_;    // metadata, pages_[f] describes frame f
    std::unordered_map<page_id_t, frame_id_t> page_table_;
    std::vector<frame_id_t> free_list_;
    std::unique_ptr<Replacer> replacer_;
    std::uint64_t hits_ = 0;
    std::uint64_t misses_ = 0;
```
- **One slab** for all frames: one allocation, contiguous, freed automatically by the vector's
  destructor. Each `Page` points at its slice.
- **`page_table_`** (hash map) answers "is page X in memory, and where?" in O(1) average.
- **C++ feature: `std::unique_ptr<T>`**: a smart pointer that *owns* the object and deletes it when the
  pointer is destroyed. Exactly one owner (it cannot be copied, only moved). Combined with the virtual
  destructor in `Replacer`, this is the safe way to hold "some replacer, decided at runtime".

"**Not thread-safe**": every member above would race under concurrent calls. M3 adds a mutex.

## M2 changes: the WAL rule

- Constructor gains `LogManager* log_manager = nullptr`. `nullptr` = M1 behaviour (no logging), still used
  by the index tests and the hash table.
- `GetLogManager()`, `GetDiskManager()`: used by `PageGuard` (to log) and by recovery's undo (to make sure
  a page id exists).
- `WalForcedFlushes()`: how often writing a dirty page had to force the log first. A dashboard metric.
- Private `WriteBack(const Page&)`: the **only** place dirty pages are written; it enforces the WAL rule.
- The state diagram above is unchanged; what changed is *what happens before a dirty page's bytes reach
  the disk*.

## M3 changes: thread safety
- `std::mutex latch_` protects page table, free list, replacer and every frame's metadata. Every public
  method takes it with `std::lock_guard` (**C++ feature: RAII lock**: locked in the constructor, unlocked in
  the destructor, so also on exceptions).
- It is held **during disk I/O** on a miss and a dirty eviction: simple, but every thread waits for one
  thread's disk read. And it is taken twice per page access (fetch, unpin): measured to be the scaling
  bottleneck (22.6M -> 2.25M accesses/s from 1 to 2 threads, ADR 0021).
- `hits_`, `misses_`, `wal_forced_flushes_` are `std::atomic<std::uint64_t>`: monitoring code may read
  them while other threads update them. **C++ feature: `std::atomic`**: reads and writes are indivisible
  and visible to other threads without a lock; `++` is an atomic read-modify-write.
- `CheckpointLatch()`: a `std::shared_mutex` the B+ tree holds shared during each write operation and
  `Database::Checkpoint` holds exclusively.
- `FlushPage`/`FlushAllPages` read page bytes without page latches: precondition "no writer running",
  which the checkpoint latch guarantees.
- `BufferPoolFullError` comment: still fail-fast. With threads, waiting for a frame could deadlock (threads
  holding pins while waiting for each other's).
## M7 changes: counters, events, `Snapshot`
- `Evictions()`, `PagesWritten()`: atomic counters for `/api/metrics`.
- `SetEventLog` / `Events()`: a plain pointer, `nullptr` by default (unit tests and benchmarks publish
  nothing). `Database` sets it once in its constructor, before any other thread can use the pool, so
  reading it later without a lock is safe: starting a thread "happens after" everything its creator did.
  The B+ tree reaches the event log through the pool (`bpm_->Events()`), so no tree constructor changed.
- `FrameInfo` + `Snapshot()`: one row per frame for the dashboard's buffer pool view.
  `kPageTypeBusy = -1` marks a page that was being written at that instant (see the `.cpp` walkthrough).
