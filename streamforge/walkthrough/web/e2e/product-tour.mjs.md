# `web/e2e/product-tour.mjs`

## What this file is for (plain English first)
A mystery shopper goes through the whole cinema as a brand-new director
would: signs up, delivers footage, watches the editing room's live board,
renames the film, finds it in the listings, watches it, visits the
director's page, tries some wrong doors, logs out, and finally checks
everything also works on a phone. Twenty-three checks; any failure exits
non-zero.

```mermaid
flowchart LR
    S[Sign up] --> U[Upload in studio] --> P[Sample pipeline<br/>twice a second] --> E[Edit description]
    E --> H[Home feed: first card] --> W[Watch: title, 0 views, plays, related]
    W --> C[Channel page] --> N[Not-found pages] --> L[Log out] --> M[iPhone 13 layout]
```

## Concepts introduced here
- **End-to-end (e2e) test**: a real browser against the real stack (API,
  worker with FFmpeg, Postgres, MinIO, nginx edge, Next production build).
  Not in CI because it needs the whole stack; run by hand, results saved in
  `bench/results/`.
- **Sampling a live UI**: reads every stage's `data-state` twice a second
  and records each state each stage was seen in, so it can assert "encode
  was seen running, then done" and "the percentage advanced".
- **Console errors as a test signal**: React and network errors in the
  console fail the run, even if the page looked fine. Only expected noise
  is allowed (the 401 from `/api/me` when logged out, the 404s of the
  not-found checks, aborted requests on navigation).
- **Device emulation**: `devices["iPhone 13"]` sets the viewport, pixel
  ratio, touch and user agent.
- **Layout assertions**: no sideways scroll (`scrollWidth - innerWidth <=
  0`), exactly one grid column (`gridTemplateColumns`).

## Block by block
1. Setup: args (video, API binary, optional screenshot dir), unique run id,
   `check()` that logs PASS/FAIL and collects failures, console and
   `requestfailed` listeners.
2. Sign up via the page; the header must show `@tour_<run>` at once
   (session refresh). `api make-admin` lets the account upload without an
   invite. Studio shows "No videos yet" (waited for, not raced).
3. Upload with a title; wait for the pipeline; sample until the last stage
   is not pending (5 min cap); checks: Ready reached, encode active→done,
   ≥2 different percentages, ≥7 stages with durations; logs the final
   timeline and total.
4. Studio details page: edit the description, wait for "Saved".
5. Home feed: first card is ours. Watch page: title, "0 views" (real
   count, not faked), the edited description, "Edit in studio", plays past
   2 s with `data-engine="hls.js"`, related ≥1.
6. Channel page lists it. Unknown video / channel / URL show their
   messages. Log out → "Log in" returns. No unexpected console errors.
7. iPhone 13: no overflow, one column; on the watch page waits for the
   dynamically loaded player and `readyState >= 2`, then checks the Play
   button is visible without hover.

## Bugs it found
- **A real M2 bug**: intermittent `net::ERR_FILE_NOT_FOUND` for a `blob:`
  URL. `readDuration` revoked the blob URL while the hidden `<video>` was
  still reading it. Fixed in `uploader.ts` (see its M6 changes).
- A black phone screenshot: the script took it before the separately
  loaded player chunk had arrived; now it waits for the player.
- Test races (empty state checked before the list loaded) and the
  expected 401 console line: fixed in the script.

## Results
Recorded run: 23 PASS; upload finished to ready 8.8 s (7.0-9.3 s across 9
runs that day). Streamforge `bench/results/2026-12-10-m6-product-tour.md`.

## What would break if removed
Nothing at runtime; but the frontend is only unit-tested in its pure
parts. This script is what proves the pages, API and pipeline work
together, on desktop and phone.
