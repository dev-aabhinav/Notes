# Walkthrough: `engine/tests/b_plus_tree_insert_test.cpp`

Uses `tree_test_util.h` (`ValueFor`, `TreeChecker`, node readers).

## Small cases
| Test | Checks |
|---|---|
| `FirstInsertCreatesLeafRoot` | empty -> height 1 |
| `DuplicateKeyIsRejectedAndValueUnchanged` | `Insert` returns false, old value kept, invariants hold |
| `InvalidSizeLimitsThrow` | leaf max 1, internal max 2, leaf max above physical capacity |

## Whiteboard shapes (exact node contents)
- `WhiteboardLeafSplitCopiesUp` (leaf_max 4): `(40) [10 20 30] [40 50]`. Proves the left half gets the
  bigger half and the separator is copied (40 is in both the root and the right leaf).
- `WhiteboardInternalSplitPushesUp` (leaf 2, internal 3, keys 1..7): root `(5)`, children `(3)` and `(7)`;
  5 appears in no internal child. Proves push-up. Diagram in `b_plus_tree.cpp.md`.

These two tests are the ones to redraw in an interview.

## Randomized
- `RandomInsertsTinyNodesMatchStdMap`: leaf 3 / internal 4, 20,000 random keys in [-50k, 50k] (about 9% of
  draws repeat an earlier key and must be rejected exactly when `std::map` rejects them). Full invariant check every
  2,000 inserts and at the end; height >= 6, so splits ripple through many levels and the root splits
  repeatedly. Then every key and 20,000 random queries are compared with the map.
- `AscendingDescendingAndRandomOrders`: real page-sized nodes, 100,000 keys in 3 orders. Ascending
  always splits the rightmost leaf, descending the leftmost: the two extremes of split positions.
  Height must be 3 in every case.

## Resource and persistence tests
- `InsertsWorkWithATinyPoolAndLeakNoPins`: **4 frames** (header + node + new sibling + spare), 3000
  inserts in a scrambled order (`(k * 7919) % 3001`: 7919 is prime, so this visits every residue once in
  a jumbled order). Proves splits never hold many pins; then every frame must be evictable.
- `TreeAndSizeLimitsSurviveReopen`: limits 5/6 are stored in the header; after reopening, inserts
  continue with the same limits and the checker sees 2000 valid keys.

## Measured property: leaf fill
`LeafFillAscendingVsRandom`, 200,000 keys:
- ascending inserts -> fill ~0.5 (asserted within 0.02): after a split, the left half is never touched
  again, so every leaf stays half full;
- random inserts -> fill between 0.62 and 0.76. The textbook figure for random inserts is ~69% (ln 2);
  the code comment records 0.742 measured in project3 at 200k keys. The test prints the measured values
  each run (`[measured] ...` line), and the bounds are deliberately loose so the test is not flaky.

Practical consequence: bulk-loading sorted data with plain inserts wastes half the space; real systems
either bulk-load bottom-up or use a split point biased to the right for ascending inserts
(e.g. SQLite and InnoDB detect sequential inserts).

## M3 change
`InsertsWorkWithATinyPoolAndLeakNoPins` became `InsertsWorkWithASmallPoolAndLeakNoPins` with 16 frames:
a pessimistic insert now holds the header, its unsafe ancestors, the leaf and new pages at once (about
height + 4 pages), not 4 pages as in M1. That is the honest cost of latch crabbing.