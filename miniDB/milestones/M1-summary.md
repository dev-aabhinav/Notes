# M1 summary: understand the existing engine

## What was done and why
No new features. The goal was to be able to explain every line of the ported engine.
- **41 new walkthrough files** (46 in total with M0's build/CI ones): one per header, source, test,
  tool and benchmark file, under
  `walkthrough/` (mirroring the repo's paths).
- **Life of a Find / Insert / Remove** and **inside FetchPage** sequence diagrams added to
  `miniDB/docs/ARCHITECTURE.md` section 4 (every Mermaid diagram in both repos validated with the
  Mermaid parser).
- **`CPP_FEATURES.md`**: every C++ feature used, with where it is first explained.
- **Glossary** extended with B+ tree, hashing and benchmarking terms.
- **Comment-only code changes** in miniDB (no behaviour change, 103/103 tests still pass):
  removed 5 references to project3's milestone numbers (M3, M6, M9, M12), documented that LRU-K keeps
  history per frame (a simplification of the paper), and documented why `PageGuard::As<T>()` is safe.

## Reading order
1. `config.h` -> `page.h` -> `disk_manager.h/.cpp`
2. `replacer.h` -> `lru_cache.h` -> `lru_replacer.h/.cpp` -> `lru_k_replacer.h/.cpp`
3. `buffer_pool_manager.h/.cpp` -> `page_guard.h`
4. `b_plus_tree_page.h` -> `b_plus_tree.h` -> `b_plus_tree.cpp`
5. `hash_table_page.h` -> `extendible_hash_table.h/.cpp`
6. tests (start with `disk_manager_test.cpp.md` for GoogleTest), then `tree_test_util.h`
7. tools and benchmarks

```mermaid
flowchart BT
    C[config.h] --> P[page.h] --> DM[DiskManager]
    R[Replacer: LRU, LRU-2] --> BPM[BufferPoolManager]
    DM --> BPM --> G[PageGuard]
    G --> BT[B+ tree] & EH[Extendible hash]
```

## Things I found while reading (honest list)
| Finding | Impact | Action |
|---|---|---|
| Comments referred to project3 milestones (M3, M6, M9, M12) | confusing next to miniDB's milestones | fixed (comments only) |
| LRU-K history is per frame and wiped at eviction | slightly less accurate than the paper | documented in code and notes |
| `BufferPoolManager` builds the replacer before checking `pool_size == 0` | harmless | documented, not changed |
| `DiskManager` destructor does not fsync; allocated-but-unwritten pages are forgotten after restart | matters for crash recovery | input for M2 design |
| Freed disk pages are never reused | file only grows | documented limitation |
| Old notes (`index-engine.md`) quote range-scan speed-ups "2.7-3.3x / 24-46x", but the saved results file (`range_scan_2026-11-18.md`, one run) shows **3.12x** on 10-key ranges and **24.31x-40.02x** on 1,000+ key ranges | a number not backed by a saved file | walkthroughs now quote only the file; use those numbers |

## How to run it and its tests
```bash
cmake -B build -G Ninja && cmake --build build && ctest --test-dir build      # 103 tests
./build/tree_shape 1000000                                                    # tree shape
BENCH_VERBOSE=1 ./build/bench_lookup 1000000 5                                # point lookups
```

## Measured numbers you can quote (all from `bench/results/`, project3 runs, shared 4-vCPU KVM VM)
| Fact | Number | File |
|---|---|---|
| 1M random-order keys: height, leaves, internal nodes, leaf fill | 3, 5,700, 31, 0.688 | `range_scan_2026-11-18.md` |
| Warm B+ tree vs std::map range scan | 3.12x (10 keys) to 40.02x (1,000 keys) | `range_scan_2026-11-18.md` |
| Warm point lookup: unordered_map (mixing hash) / ext. hash / B+ tree | 59.1 / 324.1 / 509.0 ns | `lookup_2026-11-22.md` |
| Lookups needing disk during a full scan, 2,048-frame pool: LRU vs LRU-2 | 21.8% vs 10.2% | `flooding_2026-11-22.md` |

## 10 interview questions (with model answers)

**1. Walk me through what happens when the B+ tree looks up a key.**
Read the header page to get the root id. Fetch the root through the buffer pool, binary-search its
separators for the child, fetch the child, unpin the parent, repeat until a leaf, binary-search the leaf.
That is 1 + height page accesses (4 for a 1M-key tree), with at most two pages pinned at a time. A
`PageGuard` unpins each page automatically.

**2. What happens on a buffer pool miss when the pool is full?**
The replacer picks an unpinned victim frame. If it is dirty it is written back, its page id is removed
from the page table, then the wanted page is read into that frame, pinned, and recorded in the page
table and the replacer. If every frame is pinned, I throw `BufferPoolFullError` rather than wait,
because in a single-threaded engine nobody could ever unpin.

**3. Why does `UnpinPage` OR the dirty flag instead of assigning it?**
Several users can hold the same page. If one modified it and another only read it, the reader's
`dirty = false` must not erase the writer's `true`, or the change is lost on eviction. There is a test
for exactly that.

**4. What is a page guard and what bug does it prevent?**
An RAII object owning one pin: the destructor unpins, so pins cannot leak on early returns or
exceptions. It is move-only, because a copy would unpin twice. A leaked pin makes a frame unevictable;
enough of them and the pool is "full" with nobody using it. My tests use a 1-frame pool to detect any leak.

**5. Explain copy-up vs push-up.**
When a leaf splits, the first key of the new right leaf is copied to the parent and stays in the leaf,
because leaves must contain every key for range scans. When an internal node splits, the middle key moves
up and stays in neither half, because internal keys are only signposts.

**6. How does deletion keep the tree balanced?**
If a non-root node drops below ceil(max/2), it first tries to borrow one entry from a sibling (fixing the
separator in the parent), and otherwise merges with a sibling, removing a separator from the parent
(pulling it down for internal nodes). Merges can cascade up; if the root ends with one child, that child
becomes the root. The tree only changes height at the root, so all leaves stay at the same depth.

**7. Why LRU-2 and not LRU?**
A full scan touches every page once; under LRU each scanned page looks most recent and pushes out the hot
pages (sequential flooding). LRU-2 evicts pages with fewer than two accesses first, so scan pages evict
each other. Measured: during a full scan with a 2,048-frame pool, 21.8% of Zipfian lookups needed a disk
read under LRU versus 10.2% under LRU-2. The cost is O(log n) bookkeeping instead of O(1).

**8. How does extendible hashing grow without a full rehash?**
A directory of 2^g pointers indexes buckets by the low g hash bits. When a bucket overflows it splits on
the next bit; only if its local depth equals g does the directory double first, which copies pointers, not
data. So growth is one bucket at a time, and a lookup is always two page reads (directory and bucket).

**9. Your hash index was about 5.5x slower than `std::unordered_map`. Why, and is that bad?**
Measured 324 ns vs 59 ns per warm lookup with the same hash function. Both did the hashing; the difference
is two trips through the buffer pool per lookup (page-table lookup, pin, replacer update, unpin) plus a
linear scan of up to 255 keys. That is the price of being disk-backed: the in-memory map cannot survive a
restart or exceed RAM. Cold, both indexes are dominated by device reads.

**10. How do you know the B+ tree is correct, not just that tests pass?**
Three layers: whiteboard tests that assert exact node contents after splits, borrows and merges; a
checker that walks the whole tree and verifies every invariant (same leaf depth, occupancy, sorted keys
within parent bounds, intact leaf chain); and randomized tests with fixed seeds comparing tens of
thousands of operations against `std::map`, including deleting everything. Everything also runs under
ASan/UBSan in CI.

## 5 teach-back questions for you (answer in chat, no peeking)
1. In `FetchPage`, why is `replacer_->Pin(frame)` needed on a **hit**, and what concrete failure happens without it?
2. In `NewPage`, why is the frame obtained *before* `AllocatePage()`, and why is a new page marked dirty immediately?
3. Draw (in text) the tree after inserting 10, 20, 30, 40, 50 with leaf_max = 4, then explain why 40 appears twice.
4. In LRU-K's `RecordAccess`, why must the frame be erased from its set *before* its history changes? What would go wrong otherwise?
5. In extendible hashing, a bucket with local depth 1 sits under global depth 3. How many directory entries point to it, and what happens to the directory when that bucket overflows?
