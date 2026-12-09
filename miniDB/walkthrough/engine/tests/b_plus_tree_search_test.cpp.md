# Walkthrough: `engine/tests/b_plus_tree_search_test.cpp`

Tests **search only**, independently of `Insert`: trees are built by hand, bottom-up, by `BuildTree`.
If insert had a bug, these tests would still isolate whether search is correct.

## Node-level tests (no pool)
`LeafNode leaf; leaf.Init();` on the stack (a 4 KB struct; fine).
- `CapacitiesMatchTheMath`: 255 / 340, both structs exactly 4096 bytes.
- `LeafLowerBoundAndLookup`: before all keys, exact match, between keys, past the end (index 3 == size).
- `InternalChildIndexBoundaries`: below every separator -> 0; **equal to a separator goes right**;
  above every separator -> last child.

## BuildTree: a tree from sorted keys, bottom-up
```
level 0: cut the sorted keys into leaves of `leaf_fill` keys, link them via next_leaf
level 1+: group `fanout` nodes under a new internal node; its keys[i] = smallest key of child i
repeat until one node remains; write it into the header page as the root
```
`level` holds `(smallest key under the node, page id)` pairs, which is exactly the separator each parent
needs. `PageGuard prev` keeps the previous leaf pinned just long enough to set its `next_leaf`, then
`prev = std::move(guard)` hands over the pin (the old `prev` is released by the move assignment).

Like building a segment tree from its leaves. Real engines use the same idea for **bulk loading** (much
faster than inserting keys one by one, and leaves come out 100% full).

## Tree-level tests
| Test | Setup | Checks |
|---|---|---|
| `EmptyTree` | header only | `IsEmpty`, height 0, Find -> nullopt |
| `SingleLeafTree` | 100 keys, one leaf | height 1, first/last key, absent key |
| `ThreeLevelTreeFindsEveryKey` | 1000 even keys, 10 per leaf, fanout 10, **16-frame pool** | height 3; every even key found, every odd key absent, below-min and above-max absent; misses > 0 proves evictions happened mid-search |
| `FindTouchesHeaderPlusOnePagePerLevel` | same tree, 64 frames | hits + misses grows by exactly **1 + 3** for one Find: the cost model, measured |
| `NoPinsLeakedAfterSearches` | 2000 finds, then `NewPage` once per frame | all frames evictable |
| `TreeReopensFromHeaderPage` | build, destroy pool and disk manager, reopen by header id | height and lookups survive |
| `RandomQueriesMatchStdSet` | 5000 random keys in [-1M, 1M], leaf 7, fanout 5 (height >= 4), 20,000 random queries | matches `std::set`; negative keys included |

Odd node sizes (7, 5) in the last test avoid accidentally passing only for "nice" round numbers.

## M2 change
`CapacitiesMatchTheMath` now expects 254 / 339 and `sizeof(LeafNode) == 4088`, `sizeof(InternalNode) ==
4096` (4092 bytes of data plus 4 bytes of compiler padding; see `b_plus_tree_page.h.md`).
## M5
Node tests now build nodes in an `alignas(8)` page-sized buffer (the arrays live after the struct),
use `InsertAt` and encoded keys, and add `Int64KeyEncodingSortsNumerically` (INT64_MIN..INT64_MAX,
across zero) and capacity checks for other key sizes (32 bytes: 101; 256 bytes: 15).

## M8 changes
`SearchPathGoesFromRootToTheKeysLeaf`: see `b_plus_tree.cpp.md` (M8).
