# `bench/endpoint-cost.sh`

## What this file is for (plain English first)
When the cinema gets slow, everyone in the queue waits the same, so the
**wait** does not tell you which kind of customer takes the longest at the
counter. This script lets **one kind of customer** in at a steady pace for
40 s and, during the middle 20 s, reads the **staff's time sheets**: how
much CPU time the records office (Postgres) and the front desk (API) used.
Divide by the number of customers: "each Trending visitor costs 11 ms of
records-office time". That is the number that found M9's bottleneck.

```mermaid
sequenceDiagram
  participant S as script
  participant K as k6 (ONLY=endpoint, RATE/s, 40 s)
  participant P as /proc
  S->>K: start in background
  S->>S: sleep 12 s (warm-up)
  S->>P: CPU ticks of postgres pids + api pid
  S->>S: sleep 20 s
  S->>P: CPU ticks again
  S->>K: wait
  S->>S: (ticks diff / CLK_TCK) / (rate x 20) = CPU per request
```

## Concepts introduced here
- **CPU time vs wall time**: `/proc/<pid>/stat` fields 14 and 15 are the
  user and system CPU time a process used, in clock ticks (`getconf
  CLK_TCK`, usually 100 a second).
- **Cost per request**: CPU seconds divided by requests. It does not depend
  on how busy the machine is, unlike latency.
- **Warm-up exclusion**: the first seconds include connection setup and
  cold caches, so they are skipped.

## Block by block
- Arguments: label (e.g. `before`), endpoint, rate (default 200).
- `ticks()`: sum of fields 14 + 15 over the given pids.
- k6 started in the background with `ONLY=$ep` (see `api-read.js`).
- Two samples 20 s apart, of every `postgres` process (`pgrep -x`) and the
  API's pid from `bench/.run/api.pid`.
- `awk` prints CPU seconds, percent of one core and ms per request; then the
  k6 summary lines. Everything is `tee`d to `bench/.run/cost-<label>-<ep>.txt`.

Lesson from M9: piping this script into `head -3` killed `tee` with SIGPIPE,
so the saved file lost its last lines. Run it without `head`.

## Tests
None automated; the M9 results come from it.

## What would break if removed
Nothing at run time. You would be back to guessing which endpoint is
expensive from latency, which under load is the same for all of them.
