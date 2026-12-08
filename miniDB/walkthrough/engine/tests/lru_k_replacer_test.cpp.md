# Walkthrough: `engine/tests/lru_k_replacer_test.cpp`

Tests `LRUKReplacer` alone, then **sequential flooding through the real buffer pool**. Per-test table
in `lru_k_replacer.cpp.md`.

## Helpers
```cpp
void Access(LRUKReplacer& r, std::initializer_list<frame_id_t> frames) { for (f : frames) r.RecordAccess(f); }
```
**C++ feature: `std::initializer_list`**: lets you call `Access(r, {0, 1, 1, 0})` with a braced list,
which reads like the access sequence on a whiteboard.

## Brute-force model
`BruteLRUK` keeps the last K times per frame and, for `Victim`, scans every evictable frame for the
smallest key `(has K accesses ? 1 : 0, front of history)`: the "infinite distance" frames (0) sort first.
The random test runs **K = 1, 2, 3**, 100,000 operations each, with a weighted operation mix
(40% access, 20% unpin, 10% pin, 10% forget, 20% victim).

## Sequential flooding, end to end
```cpp
std::uint64_t HotMissesAfterScan(ReplacementPolicy policy, const std::string& path) {
    BufferPoolManager bpm(8, &dm, policy);           // 8 frames
    create 40 pages
    pages 0..3 fetched twice each                    // the hot set (2 accesses each)
    pages 10..39 fetched once each                   // the scan: 30 pages > 8 frames
    count misses when fetching 0..3 again
}
```
- **LRU: 4 misses.** The scan's 30 pages each became most-recent and pushed all hot pages out.
- **LRU-2: 0 misses.** Scan pages have 1 access ("infinite" distance) and evict *each other*; the hot
  pages with 2 accesses survive.

This small, deterministic test is the miniature of `bench/bench_flooding.cpp`, which measures the same
effect at 1M keys.

`PoolContentsCorrectWithLRU2` repeats the buffer pool's heavy-eviction correctness test with LRU-2, so
the different victim order cannot hide a write-back bug.
