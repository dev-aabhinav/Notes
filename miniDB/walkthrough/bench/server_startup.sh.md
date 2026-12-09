# Walkthrough: `bench/server_startup.sh` (M7)

Measures what the first start of `minidb_server` costs: time from launch until `/api/health` answers
(seeding included), the size of the data file and log it leaves, and a second start on the same data.

- `set -euo pipefail`: stop at the first failing command, treat unset variables as errors, and let a failure
  anywhere in a pipeline fail it.
- `wait_healthy` polls every 50 ms, so times are accurate to about 0.05 s.
- `kill -TERM` + `wait`: a clean shutdown (checkpoint), so the second start has no recovery to do.
- Each run uses a new directory and deletes it afterwards (each leaves about 1.6 GB).

Result: `bench/results/server_startup_2026-12-09.md`: first start 5.6-6.4 s, later starts ~0.06 s,
11 MB data file, 1.59 GB log.

## M9 changes
A background sampler records the log file's size every 50 ms during the first start and reports the peak (a small
disk must hold the peak, not the final size). It stops when the server answers `/api/health`.
