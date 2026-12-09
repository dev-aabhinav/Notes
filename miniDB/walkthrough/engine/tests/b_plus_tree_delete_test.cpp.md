# Walkthrough: `engine/tests/b_plus_tree_delete_test.cpp`

Covers `Remove` (every rebalancing shape) and the range iterator.
Most whiteboard tests use **leaf_max = internal_max = 3**, so min leaf = 2 keys and min internal = 2
children: one delete is enough to trigger underflow.

## Whiteboard shapes
| Test | Before -> after | Mechanism |
|---|---|---|
| `RootLeafCanEmptyCompletely` | [1 2 3] -> [] -> empty tree -> usable again | root leaf may go below half; empty tree frees the root |
| `WhiteboardLeafBorrowFromRight` | (30) [10 20] [30 40 50] -> (40) [20 30] [40 50] | borrow first key of right; separator updated |
| `WhiteboardLeafBorrowFromLeft` | (30) [10 15 20] [30 40] -> (20) [10 15] [20 30] | borrow last key of left; separator = new first key |
| `WhiteboardLeafMergeAndRootCollapse` | (30) [10 20] [30 40] -> [20 30 40] | merge; root with 1 child collapses; height 2 -> 1 |
| `WhiteboardInternalMergePullsSeparatorDown` | 3 levels -> (50 70) [20 30 40] [50 60] [70 80] | leaf merge cascades; internal merge pulls 50 down; root collapses |
| `WhiteboardInternalBorrowRotatesThroughParent` | with 90, 100 added: root (70), children (50) and (90) | internal borrow: 50 comes down, 70 goes up |

## Randomized: `RunMixedWorkload(tree, bpm, seed)`
1. 4,000 random inserts (keys 0..6000).
2. 40,000 operations, 50/50 insert/remove, each result compared with `std::map`
   (`truth.erase(k) == 1` is "the map had it"); full invariant check every 2,000 operations.
3. A full iterator scan must equal the map exactly, in order (keys and values).
4. Delete **everything** in random order, checking invariants every 500 deletes; the tree must end
   empty with height 0.

Run twice: `MixedWorkloadTinyNodesMatchStdMap` (3/4) and `MixedWorkloadSmallestNodesMatchStdMap`
(2/3: min leaf = 1 key, so nearly every delete rebalances).

## Real node sizes and resources
- `RealNodeSizesDeleteHalfThenAll`: 100k keys (height 3), delete evens, check, delete odds -> empty.
- `DeletesWorkWithATinyPoolAndLeakNoPins`: 4 frames (parent + node + sibling + header), 667 deletes,
  then every frame evictable.

## Iterator
| Test | Checks |
|---|---|
| `IteratorOnEmptyTreeIsInvalid` | `Begin()` and `Begin(42)` invalid |
| `BeginFindsFirstKeyAtOrAfterLo` | below min, exact, between leaves (hop), last key, past the end |
| `RangeQueriesMatchStdMap` | 300 random `[lo, hi)` ranges up to ~50k wide over 50k keys: count and sum equal `std::map`'s |
| `FullScanHoldsOnePinAtATime` | **3-frame pool**, 1000 keys: full scan works (one pin at a time) and leaves every frame free |

## Bugs these tests have the best chance of catching
- wrong separator after a borrow (checker's `[low, high)` bounds fail),
- broken leaf chain after a merge (`CheckLeafChain` or the full-scan comparison fails),
- separator not pulled down in an internal merge (keys become unreachable: `Find` mismatches),
- pin leaks on rebalancing paths (tiny-pool tests throw).

## M3 changes
- `DeletesWorkWithASmallPoolAndLeakNoPins`: 24 frames. A pessimistic remove can hold the header, every
  unsafe ancestor and a sibling per level (about 2 x height + 1); this tree is 10 levels deep (measured).
- `FullScanHoldsOnePinAtATime` became `FullScanNeedsAtMostTwoFrames`: pin all frames but two with our own
  pages, then scan. A scan holds at most 2 pins (parent + child on the way down; current + next leaf
  while moving right), so it must still work.