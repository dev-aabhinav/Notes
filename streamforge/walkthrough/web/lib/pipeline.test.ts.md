# `web/lib/pipeline.test.ts`

## What this file is for (plain English first)
Feeds the stage builder hand-made "snapshots" of a film in editing and
checks the director would see the right picture, especially for the rare
cases (a retry, a failure) that are hard to produce by hand.

## Concepts introduced here
- **Fixture builder**: `processing()` returns a complete, realistic
  response (encoding since 12:00:16, server time 12:00:20). Each test
  copies and tweaks it.
- **Compact assertion string**: `states(p)` gives
  `"upload:done queue:done download:done ... ready:pending"`, so one
  `expect` line shows the whole timeline.

## Block by block
1. *running encode*: the whole timeline string; upload 10 s and "10.0 MB";
   queue wait 2 s (12:00:10 → 12:00:12); probe detail "1280x720, 1:00";
   encode running 4 s with "240p · 360p · 720p · 42%"; no total yet.
2. *attempt died, retry wait*: job back to pending with `retryAt` 30 s
   ahead: queue shows "Attempt 1 of 5 failed; retrying in 30.0 s", encode
   (started, never ended, job not running) shows failed.
3. *failed video*: the end stage is "Failed" with the owner-facing reason
   ("video is 12m0s long; the limit is 10m0s"); encode failed.
4. *ready video*: `totalMs` = 50 s; a step with no recorded timing
   (thumbnails) still shows done because the video is ready.
5. *still uploading*: upload active for 20 s, everything else pending.
6. `isTerminal`: true only for ready, failed, removed, abandoned.

## What would break if removed
The retry and failure displays would only be checked when something
actually broke in production.
