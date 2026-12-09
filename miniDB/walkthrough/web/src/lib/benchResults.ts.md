# Walkthrough: `web/src/lib/benchResults.ts` (M8)

The saved numbers the Performance tab shows. **Not live**: each was copied from a file in `bench/results/` (date,
command, machine, raw output) and the UI links to that file, so a reader can check every number. The LRU vs LRU-2
numbers are the "disk %" columns of `flooding_2026-11-22.md`, which are deterministic (both process runs agree).

**Rule:** when a benchmark is re-run, its numbers here are updated in the same commit as the new results file.
