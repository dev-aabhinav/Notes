# `playwright.config.ts`: browser end-to-end tests

## What this file is for
Configures Playwright: real Chromium, fake camera and microphone, and the two servers it must
start before the tests (the API and the Vite client).

## Concepts first used here

### End-to-end (e2e) tests vs unit tests
Unit tests replace the browser's WebRTC with fakes; they prove our logic, not that the browser
accepts our SDP or that media really flows. An **e2e test** drives a real browser against the
real servers, the way a user would. Slower and fewer, but the only proof the whole chain works.
Playwright is a library that controls browsers (click, type, read the page) and has a test runner.

### Two people = two browser contexts
A **browser context** is like a separate browser profile: own cookies and storage. Two contexts
in one browser are two independent users, which is what a call needs.

### Fake media devices
`--use-fake-device-for-media-stream` gives Chromium a synthetic camera (a moving test pattern)
and microphone (a beep); `--use-fake-ui-for-media-stream` and `permissions: ['camera',
'microphone']` accept the permission prompt automatically. So the tests need no hardware and
run in CI.

### `webServer`
Playwright starts each command, waits until its `url` answers, runs the tests, then stops them.
Every environment variable is listed here, so a developer's own `server/.env` is never used and
the run is the same everywhere. The database is `huddle_e2e` (in `e2e/env.ts`). `cwd` uses
`import.meta.dirname` (the folder of this file) so other configs, like the benchmark's, can reuse
this one from a different folder. `reuseExistingServer: false`: always fresh servers, which also
resets the API's in-memory rate limits each run.

### Environment switches
- `E2E_TURN_URLS`, `E2E_TURN_SECRET`: give the API a TURN server (the local coturn).
- `E2E_ICE_TRANSPORT_POLICY=relay`: passed to Vite as `VITE_ICE_TRANSPORT_POLICY`, which makes
  the browsers use **only** TURN relay candidates. If the relay doesn't work, the call can't connect.

### Other settings
`workers: 1` (one test at a time: the call tests share two pages, and timings stay honest),
`retries` 1 in CI only, `trace: 'off'` (traces cost CPU; turn on to debug), reporters: `list`
locally; in CI GitHub annotations plus an HTML report uploaded when a test fails.

## What would break if removed
- The fake-device flags: `getUserMedia` fails (no camera in CI), every call test fails.
- Explicit env: results would depend on whoever's `.env` is on the machine.
