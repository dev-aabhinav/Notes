# `web/e2e/views-analytics.mjs`

## What this file is for (plain English first)
A dress rehearsal with real browsers: a director uploads a film; two
separate audience members watch it; one comes back. Then it checks the
counts everywhere they show. These are **test views on a local database**,
never on a shared deployment.

## Concepts introduced here
- **Separate browser contexts = separate people**: each has its own
  cookies, so its own `sf_viewer` id.
- **Observing the protocol**: the script records heartbeat responses to
  see *when* a view counted (≈10 s into a 20 s clip) without guessing.
- **Measuring the flush delay**: poll the public API until the count
  shows, and log how long that took.

## Block by block
Arguments (clip, api binary for `make-admin`, screenshot dir); creator
signs up and uploads; viewer A watches (counted, all heartbeats 200);
time to reach the watch page; A rewatches (not counted); viewer B
(counted); page shows "2 views"; Trending first; dashboard totals, row,
chart, hover tooltip, table view; video page retention "From 3 watch
sessions"; phone viewport has no sideways overflow; no console errors.
17 checks; non-zero exit on any failure.

## Results
3 runs, 17/17 each (see `bench/results/2026-12-10-m7-views-analytics.md`
in streamforge).

## What would break if removed
Nothing checks that the browser, cookie, API, Redis, flusher, Postgres
and dashboard work together.
