# Walkthrough: `bench/crashlab_runs.sh` (M7)

What `POST /api/crashlab/run` does, in a loop, without the server: for each run, delete the lab database,
start `minidb_crashlab work`, wait until it reports committed transfers, sleep a random 300-1,500 ms, `kill -9`,
run `minidb_crashlab recover` in a new process, and count `verdict ok`.

- `RANDOM=${4:-1}`: assigning to bash's `RANDOM` seeds it, so the delays are reproducible for a given seed.
- `until grep -q "^committed [1-9]"`: the kill only happens once real transactions have committed.
- `kill -9 $pid; wait $pid`: SIGKILL, then reap (no zombie).
- Recovery times are collected and summarized (median, p99, max).
- `set -uo pipefail` without `-e`: one failed run must be counted and printed, not end the script.

Result: `bench/results/crashlab_runs_2026-12-09.md`.
