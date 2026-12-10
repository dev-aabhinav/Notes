# `apps/api/src/scripts/bench-booking.ts`

## Purpose
`npm run bench:booking -- --requests 100,500 --rounds 5 --pool 20`:
the one-slot **booking storm**. N simulated patients try to hold the same slot
at once, for each strategy. Results go to `bench/results/<date>-booking-strategies.json`.

## How it stays honest
- Separate `medislot_bench` database (created + migrated by the script); dev data untouched.
- Simulated users are clearly labelled `loadtest.N@example.com`.
- A **fresh slot per storm**, so every run starts from the same state.
- **Warm-up** storm per strategy, not recorded (cold connections/caches would
  penalise whichever runs first).
- Strategies **interleaved** within each round, so background noise hits all equally.
- Correctness is checked **from the database** after each storm (count of
  unreleased holds), not from the script's own counters.
- Records machine, Node, Postgres version, pool size, command and every run's raw numbers.

## What it measures
- Per-request latency (call → settle, including waiting for a pool connection),
  p50/p95/p99/max; wall time and throughput (N / wall).
- Outcome counts: success / unavailable / conflict / error, plus total attempts (retries).

## Limits (stated in the record)
DB level only (no HTTP/Express), one slot with 99%+ losers (worst case),
client and Postgres on the same 4-vCPU machine, pool fixed at 20. HTTP and
mixed-traffic numbers are M7.

## Percentile
p95 = the latency 95% of requests were at or below. Computed from the sorted
list: `sorted[ceil(0.95 × n) − 1]`.
