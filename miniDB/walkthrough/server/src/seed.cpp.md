# Walkthrough: `server/src/seed.cpp` (M7)

- `Must` (line 14): run SQL, throw if it failed. Seeding errors are bugs, so the server should stop loudly.
- `BatchInserter` (line 21): collects rows into one `INSERT ... VALUES (...), (...)` of 500 rows. One
  statement = one transaction = one commit fsync per 500 rows instead of per row.
- `Name` (line 41): pronounceable fake names from syllables (`"Laitash"`). No real names, no personal data.
- **Restartable (line 57).** The check is for the index created *last* (`products_id`). If it is missing
  but some tables exist, a crash interrupted an earlier seed: those tables are dropped and everything is
  seeded again. The first version checked for `users`, so a crash during the first start (seeding takes a
  few seconds) would have left partial data forever. Found while writing this walkthrough; covered by
  `SeedTest.AnInterruptedSeedIsRedone`.
- Line 67: `std::mt19937_64 r(20261209)`: a pseudo-random generator with a fixed seed, so the same sequence
  every time. (Here predictability is the goal; for tokens it would be a flaw, see `visitors.cpp.md`.)
- About 3% NULL cities and 2% NULL ages, so NULL handling is visible in the console.
- **Rows first, indexes after** (lines 91-96). Building an index over existing rows is one pass; inserting
  rows into a table that already has six indexes would update every index per row (M5 measured 72k
  inserts/s with no index vs 16k with two).
- `ANALYZE` (line 97) so the planner has exact statistics, then a checkpoint (line 98) so the next start's
  recovery has nothing to replay.

**Measured cost** (`bench/results/server_startup_2026-12-09.md`, shared 4-vCPU VM): the first start takes
5.6-6.4 s and leaves an 11 MB data file and a **1.59 GB** log (byte-range page logging, ADR 0017; the log is
never truncated). Later starts take ~0.06 s. The log size is a deployment problem: see the M7 summary.

## M9 changes
A checkpoint every 20 batches (10,000 rows) and after each index. Each one truncates the log (nothing else runs
during seeding). Measured: the log's peak during the first start fell from 1.59 GB to ~385 MB; what remains is one
index build over 50,000 rows, a single transaction whose log cannot be cut until it commits.
