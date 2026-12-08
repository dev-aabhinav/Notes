# Walkthrough: `engine/tests/extendible_hash_table_test.cpp`

## Helpers
- `ReadBucket(bpm, pid)` -> `{local_depth, std::set of keys}` (a set so order inside the unsorted bucket
  does not matter in comparisons).
- **`CheckTable(bpm, table, hash)`**, the invariant checker. For every directory entry i:
  1. the bucket's local depth `d <= g`;
  2. every key in the bucket has the same low `d` hash bits as `i`;
  3. each distinct bucket is pointed to by exactly `2^(g - d)` entries.
  Returns the total number of keys (each bucket counted once).
  Uses `EXPECT_` (not `ASSERT_`) because the function returns a value: GoogleTest's `ASSERT_` macros
  can only be used in functions returning `void`.

## Tests
| Test | What it proves |
|---|---|
| `HashFunctionTest.MixingHashSpreadsPatternedKeys` | keys `k * 1024`: identity hash puts all 8,000 in low-3-bit value 0; `HashKey` spreads them ~1000 per value (asserted 800..1200) |
| `EmptyTableHasOneBucketAndDepthZero` | initial shape |
| `InsertFindRemoveAndDuplicates` | basic API, duplicate rejected, value unchanged |
| `InvalidBucketSizeThrows` | 0 and 256 rejected |
| `WhiteboardDoublingAndSplitWithoutDoubling` | identity hash, bucket size 2: two doublings, then a split **without** doubling; exact bucket contents and depths; 2 doublings / 3 splits counted; invariants hold |
| `RandomInsertsAndRemovesMatchStdMap` | 60,000 ops (3/4 insert, 1/4 remove), bucket size 8 (many splits), vs `std::map`; invariants |
| `GrowsPastOneDirectoryPage` | 300,000 keys, real bucket size: depth > 10 so the directory spans > 1 page (the page-copy branch of `DoubleDirectory`); invariants |
| `IdentityHashBlowsUpDirectoryOnPatternedKeys` | 2,000 keys `k * 1024`: identity -> depth >= 13, mixing -> depth <= 5; prints the measured depths |
| `UnsplittableBucketThrowsAtMaxDepth` | bucket size 1, keys 0 and 2^20 under identity hash: throws at depth 19 instead of looping forever; existing data still readable |
| `SurvivesReopen` | reopen from the meta page id; keeps growing to 10,000 keys afterwards |
| `TinyPoolAndNoPinLeaks` | 5 frames, 20,000 inserts (bucket size 4: thousands of splits, many doublings), 6,667 removes; every frame evictable |

The whiteboard test is the one to reproduce in an interview: it shows both kinds of split and why a
bucket with `d < g` can split without touching the directory size.

## M2 change
Max global depth is 18 (was 19) and a directory page holds 512 entries (was 1024); test comments updated.
`GrowsPastOneDirectoryPage` still asserts depth > 10 and more than one directory page.