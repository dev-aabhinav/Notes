# `web/lib/upload/plan.test.ts`

## Concept: Vitest
A test runner for JavaScript/TypeScript (a modern Jest). `describe` groups
tests, `it` is one test, `expect(x).toBe(y)` / `toEqual` (deep equality, for
arrays) / `toMatch(/regex/)` / `toBeNull` are assertions. `npm test` runs
`vitest run` (run once and exit, as CI needs; plain `vitest` watches files).

## What is tested
- 20 MiB cuts into 8 + 8 + 4; the range of part 3 is [16 MiB, 20 MiB); an exact
  multiple keeps a full last part.
- `missingParts(5, [2, 4])` → `[1, 3, 5]`; nothing missing → `[]`.
- Backoff with a fixed "almost 1" random: 999, 1999, 7999 ms, capped at 29999
  for attempt 20; with random 0 → 0. Deterministic because `random` is injected.
- Fingerprint format; `Trip.MKV` → `video/x-matroska` (case-insensitive);
  `notes.txt` and `noext` → `null`.
- `checkFile` gives each error (type, empty, too large, NaN duration, too long).
- `formatBytes` for B, KB, MB.

8 tests, about 150 ms. They run in CI's web job.
