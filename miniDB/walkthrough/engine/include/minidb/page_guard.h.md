# Walkthrough: `engine/include/minidb/page_guard.h`

## What it is for

**Analogy.** A cloakroom ticket that returns your box automatically. You take a box from the desk and
get a ticket; when you walk away from the desk for *any* reason (finished, interrupted, tripped and
fell), the ticket hands the box back. You cannot forget.

**Technically.** An **RAII** wrapper around one pinned page: the destructor calls `UnpinPage`. It is
**move-only**: ownership of the pin can be handed over, never duplicated.

Why it exists: every `FetchPage` must be matched by exactly one `UnpinPage`. In a B+ tree with early
returns and exceptions, getting that right by hand is error-prone. A leaked pin makes a frame
unevictable forever; once all frames leak, the pool is "full" with nobody using it.

```mermaid
sequenceDiagram
    participant Code as B+ tree code
    participant G as PageGuard
    participant B as BufferPoolManager
    Code->>B: FetchPage(id)
    Code->>G: PageGuard(bpm, page)   (now owns the pin)
    Code->>G: As<LeafNode>(), MarkDirty()
    alt normal return / early return / exception
        G->>B: UnpinPage(id, dirty_)   (destructor)
    end
```

## Line by line

```cpp
class PageGuard {
public:
    PageGuard() = default;
    PageGuard(BufferPoolManager* bpm, Page* page) : bpm_(bpm), page_(page) {}
    ~PageGuard() { Release(); }
```
- Default constructor = an **empty** guard (holds nothing). Useful as "no page yet", e.g. `PageGuard prev;`
  in the test helper or the iterator's past-the-end state.
- The destructor delegates to `Release()`, so both paths share one implementation.

```cpp
    PageGuard(const PageGuard&) = delete;
    PageGuard& operator=(const PageGuard&) = delete;
```
A copy would mean two guards for one pin, and two unpins. Deleted.

```cpp
    PageGuard(PageGuard&& other) noexcept
        : bpm_(other.bpm_), page_(other.page_), dirty_(other.dirty_) {
        other.page_ = nullptr;
    }
```
**C++ feature: move constructor and rvalue references (`&&`).** "Move" means "steal the resources of
an object that is about to disappear". `PageGuard b = std::move(a);` takes `a`'s page, then empties `a`
(`page_ = nullptr`), so only `b` will unpin. `std::move` itself moves nothing: it is a cast saying "you
may steal from this".

**`noexcept`** promises the move never throws. Standard containers (e.g. `std::vector<PageGuard>`)
only move elements during reallocation if the move is `noexcept`; otherwise they would try to copy
(impossible here). It also documents the intent.

**Remove `other.page_ = nullptr;`** and both guards unpin the same page. If the guard was the only
user, the second unpin is rejected (`UnpinPage` returns false, ignored). If a *third* user also had it
pinned (pin count 2), the two unpins drop it to 0 while that user is still reading: the page becomes
evictable under their feet.

```cpp
    PageGuard& operator=(PageGuard&& other) noexcept {
        if (this != &other) {
            Release();          // unpin the page we held before taking the new one
            bpm_ = other.bpm_; page_ = other.page_; dirty_ = other.dirty_;
            other.page_ = nullptr;
        }
        return *this;
    }
```
**C++ feature: move assignment.** Used by the tree walk: `guard = FetchPageGuard(bpm, child);`.
- `Release()` first: the guard's *old* page must be unpinned, or it leaks.
- `this != &other`: self-move (`g = std::move(g)`) would otherwise release the page and then copy a
  null pointer onto itself.
- **Order of evaluation in `guard = FetchPageGuard(bpm, child)`:** the right side runs first (child
  fetched and pinned), *then* the assignment releases the parent. So for a moment both are pinned.
  This is deliberate: it is the same "grab the child before letting go of the parent" order that latch
  crabbing needs in M3.

```cpp
    void Release() {
        if (page_ != nullptr) {
            bpm_->UnpinPage(page_->GetPageId(), dirty_);
            page_ = nullptr;
            dirty_ = false;
        }
    }
```
Idempotent: calling twice unpins once (test `ReleaseTwiceUnpinsOnce`). Code can release early, e.g.
before calling a function that needs the frame, and the destructor will not double-unpin.

```cpp
    void MarkDirty() { dirty_ = true; }
```
The guard remembers "I modified this page" and passes it to `UnpinPage`. **Forgetting `MarkDirty()`
is a silent data-loss bug**: test `ForgettingMarkDirtyLosesTheChange` documents it by showing the change
disappears after eviction.

```cpp
    bool IsValid() const { return page_ != nullptr; }
    page_id_t PageId() const { return page_->GetPageId(); }
    char* Data() { return page_->GetData(); }
    const char* Data() const { return page_->GetData(); }
```
Calling `PageId()`/`Data()` on an empty guard dereferences null (crash). Callers check `IsValid()`
when a guard might be empty (the iterator does).

