# `apps/api/src/scripts/bench-availability.ts`

`npm run bench:availability -- --seconds 15 --rounds 3 --concurrency 32 --writes 20`

## What it does
Same HTTP read load against the real API with `AVAILABILITY_CACHE=off` vs `on`.
- API started as a **child process** per run (load generator doesn't share its event loop).
- `<db>_bench` seeded with demo data; traffic labelled load-test.
- 32 closed-loop clients, random (doctor, day) from 56 keys, **deterministic** RNG
  (same sequence every run, fair comparison).
- **mixed**: 20 holds/s placed in the DB + the same invalidation the API does.
- Each run: reset holds, cold cache (`invalidateAll`), 3 s warm-up (discarded), 15 s measured.
- off/on interleaved per round, 3 rounds, medians. Writes JSON with machine,
  config, every run. The `.md` record (raw output + analysis) is written by hand from it.
- Hit rate counted client-side from the `X-Cache` header.

## Closed loop vs open loop (interview nuance)
Closed loop: each client waits for its answer before the next request, so a
slower server receives fewer requests (it measures capacity, not behaviour at a
fixed arrival rate). k6 in M7 can do fixed arrival rates.
