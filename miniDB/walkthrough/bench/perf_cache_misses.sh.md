# Walkthrough: `bench/perf_cache_misses.sh`

Same measurement as the cachegrind script but with **real hardware performance counters** via
`perf stat`. Requires native Linux (most VMs, WSL2 and macOS do not expose the counters), and usually
`sudo sysctl kernel.perf_event_paranoid=1`.

## Line by line
- `REPEAT=3`: `perf stat -r 3` runs each command 3 times and averages.
- `R_HI=20` (not 5): the comment explains why. The two runs are separate processes; setup time varies
  by tens of ms between them, which swamped the difference for only 5 fast scans. 20 repetitions make
  the measured work dominate the noise.
- `EVENTS=...`: cycles, instructions, cache references/misses, L1d load misses, LLC load misses, dTLB
  misses, task-clock. Overridable when a CPU names events differently.
- `taskset -c 1`: pin to one core (less migration noise), if available.
- `perf stat -x,` prints CSV; the awk script sums values per event, including **hybrid CPUs** (Intel
  P-cores and E-cores report `cpu_core/...` and `cpu_atom/...` separately), and marks unsupported events
  (`<not supported>`) as `n/a`.
- `2>&1 > /dev/null`: perf writes its stats to stderr; this sends the program's stdout to /dev/null and
  perf's stderr into the pipe. (Order of redirections matters: `2>&1` first copies stderr to where stdout
  currently goes, the pipe; then stdout alone is redirected away.)
- `task-clock` is reported in ms by perf, converted to ns per key.

The README in `bench/` has the exact setup steps for a laptop.
