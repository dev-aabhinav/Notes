# Walkthrough: `engine/src/lru_k_replacer.cpp`

Read `lru_k_replacer.h.md` first.

## Constructor (line 8)
Allocates one empty history deque and one evictable flag per frame. `k == 0` is rejected: "0th most
recent access" is meaningless. With `k == 1`, LRU-K degenerates into plain LRU by *access* time (the
random test checks k = 1, 2, 3).

## KeyOf (line 23): the ordering key
```cpp
const auto& h = history_[frame_id];
return {h.empty() ? 0 : h.front(), frame_id};
```
The deque holds at most K times, oldest first, so `front()` is exactly what we need in both cases:
- fewer than K accesses: the *earliest* access (tie-break among "infinite" frames),
- K accesses: the K-th most recent access.
**C++ feature: brace initialisation of the return value** builds the `std::pair`.

## InsertCandidate / EraseCandidate (lines 31, 36)
```cpp
(HasKAccesses(frame_id) ? at_least_k_ : fewer_than_k_).insert(KeyOf(frame_id));
```
The conditional operator picks *which set* (both are `std::set<Entry>`, so the result is a reference
to one of them), then inserts. Compact, but read it twice.

**Invariant:** a frame is in exactly one set iff it is evictable, and its entry equals its *current*
`KeyOf`. Everything else in this file exists to keep that true.

## RecordAccess (line 41): the subtle one
```cpp
if (evictable_[frame_id]) EraseCandidate(frame_id);   // 1. remove using the OLD key
auto& h = history_[frame_id];
h.push_back(++clock_);                                 // 2. record the access
if (h.size() > k_) h.pop_front();                      //    keep only the last K
if (evictable_[frame_id]) InsertCandidate(frame_id);   // 3. re-insert with the NEW key
```
**Why erase before changing the history?** `std::set::erase(key)` finds the entry by its key. If we
changed the history first, `KeyOf` would compute the *new* key, the old entry would not be found, and a
stale entry would stay in the set forever. Later `Victim()` could return a frame that is pinned: the
buffer pool would overwrite a page someone is using. This ordering is the most important detail in the
file, and the brute-force random test is what proves it.

In the buffer pool, `RecordAccess` is called while the frame is pinned (evictable = false), so steps 1
and 3 are usually skipped; the test `AccessWhileEvictableReorders` covers the case where they are not.

## Pin (line 61) / Unpin (line 72)
Pin: if evictable, erase from its set, mark not evictable, decrement the count.
Unpin: if not evictable, mark evictable, increment, insert. Both are idempotent (calling twice is safe).

## Victim (line 83)
```cpp
std::set<Entry>& from = !fewer_than_k_.empty() ? fewer_than_k_ : at_least_k_;
if (from.empty()) return std::nullopt;
frame_id_t victim = from.begin()->second;    // smallest key = oldest
from.erase(from.begin());
evictable_[victim] = 0; --evictable_count_;
history_[victim].clear();                    // frame will hold a different page
```
`set.begin()` is the smallest element: O(1) to read (O(log n) amortised to erase). Clearing the
history is required: the next page loaded into this frame is a different page and must not inherit
the old page's popularity.

## Forget (line 102)
`Pin` + clear history. Used by `BufferPoolManager::DeletePage`.

## Complexity
O(log n) per operation (set insert/erase), plus O(1) deque operations. Per frame memory: a deque
(which allocates a chunk) plus up to two set nodes. Heavier than LRU's 9 bytes per frame, which is the
price of resisting scans.

## Tests (`lru_k_replacer_test.cpp`)
| Test | What it proves |
|---|---|
| `FramesWithFewerThanKAccessesGoFirst` | the "infinite distance" rule beats recency |
| `AmongSingleAccessFramesOldestGoesFirst` | tie-break by first access |
| `OrderedBySecondMostRecentAccessNotLastAccess` | the difference from LRU |
| `PinnedFrameIsNeverAVictim` | pin removes the candidate |
| `AccessWhileEvictableReorders` | the erase-before-update ordering |
| `VictimAndForgetClearHistory` | history reset on reuse / delete |
| `MatchesBruteForceOnRandomOps` | 100,000 random ops for k = 1, 2, 3 vs an O(n) scan-everything model |
| `SequentialFloodingTest.ScanFlushesHotPagesUnderLRU` | 8-frame pool, 4 hot pages read twice, 30-page scan: **4** hot misses afterwards under LRU |
| `SequentialFloodingTest.HotPagesSurviveScanUnderLRU2` | same workload: **0** hot misses under LRU-2 |
| `SequentialFloodingTest.PoolContentsCorrectWithLRU2` | 50,000 random reads/writes through an 8-frame LRU-2 pool keep every page's contents correct |

## Interview angle
"Why is LRU bad for databases?" Sequential flooding. "Fixes?" LRU-K (what I built), 2Q (an O(1)
approximation), a separate scan ring buffer (Postgres uses a small ring for large sequential scans),
or InnoDB's midpoint insertion (new pages enter the middle of the LRU list, not the head).
