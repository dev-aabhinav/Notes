# Walkthrough: `engine/src/extendible_hash_table.cpp`

Read first: `hash_table_page.h.md`, `extendible_hash_table.h.md`.

## The two depths (the whole idea)
- **global depth g**: the directory has 2^g entries; a key's entry is its hash's **low g bits**.
- **local depth d** (per bucket): all keys in the bucket share their low d bits. `d <= g`.
- A bucket with local depth d is pointed to by exactly **2^(g-d)** directory entries (all entries that
  agree on the low d bits). The test helper `CheckTable` verifies this invariant.

Whiteboard (test `WhiteboardDoublingAndSplitWithoutDoubling`, identity hash, bucket size 2):
```
insert 4 (100), 6 (110)    g=0  dir: [B0]                 B0 = {4,6} d=0
insert 5 (101)             B0 full and d == g -> DOUBLE (g=1), split B0 on bit 0
                           dir: 0->B0 {4,6} d=1    1->B1 {5} d=1
insert 0 (000)             B0 full and d == g -> DOUBLE (g=2), split B0 on bit 1
                           dir: 00->B0 {4,0} d=2   01->B1 {5} d=1
                                10->B2 {6}   d=2   11->B1 (shared, since d=1 < g=2)
insert 7 (111)             entry 11 -> B1, fits: B1 = {5,7}
insert 3 (011)             B1 full but d=1 < g=2 -> SPLIT WITHOUT DOUBLING on bit 1
                           01->B1 {5} d=2   11->B3 {7,3} d=2
```

```mermaid
flowchart TD
    I["Insert(key)"] --> F{"bucket for low g bits full?"}
    F -->|no| P["append key, MarkDirty, done"]
    F -->|yes| S{"bucket local depth d == g?"}
    S -->|yes| DD["DoubleDirectory: g++ (copy entries [0,2^g) to [2^g, 2^(g+1)))"] --> SP
    S -->|no| SP["SplitBucket: new bucket, both d+1, move keys with hash bit d = 1, repoint half the entries"]
    SP --> I
```

## Constructor (line 10)
**Open:** read global depth, bucket size and directory page ids from the meta page into memory.
**Create:** validate the bucket size (1..255), then:
```cpp
{ PageGuard meta = NewPageGuard(bpm_, &meta_page_id_); }   // reserve the meta page id, unpin at once
bucket = new page, Init(0);                                 // one bucket, local depth 0
dir = new page; dir->buckets[0] = bucket_pid;               // one entry
dir_pages_.push_back(dir_pid); SaveMeta();
```
**C++ feature: a block `{ ... }` to end a guard's life early.** The meta guard is destroyed (unpinned) at
the closing brace. With tiny pools, holding it pinned while creating the other pages could exhaust frames.

## SaveMeta (line 51)
Writes the cached global depth, bucket size and directory page list into the meta page and marks it
dirty. Called whenever the directory changes shape.

## DirIndex (line 64)
```cpp
std::uint64_t mask = (std::uint64_t{1} << global_depth_) - 1;   // g ones: 0b111 for g = 3
return static_cast<std::int64_t>(hash_(key) & mask);
```
At g = 0 the mask is 0, so every key goes to entry 0.

## BucketAt / SetBucketAt (lines 70, 76)
Entry `i` is in directory page `i / 1024`, slot `i % 1024`. One page fetch each.

## Find (line 87) and Remove (line 100)
Find: directory page -> bucket page -> linear scan. **2 page accesses.**
Remove: find the slot, then **move the last entry into the hole** (`keys[i] = keys[size-1]`) and
decrement size. O(1) instead of shifting, allowed because buckets are unsorted. Buckets never merge.

## Insert (line 124)
```cpp
while (true) {
    index = DirIndex(key); bucket = fetch(BucketAt(index));
    if (b->IndexOf(key) >= 0) return false;              // duplicate
    if (b->size < bucket_max_size_) { append; MarkDirty; return true; }
    bucket.Release();
    SplitBucket(index);                                   // then retry
}
```
**Why a loop?** One split may not make room: if every key in the bucket has the same next hash bit,
they all stay on one side. Each retry splits on one more bit, so the loop ends, either with room or with
`HashTableFullError` at depth 19 (test `UnsplittableBucketThrowsAtMaxDepth`: keys 0 and 2^20 agree on
their low 20 bits under the identity hash and can never be separated).
`bucket.Release()` before splitting: the split fetches the same page again and needs frames.

