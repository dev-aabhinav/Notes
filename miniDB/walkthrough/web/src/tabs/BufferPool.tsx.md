# Walkthrough: `web/src/tabs/BufferPool.tsx` (M8)

**Library analogy.** The reading desk seen from above: 1,024 spots, each empty or holding a box, coloured by what
kind of box; a dot on boxes with unsaved notes (dirty), a ring on boxes someone is holding right now (pinned). A
spot flashes when its box is sent back to the basement (evicted).

- `usePoll(load, ms)`: a small custom hook: fetch now and every `ms` while the tab is shown; the cleanup stops it
  and an `alive` flag ignores answers that arrive after the tab closed.
- Frames from `/api/bufferpool` every second; counts per kind in the legend (the numbers behind the picture).
- Eviction flashes from the live feed's `evict` events (`b` = frame).
- **Hit-rate chart**: per second, over a fixed 60 s axis, from the live history (every 4th tick = 1 s). A second with
  no page requests is a gap, not 0% (no requests is not "all misses").
- **Log tail** from `/api/wal`: newest first; `✓` durable, `…` and a text label for records still only in memory.
