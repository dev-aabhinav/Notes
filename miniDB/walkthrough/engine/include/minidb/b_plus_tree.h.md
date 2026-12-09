# Walkthrough: `engine/include/minidb/b_plus_tree.h`

## What it is for
The public interface of the disk-backed B+ tree (unique `int64 -> int64`) and its range iterator.
Implementation: `b_plus_tree.cpp.md`. Node layout: `b_plus_tree_page.h.md`.

**Why a B+ tree?** Sorted order (range scans), O(log n) search with a huge base (fan-out 340, so 3
levels for 1M keys: 3 page reads, not 20 as in a binary tree), and every leaf at the same depth.
All values live in leaves, linked left to right, so a range scan is "find the start, then walk the chain".

## Line by line

```cpp
struct TreeStats { int height = 0; std::int64_t num_keys = 0; std::int64_t leaf_pages = 0;
                   std::int64_t internal_pages = 0; double avg_leaf_fill = 0.0; };
```
Output of `Stats()`, a full walk used by tests, `tree_shape` and benchmarks.

### BPlusTreeIterator
```cpp
class BPlusTreeIterator {
public:
    BPlusTreeIterator() = default;
    BPlusTreeIterator(BufferPoolManager* bpm, PageGuard leaf, int index);
    bool Valid() const { return guard_.IsValid(); }
    KeyType Key() const { return guard_.As<LeafNode>()->keys[index_]; }
    ValueType Value() const { return guard_.As<LeafNode>()->values[index_]; }
    void Next();
private:
    void SkipToValid();
    BufferPoolManager* bpm_ = nullptr;
    PageGuard guard_;
    int index_ = 0;
};
```
- The iterator **owns a PageGuard**: it holds exactly one pin, on the leaf it is currently reading.
  That is why a full scan works with a 3-frame pool (test `FullScanHoldsOnePinAtATime`).
- The constructor takes `PageGuard leaf` **by value**: the caller must `std::move` its guard in, which
  makes the hand-over of the pin explicit in the code.
- Because it contains a `PageGuard`, the iterator itself is move-only.
- "Invalid" (past the end) = empty guard. Usage:
  `for (auto it = tree.Begin(lo); it.Valid() && it.Key() < hi; it.Next())`.
- **Caveat:** while an iterator is alive it pins a leaf. If the tree is modified at the same time
  (single-threaded code interleaving scan and insert), a split could move keys the iterator has not
  reached yet. Not a concern today; M3/M4 need to define this properly.

### BPlusTree
```cpp
    explicit BPlusTree(BufferPoolManager* bpm, page_id_t header_page_id = kInvalidPageId,
                       int leaf_max_size = kLeafCapacity, int internal_max_size = kInternalCapacity);
```
One constructor, two modes: create (no header id) or open (header id given; size arguments ignored,
stored ones used). Smaller limits exist for testing: with leaf_max = 3 you can draw every split on a
whiteboard.

```cpp
    std::optional<ValueType> Find(KeyType key) const;
    bool Insert(KeyType key, ValueType value);
    bool Remove(KeyType key);
    BPlusTreeIterator Begin(KeyType lo) const;
    BPlusTreeIterator Begin() const;
```
`Find` and `Begin` are `const`: they do not change the tree (they do change the buffer pool's state,
which is fine because the tree only holds a pointer to it; `const` applies to the tree object).

```cpp
    bool IsEmpty() const; int Height() const; TreeStats Stats() const;
    page_id_t HeaderPageId() const { return header_page_id_; }
    page_id_t RootPageId() const;
    int LeafMaxSize() const { ... } int InternalMaxSize() const { ... }
private:
    struct PathEntry { page_id_t page_id; int child_index; };
    void SetRootPageId(page_id_t root);
    void FreePage(page_id_t page_id);
    int LeafMinSize() const { return (leaf_max_size_ + 1) / 2; }          // ceil(max / 2)
    int InternalMinSize() const { return (internal_max_size_ + 1) / 2; }  // ceil(max / 2)
    bool FixLeafUnderflow(PageGuard& parent, int index);
    bool FixInternalUnderflow(PageGuard& parent, int index);
    static void RemoveFromInternal(InternalNode* node, int index);
    void InsertIntoParent(std::vector<page_id_t>& path, page_id_t left, KeyType separator, page_id_t right);
    BufferPoolManager* bpm_; page_id_t header_page_id_; int leaf_max_size_; int internal_max_size_;
```
- **Minimum occupancy `ceil(max/2)`**: the rule that keeps the tree balanced and at least half full.
  `(x + 1) / 2` is integer ceiling division for positive x.
