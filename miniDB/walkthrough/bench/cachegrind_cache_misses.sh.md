# Walkthrough: `bench/cachegrind_cache_misses.sh`

Runs `cache_probe` under **valgrind cachegrind**, which simulates the CPU caches and counts every
instruction and cache miss. Reports instructions, L1 data misses and last-level data misses **per key**.

## Line by line
- `set -euo pipefail`: stop on any error (`-e`), on an unset variable (`-u`), and if any command in a
  pipe fails (`pipefail`). Standard safety line for bash scripts.
- `BIN=${BIN:-./build/cache_probe}`: default value unless the caller sets `BIN`.
- `--I1=32768,8,64 --D1=32768,8,64 --LL=8388608,16,64`: simulate a 32 KB 8-way L1, an 8 MB 16-way last
  level, 64-byte lines. Set explicitly because the VM reports an unrealistic 260 MB L3; simulating a
  typical laptop cache gives meaningful numbers.
- `--cachegrind-out-file=/dev/null`: only the summary on stderr is needed.
- Runs every (structure, workload, R in {0, 5}) combination, **4 at a time** (`wait -n` waits for any
  one background job to finish).
- `field()` extracts a total from the log with `grep` + `sed`; commas are removed so bash can do arithmetic.
- Per key = `(R5 - R0) / (5 x 1,000,000)`: the subtraction trick from `cache_probe`.
- Warns if any B+ tree run reported pool misses (it would no longer be a "warm" measurement).

**Simulated, not real:** cachegrind does not model the hardware prefetcher or out-of-order execution.
That is why the project3 analysis also needed `map_node_gaps` and `perf` on real hardware.
