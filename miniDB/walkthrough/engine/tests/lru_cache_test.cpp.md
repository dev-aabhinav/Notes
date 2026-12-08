# Walkthrough: `engine/tests/lru_cache_test.cpp`

Tests the standalone textbook `LRUCache<K, V>` (not used by the engine; see `lru_cache.h.md`).
Uses plain `TEST` (no fixture: no files to manage).

| Test | Scenario | Checks |
|---|---|---|
| `MissOnEmptyCache` | `Get(1)` on empty | `std::nullopt` |
| `PutThenGet` | 2 puts, capacity 2 | both found, size 2 |
| `EvictsLeastRecentlyUsed` | put 1,2,3 into capacity 2 | 1 evicted, eviction counter 1 |
| `GetRefreshesRecency` | put 1,2; get 1; put 3 | 2 evicted, not 1 |
| `PutExistingKeyUpdatesAndRefreshes` | put 1,2; put 1 again; put 3 | value updated, 2 evicted, size stays 2 |
| `CapacityOne` | the smallest legal cache | every new key evicts the previous |
| `ZeroCapacityThrows` | constructor | `std::invalid_argument` (the extra parentheses in `EXPECT_THROW((LRUCache<int,int>(0)), ...)` stop the macro from splitting on the comma in the template arguments) |
| `MatchesBruteForceOnRandomOps` | 200,000 random get/put, 40 keys, capacity 16 | identical results to a brute-force model |

## The brute-force model pattern (used in many test files)
```cpp
class BruteLRU { std::vector<std::pair<int,int>> items_; ... };   // front = newest, O(n) per op
```
An implementation so simple it is obviously correct, run side by side with the fast one on the same
random operations. Any difference fails with the operation number (`<< "op " << i`). The random generator
is seeded (`std::mt19937 rng(12345)`), so a failure reproduces exactly on every run: **deterministic
tests**, required for CI.

Key range 40 vs capacity 16 makes evictions frequent, so the eviction path is exercised thousands of times.
