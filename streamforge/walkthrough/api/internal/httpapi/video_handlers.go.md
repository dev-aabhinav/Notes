# `api/internal/httpapi/video_handlers.go`

## What this file is for (plain English first)
This is the box office. A viewer asks "what is video X, and where can I
watch it?" The box office answers with the title, the channel and, if the
film is finished, **the address of the local cinema** that has the reels.
It never hands over the reels itself.

Film-studio picture: a film still in the editing room (uploading,
processing, failed) is shown only to its own director. Anyone else asking
about it is told "no such film", exactly as if it never existed, so
outsiders cannot even learn that an unfinished film is there.

```mermaid
flowchart TD
    R[GET /api/videos/id] --> L{video exists?}
    L -- no / bad id --> N[404 not_found]
    L -- yes --> S[read session cookie, optional]
    S --> O{status ready?}
    O -- yes --> P[video + playback URLs]
    O -- no --> W{requester is the owner?}
    W -- yes --> Q[video, playback = null]
    W -- no --> N
```

## Concepts introduced here
- **Optional authentication**: the route works for anonymous viewers, but
  if a valid session cookie is present the handler uses it (here, to
  recognise the owner). Compare `requireUser`, which rejects without one.
- **Not revealing existence**: answering 404 (not 403) for hidden things.
  403 would say "it exists but you can't see it", which leaks information
  (an attacker could enumerate ids of unreleased videos).
- **Media origin / `MEDIA_BASE_URL`**: the host the browser downloads video
  files from: the CDN in production, the local nginx edge in development.
  It is a different origin from the web app, which is why CORS matters
  (see `deploy/edge/default.conf.template.md`).
- **Absolute URL**: `https://media.example.com/videos/...` rather than
  `/videos/...`. Needed because the media lives on another host.

## Block by block

### Response types
`watchResponse{Video, Playback}`. `Playback` is a pointer so it serialises
as `null` until the video is ready: the frontend checks
`watch.playback ? <player> : <status message>`. Separate structs (not the
store's types) because the API's JSON is a contract (docs/API.md): renaming
a database column must not silently change what browsers receive.
`watchVideo.IsOwner` lets the page show owner-only status text later
(studio links in M6).

`playback` holds `masterUrl`, `posterUrl`, `thumbnailsUrl` and a summary of
renditions (name, size, bitrate). The player itself learns the renditions
from the master playlist; the list is here for UI that wants to show
"available up to 1080p" without fetching the playlist.

### `handleGetVideo`
1. `VideoForWatch` loads the video and its channel in one query.
   `ErrNotFound` **or an invalid-UUID error** → 404. A malformed id like
   `not-a-uuid` makes Postgres fail the cast; treating it as "not found" is
   right because no such video can exist.
2. `sessionUser` reads the cookie. `errNoSession` is normal (anonymous
   viewer). Any other error (database down) is a 500, because guessing
   "anonymous" there could hide a broken session store.
3. `isOwner := err == nil && u.ID == v.Channel.OwnerID`.
4. Not ready and not owner → **the same 404 body** as a missing id.
5. Ready → load renditions and build the playback URLs.

### `playbackFor`
Builds URLs from `MEDIA_BASE_URL` + the fixed storage layout
(`store.MasterKey`, `store.VideoPrefix`). Nothing URL-shaped is stored in
the database, so moving to a new CDN domain is one environment variable,
not a data migration. The layout functions are the single source of truth
shared with the worker, which uploads to exactly those keys.

## Tests (`video_handlers_test.go`)
- Ready video seen anonymously: full playback URLs, renditions, not owner;
  the owner sees `isOwner: true`.
- Uploading video: the owner gets 200 with `playback: null`; anonymous and
  another user get 404; a zero UUID and `not-a-uuid` get 404; a `removed`
  video disappears for the public.
- A stale cookie on a public video still plays (200) and the cookie is
  cleared.

## What would break if removed
- The owner check: unfinished or removed videos become public, or owners
  can't follow their own upload.
- The invalid-UUID mapping: `/watch/garbage` returns 500 and pages someone.
- `MEDIA_BASE_URL` absolute URLs: the browser would ask the web server for
  `/videos/...`, which does not serve media.
- Returning `null` playback for non-ready videos: the player would try to
  load a master playlist that does not exist yet.