- **The path** (`std::vector<page_id_t>` for insert, `PathEntry` with child index for remove) replaces
  parent pointers. Nodes do not store their parent: a split would then have to update the parent pointer
  of every moved child (up to 170 page writes). Remembering the path on the way down is free.
- `static` member function: does not use `this`; operates on the node passed in.
- `FixLeafUnderflow`/`FixInternalUnderflow` return `true` if they **merged** (the parent lost a child and
  may itself underflow) and `false` if they **borrowed** (nothing changes above the parent).

## M2 changes: transactions, logging, integrity check

```cpp
explicit BPlusTree(BufferPoolManager* bpm, page_id_t header_page_id = kInvalidPageId,
                   int leaf_max_size = kLeafCapacity, int internal_max_size = kInternalCapacity,
                   Transaction* txn = nullptr);
bool Insert(KeyType key, ValueType value, Transaction* txn = nullptr);
bool Remove(KeyType key, Transaction* txn = nullptr);
std::string CheckIntegrity() const;
```
- `txn` may be null only when the buffer pool has no log manager (then nothing is logged: M1 behaviour,
  which keeps every M1 test unchanged). With a log manager, a write without a transaction throws.
- `CheckIntegrity()`: the invariant checker from `tests/tree_test_util.h`, rewritten without GoogleTest so
  the crash tests, the `crash_test` tool and (M8) the dashboard's "Verify" button can use it. Returns ""
  if valid, else the first violation.

Private additions: `InsertImpl` / `RemoveImpl` (the M1 bodies), `LogOperationEnd(txn, op, key, value,
undo_next)`, and a `Transaction*` parameter on `SetRootPageId`, `FixLeafUnderflow`,
`FixInternalUnderflow` and `InsertIntoParent` (explicit parameter rather than hidden global state: you can
see in every signature which functions modify pages).

## M3 changes
- Class comment documents read crabbing, optimistic and pessimistic writes, and the logging rule.
- `SetOptimisticWrites(bool)` and `OptimisticRetries()` for benchmarks and tests.
- Private `WriteContext` (see `b_plus_tree.cpp.md`, M3 section), `Attempt { kDone, kNotFound, kRetry }`,
  `RunWrite`, `InsertOptimistic/Pessimistic`, `RemoveOptimistic/Pessimistic`, `DescendToLeafForWrite`,
  `SafeForInsert/SafeForRemove`. `Fix*Underflow` now take the node's guard by value (ownership moves in).
- `BPlusTreeIterator` stores `tree_` and `resume_from_` so it can re-descend; its constructor takes
  `resume_from`.
- `optimistic_retries_` is `mutable std::atomic<std::uint64_t>`: `mutable` because it is incremented by
  `RunWrite` (non-const) but read from const code; atomic because threads update it concurrently.
## M5: byte-key API

- Constructor: `BPlusTree(bpm, header, leaf_max = 0, internal_max = 0, txn = nullptr, key_size = 8)`;
  0 means "as many as fit for this key size". An existing tree reads its key size from its header page.
- Byte API: `Find/Insert/Remove/Begin(std::string_view key)`; `Remove` can return the removed value.
- int64 API kept as inline wrappers that encode with `EncodeInt64Key`, so all M1-M4 callers and tests compile unchanged.
- The iterator stores `resume_from_` as bytes; `Key()` decodes an int64, `KeyBytes()` returns the raw key.

**C++ feature: overloads with `std::string_view`.** `Find(5)` picks the `int64` overload (an integral
conversion beats a user-defined conversion); `Find(std::string(...))` picks the `string_view` one.
`std::string_view` is a (pointer, length) view: no copy, but it must not outlive the string it views
(the wrappers pass a temporary that lives until the end of the full expression - long enough).

## M7 changes
`Publish` (line 277): a private helper that forwards to the pool's event log if there is one. Splits,
merges, new roots and root collapses become `split`, `merge`, `new_root`, `root_collapse` events
(`b_plus_tree.cpp` lines 378-796). They are published while page latches are held; that is allowed
because publishing only takes the event log's leaf mutex.

## M8 changes
`SearchPath(key)` returns `SearchPathResult { pages, leaf_index }`: the pages a lookup visits, root first, and
the key's position in the leaf. For the dashboard's search animation (`GET /api/tree/path`).