```cpp
    template <typename T>
    T* As() { return reinterpret_cast<T*>(page_->GetData()); }
    template <typename T>
    const T* As() const { return reinterpret_cast<const T*>(page_->GetData()); }
```
**C++ feature: member function template + `reinterpret_cast`.** `guard.As<LeafNode>()` treats the 4096
raw bytes as a `LeafNode` struct. No copying, no parsing: the struct *is* the on-disk format.

Why it is safe here (also in the code comment):
1. Node structs are **standard-layout and trivially copyable** (checked by `static_assert` in
   `b_plus_tree_page.h` / `hash_table_page.h`): plain C-like memory layout, no virtual functions,
   no hidden pointers.
2. **Alignment:** each frame starts at a multiple of 4096 inside a slab that `operator new` aligns to
   at least 16 bytes, so every `int64_t` field lands on an 8-byte boundary.
3. Strictly, the C++ object model wants `std::memcpy` or `std::launder` for this; every major compiler
   supports the pattern and real engines (Postgres in C, InnoDB) do the same.

**What would break:** add a `std::vector` member to `LeafNode` and the `static_assert` fails at compile
time, which is the point: a vector stores a heap pointer, which is meaningless after a restart.

```cpp
inline PageGuard FetchPageGuard(BufferPoolManager* bpm, page_id_t page_id) {
    return PageGuard(bpm, bpm->FetchPage(page_id));
}
inline PageGuard NewPageGuard(BufferPoolManager* bpm, page_id_t* page_id) { ... }
```
- **C++ feature: `inline` function in a header.** Without `inline`, a function *defined* in a header
  that is included by two .cpp files would be defined twice and fail to link. `inline` allows it.
- Returning a `PageGuard` by value is fine even though it is move-only: C++17 guarantees **copy
  elision** for a returned temporary (it is constructed directly in the caller's variable).
- If `FetchPage` throws, no guard is ever created, so there is nothing to unpin. Correct.

## Tests (`page_guard_test.cpp`)
Each uses a 1- or 2-frame pool so a leaked pin makes the next `NewPage` throw:
`UnpinsWhenScopeEnds`, `UnpinsWhenAnExceptionIsThrown`, `MoveTransfersOwnershipWithoutExtraUnpin`,
`MoveAssignReleasesTheOldPage`, `ReleaseTwiceUnpinsOnce`, `MarkDirtyChangeSurvivesEviction`,
`ForgettingMarkDirtyLosesTheChange`.

## Interview angle
"What is RAII and where did you use it?" The page guard: constructor takes ownership of a pin,
destructor releases it, so pins cannot leak on early returns or exceptions; it is move-only so a pin
has exactly one owner. Same idea as `std::lock_guard` for mutexes, which I will use in M3.

## M2 changes: writes are declared and logged

New members: `writing_` (BeginWrite was called), `txn_` (whose change), `snapshot_`
(`std::unique_ptr<char[]>`, the page bytes at BeginWrite). The move constructor and move assignment now
also move these three, and reset `other.writing_`, so exactly one guard owns the snapshot.

New API:
- `void BeginWrite(Transaction* txn)`: call before changing any byte. With a log manager it snapshots the
  page; without one it simply means "this page will be dirty". Idempotent.
- `void MarkDirty()`: kept for code that does not log (the hash table, M1 tests); **throws
  `std::logic_error` under a log manager**, because such a change could not be logged.
- `Release()` moved to `page_guard.cpp`: it diffs the page against the snapshot, appends one
  `PAGE_WRITE`, stamps the page LSN, then unpins. See `engine/src/page_guard.cpp.md`.

Why the destructor may now terminate the process: logging happens in `Release()`, which the destructor
calls, and destructors are `noexcept`. If the log append fails, there is no safe way to continue (a change
would exist in memory with no log record), so termination is the intended outcome.

Tests: `WalTest.BeginWriteLogsExactlyTheChangedBytes`, `UnchangedPageProducesNoRecord`,
`UnloggedWritesAreRefusedUnderWal`.

## M3 changes: latch modes
```cpp
enum class LatchMode { kNone, kRead, kWrite };
PageGuard FetchPageRead(bpm, pid);     // pin + shared latch
PageGuard FetchPageWrite(bpm, pid);    // pin + exclusive latch
PageGuard NewPageWrite(bpm, &pid);     // new page, exclusive latch
PageGuard TryFetchPageRead(bpm, pid);  // empty guard if a writer holds it (unpins again)
PageGuard FetchPageGuard / NewPageGuard // pinned, NOT latched: single-threaded code only
void LogPending();      // log the changes so far NOW, keep the latch, take a new snapshot
void RestoreSnapshot(); // put the bytes back (failed operation)
```
- `Release()` order: **log** (still latched, so the record describes only our change) -> **unlatch** ->
  **unpin**.
- The latch is taken **after** `FetchPage` returns, i.e. after the pool's mutex is released: never wait for
  a latch while holding the pool mutex (lock hierarchy, `ARCHITECTURE.md` 5.1).
- `BeginWrite` on a read-latched guard throws: you cannot write under a shared latch.
- Move operations now also carry `mode_`.