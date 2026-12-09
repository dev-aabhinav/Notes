# Walkthrough: `engine/src/b_plus_tree.cpp`

Read first: `b_plus_tree_page.h.md` (node layout), `b_plus_tree.h.md` (API), `page_guard.h.md`.
Full sequence diagrams: `miniDB/docs/ARCHITECTURE.md` section 4.2-4.4.

**Analogy for the whole file.** The catalog is a tree of drawers. *Find* follows signposts down to one
card. *Insert* writes a line on a card; if the card is full, it is cut into two cards and a new signpost
is added to the drawer above (which may itself overflow and split, possibly all the way up, creating a
new top drawer). *Remove* erases a line; if a card becomes less than half full it borrows a line from a
neighbour card, or the two cards are glued into one and a signpost is removed above (which may cascade
up, possibly removing the top drawer).

Three rules hold after every operation (the test helper `TreeChecker` verifies all of them):
1. Every leaf is at the same depth.
2. Every node except the root is at least half full (`>= ceil(max/2)`).
3. Keys are sorted inside nodes, every key in child i is in `[keys[i], keys[i+1])`, and the leaf chain
   visits all leaves left to right.

---

## Constructor (line 13)
**Create mode** (`header_page_id == kInvalidPageId`):
```cpp
if (leaf_max_size_ < 2 || leaf_max_size_ > kLeafCapacity ||
    internal_max_size_ < 3 || internal_max_size_ > kInternalCapacity) throw std::invalid_argument(...);
```
- A leaf with max 1 cannot split into two non-empty halves; an internal node needs at least 3 children
  to split into two nodes of >= 2 children (an internal node with 1 child is not a valid node).
- Above the physical capacity the arrays would overflow the page: memory corruption.

```cpp
PageGuard header = NewPageGuard(bpm_, &header_page_id_);
TreeHeaderPage* h = header.As<TreeHeaderPage>();
h->root_page_id = kInvalidPageId; h->leaf_max_size = ...; h->internal_max_size = ...;
header.MarkDirty();
```
An empty tree has a header but no root. `MarkDirty` is technically redundant (new pages are born dirty)
but states intent.

**Open mode:** read the stored limits from the header page, ignoring the arguments.

## RootPageId / SetRootPageId / IsEmpty (lines 46-61)
Every operation starts by reading the header page to find the root (1 extra page access per operation,
almost always a hit). Root changes are rare (only when the tree grows or shrinks a level).

## Find (line 64)
```cpp
page_id_t root = RootPageId();
if (root == kInvalidPageId) return std::nullopt;
PageGuard guard = FetchPageGuard(bpm_, root);
while (GetNodeType(guard.Data()) == NodeType::kInternal) {
    page_id_t child = guard.As<InternalNode>()->ChildFor(key);
    guard = FetchPageGuard(bpm_, child);
}
return guard.As<LeafNode>()->Lookup(key);
```
- Each loop iteration: binary search in the node (`upper_bound` over up to 339 separators), fetch the
  child, release the parent (move-assignment of the guard, after the child is pinned).
- Cost: `1 + Height()` page accesses; at most 2 pins at a time. CPU: `Height x log2(340)` comparisons.
- When the function returns, `guard`'s destructor unpins the leaf.

## Insert (line 91)

### 1. Empty tree
Create a leaf with the single key, make it the root. Height 0 -> 1.

### 2. Walk down, remembering the path
```cpp
std::vector<page_id_t> path;
PageGuard guard = FetchPageGuard(bpm_, root);
while (internal) { path.push_back(guard.PageId()); guard = FetchPageGuard(bpm_, ...ChildFor(key)); }
```
`path.back()` is always the parent of the current node. Only page **ids** are kept, not pins: we hold
one or two pins at a time, so a tiny pool works (test `InsertsWorkWithATinyPoolAndLeakNoPins`, 4 frames).