## DoubleDirectory (line 152)
```cpp
if (global_depth_ == kMaxGlobalDepth) throw HashTableFullError(...);
if (old_size < 1024) copy entries [0, old) to [old, 2*old) inside directory page 0;
else for each existing directory page k: new page = byte copy of page k; dir_pages_.push_back(new);
++global_depth_; ++num_doublings_; SaveMeta();
```
After doubling, entry `i` and entry `i + 2^g` point to the same bucket: no key moves, the directory
simply *can* distinguish one more bit now. While the directory fits in one page (g <= 10) the copy is
within page 0; beyond that, whole pages are duplicated (cost grows with directory size). Measured in
`bench/results/hash_growth_2026-11-22.md` (uniform stream): the insert that doubled to depth 14
(16,384 entries) took 13.9 us, vs a p50 insert of 0.29 us.

## SplitBucket (line 190)
```cpp
old bucket at entry index, local depth d
if (d == global_depth_) DoubleDirectory();       // directory cannot tell the halves apart yet
new bucket with depth d+1; old bucket depth = d+1
for each key in old: if ((hash >> d) & 1) move to new; else keep (compacting in place)
Release both guards
low_bits = index & ((1 << d) - 1); step = 1 << d;
for (i = low_bits; i < DirectorySize(); i += step) if ((i >> d) & 1) SetBucketAt(i, new_pid);
```
- Keys are split by **bit d** (the first bit they do not already share).
- **Repointing:** the entries that pointed to the old bucket are exactly those whose low d bits equal
  `low_bits`: `low_bits, low_bits + 2^d, low_bits + 2*2^d, ...`. Of those, the ones with bit d = 1 now
  point to the new bucket. **Get this wrong** (e.g. repoint only `index`) and some entries would still
  point to the old bucket for keys that moved: lookups would miss keys that are in the table. The
  invariant checker (2^(g-d) pointers per bucket, keys match their entries' low bits) catches it.
- Note `index` was computed before a possible doubling; its low d bits are unchanged by doubling, so
  `low_bits` is still right.

## Stats (line 253)
Walks every directory entry, counting each distinct bucket once (`std::unordered_set` of page ids).

## Performance in context (measured, project3, `bench/results/lookup_2026-11-22.md`, 1M keys, shared VM)
| | per lookup |
|---|---|
| `std::unordered_map` with the same mixing hash (warm) | 59.1 ns |
| extendible hash (warm, 0 pool misses) | 324.1 ns |
| B+ tree (warm) | 509.0 ns |
| extendible hash, cold pool, OS cache dropped | 14,239 ns |

The ~5.5x gap to `unordered_map` is the price of going through the buffer pool (hash-map lookup in the
page table, pin/unpin, replacer bookkeeping) twice per lookup, not of the hashing itself.

## Interview angles
- "Extendible vs linear hashing?" Extendible doubles a directory and splits the overflowing bucket;
  linear hashing has no directory and splits buckets in round-robin order, tolerating temporary overflow
  chains. Both grow incrementally.
- "When does a hash index beat a B+ tree?" Equality lookups only (2 page reads vs height+1); it cannot do
  ranges or ordered scans. Postgres has hash indexes but B-trees are the default for this reason.

## M2 note
Logic unchanged. With 512 directory entries per page (was 1024), the directory spans more than one page
from global depth 10 (was 11); `GrowsPastOneDirectoryPage` still covers the page-copy branch. The max
depth is 18, and `UnsplittableBucketThrowsAtMaxDepth` now stops there.

## M3 changes
- `Find` (line 95): shared directory latch + read latch on the bucket.
- `Remove` (line 109): shared directory latch + write latch on the bucket.
- `Insert` (line 134): in a loop, first shared directory latch + bucket write latch; if the bucket is full,
  release BOTH, take the directory latch exclusively, recompute the bucket and **re-check it is still full**
  (another thread may have split it while we held nothing), split if so, retry. The re-check is the classic
  pattern after upgrading a lock by "release, then reacquire stronger": anything may have changed in between.
- `SplitBucket`, `DoubleDirectory`, `SaveMeta`, `Stats` run under the directory latch and use latched guards.