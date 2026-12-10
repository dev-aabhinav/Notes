# `web/e2e/upload-resume.mjs`

## What this file is for (plain English first)
The proof that resume works **in a real browser**: Playwright drives
Chromium through signup, invite redemption and an upload of a 60 MB
generated video; cuts the network a third of the way in; restores it; and
checks the upload finishes, sending only the parts that were missing.

**Concept: end-to-end (e2e) test.** Exercises the whole system the way a user
does: real browser, real Next.js server, real Go API, real Postgres, Redis
and MinIO. Slow and needs everything running, so it is run by hand (not in
CI yet), and the run is recorded in `bench/results/`.

**Concept: Playwright.** A library that controls real browsers from code:
click, type, wait for text, change network conditions. Installed globally in
the dev container, so the script loads it with `createRequire` instead of
making it a dependency of the web app.

## Steps
1. **Preconditions**: refuses files of 24 MiB or less (see "the invalid first
   run" below).
2. **Admin creates an invite**: signs up an admin through the API, promotes
   it by running the real `api make-admin` binary (`execFileSync`), creates a
   one-use invite. Unique names per run (`Date.now().toString(36)`).
3. **User signs up and redeems through the real pages**: `getByLabel`,
   `getByRole("button", {name})`: locating elements the way a user perceives
   them (labels, roles), which also checks the forms are accessible.
4. **Throttle to 2 MiB/s** via the Chrome DevTools Protocol
   (`Network.emulateNetworkConditions`), so the 60 MB upload lasts ~30 s
   and there is time to cut it.
5. **Count part PUTs** (`page.on("request")` for PUTs with `partNumber=`).
6. **Start** with `setInputFiles` on the hidden file input (`data-testid`).
7. **At ≥ 30% progress, cut the network**: CDP offline **and**
   `context.setOffline(true)` (which fires the browser's `offline` event).
8. **Wait for "Connection lost"** (the uploader retries with backoff first).
9. **Ask the API what storage holds** (from Node, which is not offline).
   Assert storage is **missing** parts: otherwise the test proves nothing.
10. **Restore**: first lift the CDP emulation, then `setOffline(false)`
    (order matters, see below). Expect "Uploading" again.
11. **Expect "queued for processing"**, no active uploads left, and at least
    as many part PUTs after reconnect as parts were missing.

## Two lessons from writing it
1. **The invalid first run.** With a 20 MB file (3 parts) and 3 parts sent at
   once, every part was already in flight before the cut. Chromium's offline
   mode blocks *new* requests but let those finish. The script printed PASS
   while testing nothing. I caught it because the timings were impossible
   (13 MB "uploaded" in 80 ms at 2 MiB/s). Fix: a file with more parts than
   the concurrency, and an assertion that storage is missing parts at the cut.
   Lesson: **a test that cannot fail is not a test**; check that it can fail.
2. **Order of restoring the network** exposed a real uploader bug: the
   `online` event fired while the CDP emulation still blocked requests, the
   resume failed, and the uploader waited for an `online` event that would
   never come again. Fixed in the uploader (15 s retry while offline) and in
   the script (restore in the right order).

## The recorded result
`bench/results/2026-12-10-m2-upload-resume-e2e.md`: storage held 3 of 8
parts at the cut; exactly 5 part uploads after reconnect; the stored object's
SHA-256 matches the source file; the video is `queued` with one transcode job.
