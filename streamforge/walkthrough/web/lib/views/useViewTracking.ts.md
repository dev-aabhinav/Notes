# `web/lib/views/useViewTracking.ts`

## What this file is for (plain English first)
The usher in the cinema. When the film first starts, the usher fetches a
**ticket** (watch session). Every 10 s while it plays, and whenever it
stops, the usher reads the stopwatch and reports to the front desk. When
the viewer walks out (closes the tab, goes to another page), one last
report. The desk decides what counts as a view; the usher only reports
what really played.

## Concepts introduced here
- **Fire-and-forget**: counting must never get in the way of watching.
  Errors are silent, and unsent time is kept for the next try.
- **`keepalive` fetch**: a normal request is cancelled when the page
  unloads; `keepalive: true` lets the last heartbeat finish. (Like
  `navigator.sendBeacon`, but it can send our JSON `Content-Type`, which the
  API requires as a CSRF defence.)
- **`pagehide` and the Page Visibility API**: `visibilitychange` to hidden
  is the most reliable "the user left" signal on phones (apps get killed
  without an unload). A hidden tab also stops the stopwatch, so a
  background tab isn't "watching".
- **Lazy, single start**: `starting ??= ...` makes sure two quick `playing`
  events open only one session.
- **Re-start on 404**: sessions expire after 30 idle minutes; the hook
  gets a new ticket and resends.
- **`performance.now()`**: a monotonic clock; changing the computer's time
  can't make watch time negative.

## Block by block
- `post(url, body, keepalive)`.
- `start()`: POST `/watch-sessions`, store `{sessionId, heartbeatMs}`,
  start the interval at the server's `heartbeatMs`.
- `send(leaving)`: skip while one is in flight (except when leaving), skip
  when nothing new, POST the take; 404 → give back and restart; other
  failures → give back.
- Event handlers: `playing`; `pause/ended/seeking/waiting` → stop and
  send; `timeupdate` → buckets; `visibilitychange`; `pagehide`.
- Cleanup (component unmounts, e.g. client-side navigation): final send,
  clear the timer, remove listeners.

```mermaid
sequenceDiagram
  participant V as video element
  participant H as useViewTracking
  participant A as API
  V->>H: playing
  H->>A: POST watch-sessions
  A-->>H: 201 sessionId, heartbeatMs
  loop every 10 s while playing
    H->>A: POST heartbeats {watchedMs, buckets}
    A-->>H: 200 {creditedMs, counted}
  end
  V->>H: pause / tab hidden / pagehide
  H->>A: final heartbeat (keepalive)
```

## Tests
The pure part is unit-tested (`playClock.test.ts`); the wiring is covered
by `e2e/views-analytics.mjs` with real browsers.

## What would break if removed
No views would ever be reported; playback would be unaffected.
