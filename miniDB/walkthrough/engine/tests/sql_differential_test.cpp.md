# Walkthrough: `engine/tests/sql_differential_test.cpp` (M6)

**The idea.** Do not predict answers by hand: generate random data and random queries, and compute the
right answer with a completely separate, obviously-correct implementation (loops over vectors, its own
three-valued logic, its own sort with NULL rules, its own join). Any difference is a bug in one of them.

- Generator: predicates over `a` (int), `b` (BETWEEN), `s` (strings incl. '' and prefixes), IS [NOT] NULL,
  `id` ranges, nested AND / OR / NOT up to depth 3, NULL constants.
- Four query shapes: ids in order, COUNT(*), ORDER BY a column (ASC/DESC, ties broken by id) + LIMIT, join
  with conditions on both sides (either table first in FROM).
- With indexes (5 of them) and without; plus random UPDATE / DELETE applied to both DB and model.
- `MINIDB_SQL_SEED` shifts the seeds for long runs: 40 seeds x ~900 queries passed.

**It found a real bug on its first run:** `a < -6` through the index on (a, b) returned the rows with NULL
`a`, because an upper-bound-only range started at the beginning of the index, where NULLs sort.
Mutations caught: strict `>` as `>=`, DESC ignored, the batch resuming at (not after) the last key.
