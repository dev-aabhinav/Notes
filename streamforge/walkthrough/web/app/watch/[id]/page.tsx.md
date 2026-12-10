# `web/app/watch/[id]/page.tsx`

## What this file is for (plain English first)
The cinema hall for one film: `/watch/<video id>`. It asks the box office
(API) about the film, then gives the projectionist (the player) the reel
list address. If the film isn't finished, its director sees a status note
("Processing..."); anyone else gets "does not exist or is not public".

```mermaid
flowchart LR
    U[/watch/id/] --> A[GET /api/videos/id]
    A -->|playback present| P[VideoPlayer src=masterUrl]
    A -->|playback null| T[status text for owner]
    A -->|404| E[not public message]
    P -->|segments| CDN[(media origin)]
```

## Concepts introduced here
- **Dynamic route `[id]`**: Next.js folder naming; `useParams()` returns
  `{ id }`.
- **`next/dynamic` with `ssr: false`**: load a component only in the
  browser, in its own JavaScript chunk. The player needs `document`,
  `<video>` and MSE, which don't exist on the server; hls.js (several hundred KB minified) is
  downloaded only by this page.
- **Race on navigation**: if you go from video A to B quickly, A's slow
  response must not overwrite B's page. The `current` flag ignores stale
  answers.
- **`key` to reset a component**: `key={masterUrl}` makes React throw away
  the old player and create a new one for a new video, with no manual
  state resetting.

## Block by block
- `VideoPlayer = dynamic(..., { ssr: false, loading: black box })`: the
  black 16:9 box avoids layout jump while the chunk loads.
- `statusText`: what the owner sees for each non-ready status.
- State `result = { id, watch?, error? }`: storing the `id` with the answer
  means that, after navigating, `result.id !== id`, so the page shows
  "Loading..." instead of the previous video's data. No `setState` in the
  effect body is needed to reset it (that pattern is flagged by React's
  lint rules).
- The effect calls `api<Watch>('/videos/' + encodeURIComponent(id))`.
  `encodeURIComponent` stops `../` tricks in the id reaching another API
  path. 404 → friendly message; other errors → "Could not load".
- Render: player or status box, then title, channel, date and description
  (`whitespace-pre-wrap` keeps the uploader's line breaks; React escapes the
  text, so no HTML injection).

## What would break if removed
- `ssr: false`: server render crashes (`document is not defined`) or ships
  hls.js to every page.
- The `current` flag / keyed result: quick navigation shows the wrong video.
- `key={masterUrl}`: the old hls.js instance and its state would carry over
  to the new video.

## M6 changes
- Fetching moved to `useApi` (same "result keyed by id" idea as before, now
  shared). Related videos are fetched with a second `useApi` only once the
  video is known to be ready (the API 404s otherwise), by passing `null`
  until then.
- Layout: a two-column grid on large screens (`lg:grid-cols-[minmax(0,1fr)_360px]`),
  player and details on the left, related on the right; one column on
  phones, related below. `minmax(0,1fr)` stops a long title from pushing
  the column wider than the screen.
- Under the player: title, a channel link with a letter avatar, "Edit in
  studio" for the owner, a box with the view count (`formatViews`, the real
  number, 0 until M7) and "3 days ago", and the description.
- A skeleton while loading; `StateMessage` for "Video not available" (404)
  or other errors; for an unfinished video the owner gets a link to follow
  its progress in the studio.
- The failed-status text no longer guesses a cause; the studio shows the
  real reason to the owner.

## M7 changes
- Passes `videoId` to `VideoPlayer` so watching is reported. The view
  count shown is the flushed number from Postgres (it can lag by about the
  flush interval).