### 3. Duplicate check, then the easy case
```cpp
int pos = leaf->LowerBound(key);
if (pos < n && leaf->keys[pos] == key) return false;   // unique keys
if (n < leaf_max_size_) {
    std::copy_backward(leaf->keys + pos, leaf->keys + n, leaf->keys + n + 1);
    std::copy_backward(leaf->values + pos, leaf->values + n, leaf->values + n + 1);
    leaf->keys[pos] = key; leaf->values[pos] = value; ++leaf->header.size;
    guard.MarkDirty(); return true;
}
```
**`std::copy_backward`** shifts `[pos, n)` one slot right, copying from the end backwards, so it never
overwrites an element before it has been copied (overlapping ranges). Plain `std::copy` to the right
would smear `keys[pos]` over everything. Worst case 255 moves: cheap, all in one page.

### 4. Leaf split (copy up)
```cpp
page_id_t right_pid;
PageGuard right_guard = NewPageGuard(bpm_, &right_pid);   // FIRST
```
**Allocate before modifying anything.** If the pool is full, `NewPageGuard` throws and the tree is
untouched. Modify first and throw later, and the tree is left half-split (corrupt).

```cpp
std::vector<KeyType> tmp_keys(leaf->keys, leaf->keys + n);   // + same for values
tmp_keys.insert(tmp_keys.begin() + pos, key);
int total = n + 1;
int left_count = (total + 1) / 2;   // left gets the bigger half
```
Build the n+1 sorted entries in a temporary vector (simplest correct approach; a real engine would
avoid the allocation), then copy the first `left_count` back into the old leaf and the rest into the new
right leaf.

```cpp
right->header.next_leaf = leaf->header.next_leaf;
leaf->header.next_leaf = right_pid;
```
Splice the new leaf into the chain: left -> right -> old neighbour. **Swap these two lines** and
`right` would point to itself: range scans would loop forever.

```cpp
KeyType separator = right->keys[0];
```
**COPY UP.** The right leaf's first key becomes the separator in the parent, *and stays in the leaf*,
because leaves must hold every key (range scans read only leaves). Compare with internal splits (push up).

Whiteboard (test `WhiteboardLeafSplitCopiesUp`, leaf_max = 4):
```
insert 10 20 30 40      [10 20 30 40]
insert 50               temp [10 20 30 40 50]
                        left [10 20 30]   right [40 50]   parent gets (40)
                                (40)
                        [10 20 30]  [40 50]
```

```cpp
guard.MarkDirty(); right_guard.MarkDirty();
guard.Release(); right_guard.Release();
InsertIntoParent(path, left_pid, separator, right_pid);
```
Release both pins *before* going up: the parent work may need frames (another split, a new root).

## InsertIntoParent (line 603)

### No parent: new root (the only way the tree grows taller)
```cpp
if (path.empty()) {
    root = new internal node; children[0] = left; children[1] = right; keys[1] = separator; size = 2;
    SetRootPageId(root_pid); return;
}
```
Trees grow **at the top**, which is exactly why every leaf stays at the same depth.

### Parent has room
```cpp
int pos = node->ChildIndex(separator) + 1;
shift children[pos..n) and keys[pos..n) right by one; children[pos] = right; keys[pos] = separator;
```
`left` is the child whose range contained `separator`, so `right` goes immediately after it.
(`ChildIndex(separator)` finds `left`'s slot because the separator is >= left's lower bound.)

### Parent full: internal split (push up)
```cpp
tmp_children / tmp_keys = node's arrays with (right, separator) inserted at pos
int left_count = (total + 1) / 2;
KeyType push_up = tmp_keys[left_count];
sibling gets tmp_children[left_count..], keys tmp_keys[left_count+1..] (its keys[0] unused, set to 0)
node keeps tmp_children[0..left_count)
InsertIntoParent(path, parent_pid, push_up, new_pid);   // recursion: may ripple to the root
```
**PUSH UP.** The middle separator moves to the grandparent and is kept in *neither* half. Internal keys
are only signposts; keeping it would leave a separator with no child to its right.

