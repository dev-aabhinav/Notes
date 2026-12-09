# Walkthrough: `engine/include/minidb/page.h`

## What it is for

**Analogy.** A spot on the reading desk has a label: *which* box is here, *how many* librarians are
currently reading it, and *whether someone wrote in it* since it came up from the basement. The box's
contents (4 KB) are on the desk; the label is this class.

**Technically.** `Page` is the metadata for one buffer-pool **frame**: page id, pin count, dirty flag,
and a pointer to the frame's 4096 bytes. It does not own the bytes; the buffer pool owns one big slab
and points each `Page` at its slice.

```mermaid
flowchart LR
    subgraph BufferPoolManager
      M["memory_ slab: frame0 | frame1 | frame2 | ... (each 4096 B)"]
      P0["pages_[0]: data_, page_id_, pin_count_, is_dirty_"] --> M
      P1["pages_[1]"] --> M
    end
```

## Line by line

```cpp
class Page {
public:
    char* GetData() { return data_; }
    const char* GetData() const { return data_; }
```
**C++ feature: const overloading.** Two versions of the same function. If you hold a `const Page&`
you get the second one, which returns `const char*`, so you cannot modify the bytes through a
read-only reference. The trailing `const` means "this method does not modify the object".

`char*` because a page is raw bytes; higher layers reinterpret those bytes as node structs
(see `page_guard.h`).

```cpp
    page_id_t GetPageId() const { return page_id_; }
    int GetPinCount() const { return pin_count_; }
    bool IsDirty() const { return is_dirty_; }
```
Read-only getters. There are **no setters**, on purpose:

```cpp
private:
    friend class BufferPoolManager;
```
**C++ feature: `friend`.** Grants one other class access to the private members. Only the buffer pool
may change page id, pin count and dirty flag. If the B+ tree could set `pin_count_` directly, one bug
could make a page unevictable forever, or evictable while in use. `friend` keeps that power in one place.
(Trade-off: friend is coarse: the pool can touch everything. Acceptable for two tightly coupled classes.)

```cpp
    char* data_ = nullptr;                 // points into the pool's memory slab
    page_id_t page_id_ = kInvalidPageId;   // which disk page is in this frame
    int pin_count_ = 0;                    // how many users are using it now
    bool is_dirty_ = false;                // modified since read from disk?
};
```
**C++ feature: default member initializers** (`= nullptr`, `= 0`). Every `Page` starts in a known
state without writing a constructor. Without them, `pin_count_` in a freshly created `Page` would be
garbage (uninitialised memory), and the pool could think a frame is in use.

- **pin count**: number of current users. Pinned (> 0) means "must not be evicted": someone holds a
  pointer into these bytes, and replacing the bytes underneath them would corrupt their work.
- **dirty**: the in-memory copy differs from disk. Before the frame is reused, a dirty page must be
  written back, or the change is lost. A clean page can just be dropped.

## What would break if...
- `friend` were removed: the pool would not compile (it sets these fields).
- `is_dirty_` defaulted to `true`: every eviction would write, even unchanged pages (correct but slow).
- `pin_count_` were not initialised: undefined behaviour; ASan/UBSan would not necessarily catch it,
  which is why the default initialiser matters.

## Tests
Covered through `buffer_pool_manager_test.cpp` (`NewPageIsPinnedDirtyAndZeroed`,
`PinCountTracksMultipleUsers`, `DirtyFlagIsNotClearedByALaterCleanUnpin`).

## M3 changes: a latch per frame
```cpp
void RLatch() / RUnlatch() / TryRLatch() / WLatch() / WUnlatch();
std::shared_mutex latch_;
```
- **C++ feature: `std::shared_mutex`** (C++17): `lock_shared()` can be held by many threads at once;
  `lock()` by one thread and only when nobody holds it shared. `try_lock_shared()` returns false instead of
  waiting.
- It protects the page's **bytes**. The metadata (`page_id_`, `pin_count_`, `is_dirty_`) is still protected
  by the buffer pool's mutex.
- Rules: pin, then latch; unlatch, then unpin. So a latched page is always pinned and can never be evicted
  while someone reads or writes it.
- `std::shared_mutex` cannot be copied or moved, so neither can `Page`. Fine: `std::vector<Page>(n)`
  constructs pages in place and the vector never grows.

## M4 note
Unchanged. Page latches (physical, microseconds) and transaction locks (logical, whole transactions) are
different mechanisms; see `lock_manager.h.md`.