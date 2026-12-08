# Walkthrough: `engine/tests/buffer_pool_manager_test.cpp`

Tests the buffer pool through its public API, using a real `DiskManager` and the disk manager's I/O
counters as evidence ("this hit did not read the disk"). Fixture: same per-test file naming as
`disk_manager_test.cpp.md`.

## Helpers
```cpp
void WriteMarker(Page* page, const std::string& text) { std::strcpy(page->GetData(), text.c_str()); }
std::string ReadMarker(Page* page) { return std::string(page->GetData()); }
```
A short string at the start of the page identifies which page's bytes we are looking at. Since
new pages are zeroed, the string is always null-terminated.

## Tests, grouped by the rule they enforce
Tiny pools (1-2 frames) make every eviction predictable.

**Hits and misses**
- `NewPageIsPinnedDirtyAndZeroed`: first page id 0, pin 1, dirty, 4096 zero bytes.
- `HitDoesNotTouchDisk`: a fetch of a cached page does not change `NumReads()`; hits = 1, misses = 0.

**Write-back**
- `DirtyVictimIsWrittenBackAndReadAgain`: 2 frames, 3 pages -> page 0 evicted and written; fetching it
  again is a miss that returns `"page-0"`.
- `CleanVictimIsNotWrittenBack`: 1 frame; after a flush, evictions of clean pages cost no writes.
  Exactly 2 writes total (one eviction of a dirty page, one flush).
- `DirtyFlagIsNotClearedByALaterCleanUnpin`: two users, one writes; the read-only unpin must not clear
  the flag (the `||` in `UnpinPage`).
- `DataSurvivesRestart`: destructor flush + reopen.

**Pinning**
- `PinnedPageIsNeverEvicted`: a pinned page keeps its bytes while others are evicted around it.
- `HitOnEvictablePageMakesItUnevictable`: the subtle one. Page 0 is evictable (pin 0) and LRU; it is
  fetched again (hit) and must leave the replacer, so the next `NewPage` evicts page 1 instead.
- `PinCountTracksMultipleUsers`: two fetches = pin 2; one unpin still blocks eviction.

**Failure modes**
- `AllPinnedFailsFastWithoutLeakingPageIds`: `NewPage` throws `BufferPoolFullError` and the disk page
  count is unchanged (frame obtained before page id).
- `FetchFailsFastWhenAllPinned`: the miss path throws too.
- `UnpinErrorsReturnFalse`: double unpin, unknown page.
- `DeletePageOnlyWhenUnpinned`: pinned delete refused; unpinned delete frees the frame with no write-back.

**Stress**
- `ContentsCorrectUnderHeavyEviction`: 200 pages, 8 frames, 50,000 random fetches with 1-in-3 writes,
  every read checked against a `std::map` of expected contents; finally asserts misses > 0 to prove
  eviction actually happened (a test that never evicts would prove nothing).

## Why this file matters for M2 and M3
Every future change to the pool (WAL rule, latches) must keep all of these green. The stress test is
also the template for the multi-threaded stress test in M3.