Whiteboard (test `WhiteboardInternalSplitPushesUp`, leaf_max = 2, internal_max = 3), inserting 1..7:
```
after 6:          (3 | 5)
           [1 2]  [3 4]  [5 6]
insert 7: leaf [5 6] splits -> [5 6] [7], separator 7 goes up -> root would need 4 children
root splits: tmp keys [_ 3 5 7], left_count = 2, push_up = 5
                     (5)
             (3)             (7)
        [1 2]  [3 4]    [5 6]  [7]
```

Recursion depth = tree height (3 at 1M keys), so the recursion is not a stack risk.

## Remove (line 199)

### 1. Walk down recording (page id, child index)
The child index is how we find the **siblings** later (children[index - 1] and children[index + 1]).

### 2. Delete from the leaf
Shift left with `std::copy` (left shifts are safe with forward copy). Not found: return `false`.
Note: if the deleted key was the leaf's first key, the parent's separator is **not** updated. That is
still correct: the separator only needs to be `<=` every key in the right child, and it still is.
(`TreeChecker` checks `[low, high)` bounds, not equality.)

### 3. Root leaf
A root leaf may shrink to any size; at 0 the tree becomes empty (header root = invalid, page freed).

### 4. Leaf underflow (size < ceil(max/2)): FixLeafUnderflow (line 312)
Order of attempts: **borrow from left, borrow from right, merge**.

**Borrow from left** (left has more than the minimum): move its *last* entry to the front of our leaf,
then `p->keys[index] = leaf->keys[0]` (the separator must equal the new first key of our leaf).

