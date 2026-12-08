# Walkthrough: `engine/include/minidb/lru_k_replacer.h`

## What it is for
LRU-K replacement (O'Neil, O'Neil & Weikum, SIGMOD 1993), used with **K = 2**: evict the frame whose
**K-th most recent access is oldest**. Its job in miniDB: stop one big scan from flushing the hot pages.

**Analogy.** Plain LRU asks "when did someone last read this box?". A box glanced at once by a person
walking through the whole basement (a scan) looks just as "recent" as a box read every five minutes.
LRU-2 asks "when was the *second-to-last* time someone read it?". A box read only once has no such time
(infinitely long ago), so one-off boxes go back down first and the regulars stay.

## The rule, precisely
For each frame keep its last K access times (a logical clock that ticks on every access).
- **Fewer than K accesses** -> "infinite backward K-distance": evicted first; among those, the one whose
  first access is oldest goes first.
- **At least K accesses** -> ordered by the K-th most recent access time; oldest goes first.

Worked example (from `OrderedBySecondMostRecentAccessNotLastAccess`):
```
accesses: frame0 @t1, frame1 @t2, frame1 @t3, frame0 @t4
plain LRU (last access):     frame0 = t4, frame1 = t3   -> evict frame1
LRU-2 (2nd most recent):     frame0 = t1, frame1 = t2   -> evict frame0
```

## Data structure

```mermaid
flowchart TD
    H["history_[f]: deque of last <= K access times (oldest first)"]
    F["fewer_than_k_: std::set of (first access time, frame)"]
    A["at_least_k_: std::set of (K-th most recent time, frame)"]
    V["Victim(): smallest of fewer_than_k_ if not empty, else smallest of at_least_k_"]
    H --> F & A --> V
```
`std::set` is a balanced binary search tree (red-black tree): sorted, insert/erase/smallest in O(log n).
We need *sorted* order because an access can move a frame to any position, not just to one end (which is
why LRU's O(1) list trick does not work here). 2Q is the classic O(1) approximation; not needed here.

## Line by line

```cpp
class LRUKReplacer : public Replacer {
public:
    LRUKReplacer(std::size_t num_frames, std::size_t k = 2);
```
**C++ feature: default argument.** `LRUKReplacer(n)` means K = 2.

```cpp
    void RecordAccess(frame_id_t frame_id) override;
    void Pin(...) override; void Unpin(...) override;
    std::optional<frame_id_t> Victim() override;
    void Forget(frame_id_t frame_id) override;
    std::size_t Size() const override { return evictable_count_; }
```
Overrides `RecordAccess` (LRU ignored it) and `Forget` (must also wipe history).

```cpp
private:
    using Entry = std::pair<std::uint64_t, frame_id_t>;   // (ordering time, frame)
```
**C++ feature: `std::pair` ordering.** Pairs compare lexicographically: first by time, then by frame id.
So the set is sorted by time, and the frame id breaks ties and makes every entry unique (two frames
can never have the same time anyway, since the clock ticks per access, but it costs nothing).

```cpp
    Entry KeyOf(frame_id_t frame_id) const;
    bool HasKAccesses(frame_id_t frame_id) const { return history_[frame_id].size() >= k_; }
    void InsertCandidate(frame_id_t frame_id);
    void EraseCandidate(frame_id_t frame_id);
    std::size_t k_;
    std::uint64_t clock_ = 0;
    std::vector<std::deque<std::uint64_t>> history_;
    std::vector<std::uint8_t> evictable_;
    std::set<Entry> fewer_than_k_;
    std::set<Entry> at_least_k_;
    std::size_t evictable_count_ = 0;
```
- **Logical clock** (`clock_`) instead of wall time: deterministic, no system call, never goes backwards.
- **`std::deque`** (double-ended queue): push at the back, pop at the front in O(1); used as a
  fixed-size window of the last K times.

## Simplification vs. the paper (also in the code comment)
History is per **frame** and cleared at eviction. The paper keeps history for evicted *pages* for a
while ("retained information period") so a popular page that was evicted once comes back with its
history. Ours starts again at 1 access. Simpler, slightly less accurate; noted as a possible improvement.
