# `bench/call-setup.bench.ts` (+ `playwright.call-setup.config.ts`): call setup time

## What it measures
50 video calls in a row between two real Chromium browsers. For each call, timestamps are taken
**inside** the pages: Alice's click, Bob's card appearing, Bob's Accept click, both statuses
turning "Connected", both remote videos firing `playing`. From those: `ring`,
`acceptToConnected`, `acceptToVideo`, `clickToVideo`; then min, p50, p95, max (nearest-rank).

## Concepts first used here

### Measure where it happens
Polling from the test process ("is it connected yet?" every 100 ms) adds up to the polling
interval of error. Instead `installProbe` adds listeners in each page: a capture-phase `click`
listener, a capture-phase `playing` listener (media events don't bubble, but capture still sees
them), and a `MutationObserver` for the status text and the ringing card. Both pages run on the
same machine, so their `Date.now()` values are comparable.

### Percentiles (nearest-rank)
Sort the samples; p95 is the smallest value with at least 95% of samples at or below it. The
median (p50) is the typical case, p95 the bad-but-normal case. Averages hide outliers.

### Reading the result honestly
Everything runs on one machine over loopback: no real network delay, loss or NAT. So it measures
the software cost (signaling round trips, ICE checks, DTLS handshake, the video pipeline), not
what users on two networks see. The results file says so, and "real network" stays
"not measured yet". Results (2026-12-17): Accept → connected median 68 ms direct, 178 ms TURN-only;
"videos playing" ~240–280 ms and dominated by the browser's video pipeline, not the network.

### Reusing the e2e config
`playwright.call-setup.config.ts` spreads the base config (same servers and flags), points at
this file, and turns retries off: a benchmark must not silently retry.
