# `web/e2e/watch-abr.mjs`

## What this file is for (plain English first)
A dress rehearsal with a real audience member. A real Chromium opens the
watch page and plays a processed video through the local cinema (edge).
Then we **slow down the delivery van** (network throttling) and check that
the projectionist switches to blurrier reels **without the film stopping**,
and switches back up when the road clears. A second audience member then
arrives, and we check their reels come from the cinema's shelf (cache HIT),
not from the vault.

```mermaid
gantt
    dateFormat ss
    axisFormat %S s
    section Viewer 1
    Phase A unthrottled (20 s)         :a, 00, 20s
    Phase B 600 kbps (until ≤360p shown, max 100 s) :b, after a, 40s
    Phase C throttle removed (40 s)    :c, after b, 40s
    Manual 240p, seek preview, stats   :d, after c, 15s
    section Viewer 2
    Fresh browser, count edge HITs     :e, after d, 10s
```

## Concepts introduced here
- **End-to-end (e2e) test**: drives the real system (browser, web server,
  API, edge, storage) like a user. Slow, so it is not in CI yet. Run by
  hand; results are saved in `bench/results/`.
- **Chrome DevTools Protocol (CDP)**: the low-level channel Playwright uses.
  `Network.emulateNetworkConditions` makes this browser's requests behave
  like a slow link (600 kbps, 40 ms latency). It shapes the browser, not a
  real network, and the results are labelled as such.
- **Rebuffering / stall**: playback stops because the buffer ran dry
  (`waiting` event after playback started). The main quality-of-experience
  metric for streaming.
- **Adaptive wait ("until" predicate)**: wait until a condition holds, up
  to a limit, instead of a fixed sleep. The time for the screen to change
  depends on how much was buffered, so a fixed 75 s window was flaky.
- **Assert vs report**: some behaviours are requirements (no stalls, ABR
  drops, ABR climbs); others are measurements (time back to 720p), which
  are printed, not asserted, so the test does not pretend to guarantee them.

## Block by block
- Header: how to run it, and what the throttling really is.
- `check(ok, what)`: logs PASS/FAIL and collects failures; exits 1 at the
  end if any failed.
- `watchMedia(page)`: records every `/videos/` response with status and
  `x-cache-status`.
- `openPlayer`: open `/watch/<id>`, wait for `data-testid="player"`, install
  a stall counter on the `<video>` (counted only after the first `playing`).
- `sample(page, label, seconds, until)`: once a second read
  `data-level` (on screen), `data-loading-level` (downloading),
  `currentTime` and stalls; stop early when `until` is true; log a timeline
  like `720p/360p@41.2`.
- Viewer 1: expects engine `hls.js`; a real click to start (autoplay rules);
  muted.
  - Phase A: time must advance; remember the top level reached.
  - Phase B: throttle; wait until the *screen* is ≤360p (max 100 s). Check
    ABR downloaded ≤360p (and log how soon) and the picture followed.
  - Phase C: unthrottle for 40 s. Check the loading level climbs above the
    throttled one. Report (don't assert) when it reached the top again. The
    comment explains why the climb is slow: hls.js's duration-weighted
    estimate keeps remembering the long throttled downloads.
  - No stalls across the whole run.
  - Manual 240p via the menu must show on screen within 15 s with
    `data-auto=false`, then back to Auto.
  - Hover mid seek bar: the preview's `background-image` contains
    `thumbs/sprite.jpg`.
  - Open Stats: the panel must show `Bandwidth estimate: <number> kbps|Mbps`;
    optional screenshot of the player.
  - Every media response for viewer 1 must be 200.
- Viewer 2: a fresh browser context (empty browser cache) plays 10 s; at
  least 80% of its segment responses must be edge `HIT`; its playlist cache
  statuses are logged.

## Recorded result (bench/results/2026-12-10-m5-watch-abr.md)
ABR to 480p 16 s after throttling and 360p after 28 s; picture ≤360p after
72 s (the buffered 720p had to play out first); back above 360p 8 s after
unthrottling; not back to 720p within 40 s; **0 stalls**; 0/4131 dropped
frames; viewer 1: 66 MISS; viewer 2: 18/18 segment HITs.

## What would break if removed
Nothing at runtime. But the ABR settings, the edge cache, CORS and the
FRAG event semantics would all be untested together. This test is what found
the default-buffer problem and the LEVEL_SWITCHED misunderstanding.
