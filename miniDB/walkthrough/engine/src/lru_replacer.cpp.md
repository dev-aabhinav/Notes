# Walkthrough: `engine/src/lru_replacer.cpp`

Read `lru_replacer.h.md` first (array-based doubly linked list).

## Constructor (line 8)
```cpp
LRUReplacer::LRUReplacer(std::size_t num_frames)
    : prev_(num_frames, kInvalidFrameId), next_(num_frames, kInvalidFrameId), in_list_(num_frames, 0) {}
```
`std::vector<T>(n, value)` creates `n` copies of `value`. All allocation happens here, once.

## CheckFrameId (line 14)
Rejects `frame_id < 0` or `>= num_frames`. The cast `static_cast<std::size_t>(frame_id)` is needed to
compare a signed int with the unsigned `size()` without a warning (and it is only done after the `< 0`
check, so a negative id cannot wrap to a huge unsigned number first: the `||` short-circuits).
**Without this check**, a bad id would write outside the vectors: memory corruption.

## LinkAtHead (line 22): insert at the most-recent end
```cpp
prev_[f] = kInvalidFrameId;   // nothing before the head
next_[f] = head_;             // old head comes after f
if (head_ != kInvalidFrameId) prev_[head_] = f;   // old head points back to f
else tail_ = f;               // list was empty: f is also the tail
head_ = f;
in_list_[f] = 1; ++size_;
```
Classic linked-list insertion; the `else tail_ = f` handles the empty-list edge case. **Forget it** and
the first Victim() after an empty list returns nothing even though one frame is evictable.

## Unlink (line 40): remove from anywhere
```cpp
frame_id_t p = prev_[f]; frame_id_t n = next_[f];
if (p != kInvalidFrameId) next_[p] = n; else head_ = n;   // f was head?
if (n != kInvalidFrameId) prev_[n] = p; else tail_ = p;   // f was tail?
prev_[f] = next_[f] = kInvalidFrameId; in_list_[f] = 0; --size_;
```
Four cases (middle, head, tail, only element) handled by the two `if/else`s. This is what makes `Pin`
O(1): we can remove a frame from the middle without searching, because its neighbours are stored by index.

## Unpin (line 64)
If already in the list: **no-op, keep the old position**. Why? The pool calls `Unpin` only when the pin
count reaches 0, but defensive callers might call it twice; moving the frame to the head on a duplicate
call would make it look recently used when it was not. Test `UnpinTwiceKeepsOriginalPosition`.

## Pin (line 75)
If not in the list: no-op (a pinned frame is "not a candidate" already). Otherwise unlink.

## Victim (line 86)
```cpp
if (tail_ == kInvalidFrameId) return std::nullopt;
frame_id_t victim = tail_;
Unlink(victim);
return victim;
```
The tail is the least recently unpinned frame. O(1). Returning it also *removes* it: the pool is about
to reuse that frame for a new page.

## Complexity
Every operation O(1), no allocations. Memory: 9 bytes per frame (two int32 + one byte).

## LRU's weakness: sequential flooding
A full scan touches every page once. Under LRU each scanned page becomes "most recent", so a scan
larger than the pool pushes out the hot pages that point lookups need. Measured in project3
(`bench/results/flooding_2026-11-22.md`, process run 1, pool = 2048 frames = 36% of a 1M-key tree):
during a full scan, **21.8%** of Zipfian lookups needed a disk read under LRU vs **10.2%** under LRU-2
(baseline before the scan: 13.2% vs 10.6%). LRU-2 is the fix (next file).

## Tests (`lru_replacer_test.cpp`)
| Test | What it proves |
|---|---|
| `EmptyHasNoVictim` | nullopt on empty |
| `VictimsComeOutInUnpinOrder` | FIFO by unpin time |
| `PinnedFrameIsNeverAVictim` | Pin removes from the middle |
| `PinHeadAndTailKeepsListConsistent` | Unlink's head and tail branches |
| `AllPinnedMeansNoVictim` | nothing evictable |
| `PinOfAbsentFrameIsNoop` | defensive no-op |
| `UnpinTwiceKeepsOriginalPosition` | no fake recency |
| `UnpinAfterPinBecomesMostRecent` | re-use moves to the head |
| `InvalidFrameIdThrows` | bounds checks |
| `MatchesBruteForceOnRandomOps` | 200,000 random ops vs a `std::list` reference, fixed seed 777 |

The brute-force comparison is the strongest test: an obviously-correct O(n) model checked against
the fast O(1) one after every operation, including `Size()`.
