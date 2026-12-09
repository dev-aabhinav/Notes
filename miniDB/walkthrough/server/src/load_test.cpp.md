# Walkthrough: `server/src/load_test.cpp` (M8)

## The private table (line 20)
`v_lt_items`: the `v_` prefix makes it invisible to visitors (the same rule that hides one visitor's tables from
another) and dropped at the next server start. "lt" contains letters that are not hex digits, so no visitor's
random prefix (`v_` + 8 hex digits + `_`) can ever equal it.

## `WorkerLog` (line 25): measuring without disturbing
Each worker appends its latencies to its *own* vector under its *own* mutex. The runner takes each mutex four
times a second to swap the data out. A single shared vector would make four threads fight over one lock on every
statement (about 10,000 times a second), and the measurement would slow down what it measures.

## `Percentile` (line 34)
`std::nth_element` puts the k-th smallest element at position k in linear time (on average), without sorting
everything. p50 = index `0.5 * (n - 1)`, p99 = index `0.99 * (n - 1)`.

## `Start` (line 66)
Refuses while running or cooling down; resets `Status`; starts the runner. Same shape as `CrashLab::Start`.

## `Run` (line 95)
1. The number of users comes from statistics (ids are 1..rows in the seed data).
2. `mixed`: drop and recreate the private table with a UNIQUE index (an insert updates the heap and the index:
   the realistic cost).
3. Workers loop until `stop`. `inserts_left.fetch_sub(1) > 0` (line 126) caps inserts across all threads
   without a lock: each thread takes one "ticket"; once they are gone, the would-be insert becomes a read.
   Insert ids come from another atomic counter, so they never collide.
4. Every statement is timed with `steady_clock` around `Session::Execute`.
5. The runner (line 170) uses `sleep_until(window_end)` rather than `sleep_for(250 ms)`: the time spent
   collecting does not push later windows back (no drift).
6. After the duration: `stop`, join, add what finished after the last window to the totals.
7. Pool hits/misses during the run are differences of the pool's counters (other visitors' activity included:
   it is a shared engine).

## Measured (`bench/results/loadtest_2026-12-09.md`)
See the M8 summary. The first runs showed that **every read-only SELECT forces a log flush (fsync)**:
autocommit writes BEGIN and COMMIT records even for transactions that wrote nothing. Measured: 20 SELECTs =
20 fsyncs, 40 log records. Planned fix in M9.

## Edge cases
- `std::uint32_t` latencies cap at about 71 minutes: plenty.
- Statement errors are counted (`errors`), never thrown: a failing run still reports.
- Server shutdown during a run: `~LoadTest` waits for it (at most 5 s).

## C++ features first used here
- **`std::this_thread::sleep_until`**: sleep to an absolute time point.
- **`std::nth_element`** was introduced in M3 (`bench_concurrency`); here it serves percentiles on live data.
