# `api/internal/httpapi/video_handlers_test.go`

## What this file is for (plain English first)
It checks the box office's rules: finished films are open to everyone,
unfinished ones only to their director, and a stranger can never tell
"hidden" from "doesn't exist".

## Concepts introduced here
- **Test helper that simulates another component**: `publish()` moves a
  video to `ready` exactly as the worker would (status `processing`, probe
  fields, then `FinishTranscode` with two renditions), without running
  FFmpeg. API tests stay fast and deterministic; the worker's own tests
  cover the real encoding.
- **Table of clients**: the same request is sent as an anonymous client and
  as a different logged-in user to prove both are refused.

## Block by block
- `publish(t, e, videoID)`: SQL update for the probe fields, then
  `store.FinishTranscode`. Uses `t.Helper()` so failures point at the
  calling test.
- `TestWatchReadyVideo`: sets `opts.MediaBaseURL = "https://media.test"`,
  uploads, publishes, then fetches anonymously with `http.DefaultClient`
  (no cookie jar). Checks the status, channel, width, duration,
  `publishedAt`, exact URLs and renditions; then fetches as the owner and
  expects `isOwner`.
- `TestWatchHiddenVideos`: the owner sees `uploading` with `playback ==
  nil`; anonymous and `bob` get 404; the zero UUID and `not-a-uuid` get 404;
  after publishing then marking `removed`, the public gets 404.
- `TestWatchWithStaleCookieStillWorks`: sends a made-up `sf_session`
  cookie. Expects 200 (a public video must play for someone whose session
  expired) and a `Set-Cookie` with `MaxAge < 0` (the browser is told to
  drop it).

## What would break if removed
Each test pins one rule. Without the hidden-video test, a refactor that
dropped the owner check would ship silently. Without the stale-cookie test,
a refactor that reused `requireUser` here would make public videos return
401 to anyone with an old cookie.