Test `WhiteboardLeafBorrowFromLeft` (leaf_max = internal_max = 3, min leaf = 2):
```
(30) [10 15 20] [30 40]  --remove 40-->  [30] underfull, left has 3 > 2: borrow 20
(20) [10 15] [20 30]
```
**Borrow from right**: move its *first* entry to our end, then `p->keys[index + 1] = right->keys[0]`
(the right leaf's first key changed).
```
(30) [10 20] [30 40 50]  --remove 10-->  [20] underfull, borrow 30 from the right
(40) [20 30] [40 50]
```
Why prefer borrowing? It changes 3 pages and never cascades. Merging frees a page but can cascade upward.

**Merge**: always pour the **right** node into the **left** one, so the left page survives and the right
page is freed (one rule for both cases: if we have a left sibling, we are the right node; otherwise our
right sibling is). Then `left->next_leaf = right->next_leaf`, remove the separator and child pointer
from the parent (`RemoveFromInternal`), and `FreePage(right_pid)`.
A merge always fits: we are below the minimum and the sibling is at the minimum, so together
`< ceil(max/2) + ceil(max/2) <= max + 1`, i.e. at most `max`.
```
(30) [10 20] [30 40]  --remove 10-->  [20] underfull, right has only 2: MERGE -> [20 30 40]
root now has 1 child -> ROOT COLLAPSE, height 2 -> 1
```

Note the leaf guard is released before re-fetching left and right: at most parent + 2 leaves are pinned
(test `DeletesWorkWithATinyPoolAndLeakNoPins`, 4 frames including the header).

### 5. Walking up after a merge (lines 262-299)
The parent lost a child. Loop: if it is the root, collapse it if it has 1 child (**the only way the tree
gets shorter**); else if it is still at least half full, stop; else fix it with *its* parent using
`FixInternalUnderflow` and continue upward only if that merged.

## FixInternalUnderflow (line 419)
Same three options, but separators **rotate through the parent**, because internal keys are signposts:

**Borrow from left = rotate right:**
```
parent separator comes DOWN as our new first key (keys[1]),
left sibling's last key goes UP to replace it,
left sibling's last child moves to become our children[0].
```
**Borrow from right = rotate left:** mirror image.

**Merge = pull down** (the reverse of push up): the parent's separator comes down between the two
nodes' keys, then all the right node's children and keys follow:
```cpp
left->keys[ln] = p->keys[remove_index];      // pulled down
left->children[ln] = right->children[0];
for (j = 1; j < rn; ++j) { left->keys[ln + j] = right->keys[j]; left->children[ln + j] = right->children[j]; }
```
**Forget to pull the separator down** and the merged node would have one fewer key than it needs for
its children: every key in the old right node's first child would become unreachable.

Test `WhiteboardInternalMergePullsSeparatorDown` (inserts 10..80, then remove 10):
```
                  (50)                                   (50 | 70)
          (30)             (70)          -->    [20 30 40]  [50 60]  [70 80]
    [10 20]  [30 40]  [50 60]  [70 80]
```
Test `WhiteboardInternalBorrowRotatesThroughParent` shows the borrow version (with 90, 100 added).

## RemoveFromInternal (line 303)
Removes `children[index]` and `keys[index]` (index >= 1) by shifting both arrays left.

## Iterator (lines 532-581)
```cpp
void BPlusTreeIterator::SkipToValid() {
    while (guard_.IsValid() && index_ >= guard_.As<LeafNode>()->Size()) {
        page_id_t next = guard_.As<LeafNode>()->header.next_leaf;
        if (next == kInvalidPageId) { guard_.Release(); return; }   // past the end
        guard_ = FetchPageGuard(bpm_, next);                          // pin next, unpin current
        index_ = 0;
    }
}
```
`Begin(lo)` can land past the last key of a leaf (lo larger than all its keys) and must hop to the next one (test
`BeginFindsFirstKeyAtOrAfterLo`: `Begin(25)` over `[10 20] [30 40]` returns 30). It is a `while`
rather than an `if` so the code stays correct even if it ever met an empty leaf; in a valid tree one hop
is always enough.
`Begin()` with no argument = `Begin(numeric_limits<KeyType>::min())`.

## Height (line 584) and Stats (line 690)
`Height` follows `children[0]` down; valid because all leaves are at the same depth.
`Stats` is a breadth-first walk of every page: O(pages), only for tests and reports.

## FreePage (line 192)
`DeletePage` returns false only if the page is pinned. For the tree that would be a bug in the tree
itself (we always release before freeing), so it throws `std::logic_error` instead of continuing
with a corrupt structure.

## Known limitations (honest list)
| Limitation | Why acceptable now / when addressed |
|---|---|
| Not thread-safe | M3: latch crabbing |
| No logging of changes | M2: every node change gets a WAL record |
| Unique int64 keys only | M5/M6 add a RID value; duplicate secondary keys can be made unique as (key, rid) |
| Temporary vectors in splits | simple and correct; an allocation per split is negligible vs page I/O |
| Freed pages not reused on disk | DiskManager has no free list |

## Tests
- `b_plus_tree_search_test.cpp`: search on hand-built trees, cost model, no pin leaks, reopen.
- `b_plus_tree_insert_test.cpp`: split shapes on a whiteboard, 20,000 random inserts with tiny nodes
  (height >= 6) vs `std::map`, 100k keys in 3 orders, tiny pool, reopen, leaf fill.
- `b_plus_tree_delete_test.cpp`: every borrow/merge/collapse shape, mixed workloads vs `std::map`,
  delete-everything to empty, range queries, iterator pinning.

## Interview angles
- "Copy up vs push up?" Leaf split copies the separator (leaves keep all keys); internal split pushes it
  up (signposts only).
- "How does a B+ tree stay balanced?" It only grows by splitting the root and only shrinks by collapsing
  the root, so all leaves move together; half-full minimum bounds the height at O(log_{170} n).
- "Why borrow before merge?" Local, no cascade, no page freed. Postgres's B-tree actually never merges
  non-empty pages (it only removes empty ones), trading space for simpler concurrency.

## M2 changes: every write is declared, every operation is closed

### Insert / Remove wrappers (lines 108 and 231)
```cpp
bool BPlusTree::Insert(KeyType key, ValueType value, Transaction* txn) {
    lsn_t before = txn ? txn->prev_lsn : kInvalidLsn;   // where the log was before this operation
    if (!InsertImpl(key, value, txn)) return false;     // duplicate: nothing changed, nothing logged
    LogOperationEnd(txn, OpKind::kInsert, key, value, before);
    return true;
}
```
`Remove` is the same, and `RemoveImpl` reports the removed **value**, which the OP_END stores so that
rollback can put the exact pair back.

### LogOperationEnd (line 91)
Appends `OP_END{op, header_page_id_, key, value, undo_next = before}` unless there is no log manager, no
transaction, or the transaction is compensating (an inverse operation run by rollback must not get an
OP_END of its own; see `transaction.h.md`).

### BeginWrite instead of MarkDirty
Every `MarkDirty()` from M1 is gone. Each page that is about to change gets `guard.BeginWrite(txn)`
**before** its first modified byte: the header page (constructor, `SetRootPageId`), the leaf (after the
duplicate check), new pages (right leaf, new internal sibling, new root) right after `NewPageGuard`, the
parent in `InsertIntoParent`, and in `FixLeafUnderflow`/`FixInternalUnderflow` the parent, the node and
each sibling that might lend. A sibling that turns out not to lend produces no record (no bytes changed).

Two small reorderings: in the empty-tree insert and the new-root case, the new page's guard is released
(logging it) **before** `SetRootPageId`, so the log shows the node's content before the header points to it.

### CheckIntegrity (line 840) and IntegrityWalk (line 770)
Same rules as `TreeChecker` (same leaf depth, sizes within limits, keys sorted and within the parent's
`[low, high)` bounds, intact leaf chain), returning a message instead of failing a test. The walk copies a
node's children and keys and releases the page before recursing, so it works with tiny pools. Bounds use
`has_low/has_high` flags instead of `INT64_MIN/MAX` sentinels, so a real key equal to `INT64_MAX` is still
checked correctly.

### What this means for recovery (ADR 0017)
- A finished `Insert` = some `PAGE_WRITE`s + one `OP_END`: undone **logically** (Remove the key).
- An interrupted `Insert` (crash or exception mid-split) = some `PAGE_WRITE`s, no `OP_END`: undone
  **physically** from before-images. Tested by `CrashInTheMiddleOfASplitIsUndonePhysically`.

## M3 changes: latch crabbing (the file was restructured)

> Line numbers in the M1/M2 sections above refer to older versions. The split, borrow, merge and
> separator logic they explain is unchanged; what changed is **how pages are held**. Current line numbers:
> `Find` 90, `LogOperationEnd` 118, `RunWrite` 143, `DescendToLeafForWrite` 197, `Insert` 235,
> `InsertOptimistic` 243, `InsertPessimistic` 272, `InsertIntoParent` 372, `Remove` 462,
> `RemoveOptimistic` 473, `RemovePessimistic` 501, `FixLeafUnderflow` 624, `FixInternalUnderflow` 715,
> iterator `Next`/`SkipToValid` 825/837, `Begin` 861. Design: ADR 0022.

**Analogy.** Climbing down a ladder of signposts in a crowd: you keep one hand on the rung you hold until
the other hand has the next one (crabbing). Readers hold rungs lightly (many share them). A writer first
tries to climb down lightly and only grabs the last rung firmly; if the job turns out to need changes
higher up (a split), it climbs back up and goes down again holding firmly everything that might change.

### Find (line 90): read crabbing
```cpp
PageGuard guard = FetchPageRead(bpm_, header_page_id_);   // header, shared
root = ...; if (invalid) return nullopt;
guard = FetchPageRead(bpm_, root);                          // latch root, THEN release header
while (internal) guard = FetchPageRead(bpm_, child);        // latch child, THEN release parent
```
The order inside `guard = FetchPageRead(...)` is the whole trick: the right side (pin + latch the child)
runs before the move-assignment releases the parent. Without the header latch held until the root is
latched, a writer could replace the root in between and we would read a page that left the tree.

### RunWrite (line 143): one driver for Insert and Remove
```cpp
std::shared_lock<std::shared_mutex> no_checkpoint(bpm_->CheckpointLatch());
lsn_t before = txn ? txn->prev_lsn.load() : kInvalidLsn;
WriteContext ctx(txn);
try {
    Attempt a = optimistic_ ? optimistic(ctx) : Attempt::kRetry;
    if (a == kRetry) { ++retries; ctx.ReleaseAll(); changed = pessimistic(ctx); }
    else changed = (a == kDone);
    if (changed) { ctx.LogAll(); LogOperationEnd(txn, op, key, *value, before); }   // latches still held
} catch (...) { ctx.RestoreAll(); ctx.ReleaseAll(); throw; }
to_free = ctx.to_free; ctx.ReleaseAll(); for (pid : to_free) bpm_->DeletePage(pid);
```
- **C++ feature: function templates with lambda parameters.** `Optimistic` and `Pessimistic` are deduced
  lambda types; `Insert` passes `[&](WriteContext& ctx) { return InsertOptimistic(key, value, ctx); }`.
  The template is defined and used only in this .cpp, so it needs no header definition.
- **C++ feature: `std::shared_lock`** = RAII *shared* ownership of a `shared_mutex` (the read-side twin of
  `std::lock_guard`). Here: "no checkpoint may run while I am half-done".
- **The heart of M3: `LogAll()` then `LogOperationEnd()` before `ReleaseAll()`.** All the operation's page
  records, then its OP_END, are appended while every changed page is still write-latched. If the latches
  were released first, another thread could change the same page and commit; a crash before our OP_END
  would then make recovery physically undo our record and destroy their committed change. Shown by
  experiment: moving `ReleaseAll()` before `LogOperationEnd` made a 4-thread crash run (seed 1) fail on its
  first kill with "keys not sorted".
- **`catch (...) { RestoreAll(); ... }`:** if anything throws half-way (most likely `BufferPoolFullError`
  in the middle of a split), every page goes back to its snapshot before any latch is released, so no
  thread ever sees half a split. (Only possible with a log manager: without one there is no snapshot.)
- **Freed pages after the latches are gone:** `DeletePage` needs pin count 0. If a scan has one pinned
  for an instant (try-latch), it refuses; the frame then just stays unreachable until evicted.

### WriteContext (header, line 169)
`header` (write-latched while the root may change), `path` (write-latched ancestors), `child_index`
(remove: the child taken from each path node), `kept` (pages changed or freed), `to_free`.
**`std::deque` instead of `std::vector`:** `push_back` on a deque never moves existing elements, so code
can keep a `PageGuard&` to an element (`PageGuard& g = ctx.Keep(...)`) while adding more. With a vector,
a reallocation would leave that reference dangling (use-after-free).

### DescendToLeafForWrite (line 197): the optimistic descent
Shared latches down; when the child turns out to be a leaf, release its shared latch and take the
exclusive one **while still holding the parent's shared latch**. That keeps the leaf from being split or
merged in the gap (both need the parent's write latch), so after re-latching it is still the right leaf.
If the root itself is a leaf, the header's shared latch plays the parent's role.

### Optimistic Insert (line 243) / Remove (line 473)
If the leaf can absorb the change (room to insert; more than the minimum to remove, or more than 1 key in
a root leaf), do it and return `kDone`. Otherwise return `kRetry` **before** changing anything.
Measured retry rate: 0.6-2.9% of writes.

### Pessimistic Insert (line 272) / Remove (line 501)
Write latches from the header down. `SafeForInsert` / `SafeForRemove` decide when everything above can be
released (`ctx.ReleaseAncestors()`). Every node stays in `ctx.path` until it is modified or released;
modified pages move to `ctx.kept`. Splits use the path guards (`InsertIntoParent(ctx, ...)` takes the
parent from `ctx.path.back()`) instead of re-fetching pages: re-fetching a page you already hold
write-latched would wait for yourself forever (self-deadlock; `std::shared_mutex` is not recursive).

### Fix*Underflow (lines 624, 715)
Same borrow/merge logic as M1, but the underfull node is **passed in** (moved into `ctx.kept` at once, so a
later exception still restores it), siblings are write-latched and kept until the end, and freed pages go
to `ctx.to_free`. Latching the left sibling while holding the node is right-to-left; the comment above
`FixLeafUnderflow` explains why that cannot deadlock (we hold the parent; scans never wait).

### Iterator (lines 825, 837, 861)
`resume_from_` remembers the smallest key the scan may still return. Moving right uses
`TryFetchPageRead`; if a writer holds the next leaf, the iterator releases its leaf and does
`*this = tree_->Begin(resume_from_)`. `Next()` stops at `INT64_MAX` (no `+ 1` overflow).
Guarantee: every key present for the whole scan is returned once, in order; keys inserted or removed
during the scan may or may not appear. Checked by scanner threads in `concurrency_test.cpp`.

### Interview angles
- "Why not just one lock for the tree?" Writers would serialize and readers would wait for every writer.
- "Why optimistic first?" Most writes do not split or merge; they need only the leaf's exclusive latch.
  Measured 1.9-3.8x faster than pessimistic at 4 threads.
- "What does your logging design require from concurrency control?" That an operation keeps its changed
  pages latched until its end record is logged; otherwise physical undo can overwrite other work.
## M5: the same algorithms over byte keys

Every `keys[i]` / `values[i]` / `children[i]` became an accessor call; every copy loop became
`InsertAt` / `RemoveAt`; splits collect entries into `std::vector<std::string>` (keys) before
rebuilding both halves. The algorithms (crabbing, optimistic/pessimistic, borrow/merge) did not change.

- `Next()` on the iterator: the key's successor for re-descent is "key + 1" as a big-endian number:
  add 1 to the last byte, turning 0xFF bytes into 0x00 and carrying left; all 0xFF means "no successor".
- `CheckKeySize`: wrong-size keys throw `std::invalid_argument`.
- `CheckIntegrity` compares keys as `std::string` (whose `compare` orders bytes as unsigned, like memcmp).
- OP_END now carries `std::string key` (`record.key.assign(key, key_size_)`).

Internal-node subtleties worth re-deriving on a whiteboard:
- borrow from the left: `InsertAt(0, ...)` shifts everything (including the unused `keys[0]`), then
  `keys[1]` is set to the separator that came down from the parent;
- borrow from the right: append (parent separator, right's child 0), raise right's `keys[1]`, then
  `right->RemoveAt(0)` (its old `keys[1]` becomes the unused `keys[0]`).
Tested by 6,000 random operations on 24-byte keys against `std::map` with integrity checks.

### M5: the scan iterator no longer recurses
When the try-latch on the next leaf fails, the iterator lets go and re-descends from the root. It used
to do that with `*this = tree_->Begin(resume_from_)`; the new iterator's constructor called
`SkipToValid`, which could fail again and call `Begin` again: one stack level per failed try. Under
TSan with heavy eviction the stack showed more than 20 levels. Now `SkipToValid` re-descends with
`FindLeaf` (shared with `Begin`) and simply continues its loop. Correctness was never at stake (the
recursion always ended), but an unbounded recursion in a loop that contention can prolong is a latent
stack overflow. `BPlusTree` declares `friend class BPlusTreeIterator` so the iterator can call the
private `FindLeaf`.

## M7 changes
Eight `Publish` calls: leaf split (`a` = left page, `b` = new right page), new root, internal split,
root collapse, and four merges (merge with the right or left sibling, leaf or internal; `a` = the
page that remains, `b` = the page removed). Nothing else changed. The events are what the dashboard's
tree view animates.

## M8 changes: `SearchPath` (line 879)
The same descent as `FindLeaf` (read crabbing), remembering each page id. `guard = FetchPageRead(child)` latches
the child *before* the assignment releases the parent's latch (the old guard is destroyed after the new one is
constructed), so no writer can change the route between two levels. An empty tree gives an empty path.
Test: `BPlusTreeSearchTest.SearchPathGoesFromRootToTheKeysLeaf` (20,000 keys: path length = height, starts
at the root, ends at the leaf holding the key; a key beyond the largest ends after the last key of the last leaf).
