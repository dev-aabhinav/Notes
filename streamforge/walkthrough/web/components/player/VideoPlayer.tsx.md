# `web/components/player/VideoPlayer.tsx`

## What this file is for (plain English first)
This is **the projectionist**. It gets the reel list (master playlist URL),
fetches reels from the local cinema (CDN edge), and keeps the film running.
Every few seconds it judges how fast reels are arriving and picks the next
reel from a sharper or blurrier copy, so the film never stops even when the
delivery van slows down. That is **adaptive bitrate (ABR)**.

hls.js does the projectionist work. This file wires hls.js to a plain
`<video>` element and adds our own controls: play, volume, a seek bar with
thumbnail previews, a quality menu, fullscreen, keyboard shortcuts and a
"stats for nerds" panel.

```mermaid
flowchart LR
    M[master.m3u8] --> H[hls.js]
    H -->|picks level| P[720p/index.m3u8]
    P --> S1[seg_0.ts] & S2[seg_1.ts] & S3[...]
    S1 & S2 & S3 -->|appended| MSE[MediaSource buffer]
    MSE --> V["<video>"]
    H -.measures download speed.-> H
```

```mermaid
sequenceDiagram
    participant N as Network
    participant H as hls.js
    participant B as Buffer (≤60 s)
    participant S as Screen
    H->>N: seg 10 @720p (fast)
    N-->>H: 1.4 MB in 0.3 s → estimate high
    Note over N: network slows to 600 kbps
    H->>N: seg 11 @720p
    N-->>H: 1.4 MB in 18 s → estimate drops
    H->>N: seg 12 @360p (FRAG_LOADING: loading level = 360p)
    Note over S: screen still shows 720p from the buffer
    B-->>S: ...buffered 720p plays out...
    S->>S: FRAG_CHANGED: playing level = 360p
```

## Concepts introduced here
- **HLS (HTTP Live Streaming)**: video as many small files plus text
  playlists. Plain HTTP, so any CDN can cache it.
- **Media Source Extensions (MSE)**: a browser API that lets JavaScript
  feed video bytes into a `<video>` element. hls.js downloads segments,
  converts MPEG-TS to fragmented MP4, and appends them to a `SourceBuffer`.
- **Level**: hls.js's word for a rendition. `hls.levels[i]`.
- **ABR algorithm (hls.js)**: estimates bandwidth from recent segment
  downloads (an EWMA, a moving average that forgets old samples
  gradually; hls.js weights each sample by its download time), then picks
  the highest level whose bitrate fits under the estimate with a safety
  margin. Drops are quick; climbs need the estimate to clear the next level
  comfortably. That is why recovery after throttling was slow in our test.
- **Buffer / buffer ahead**: seconds downloaded but not yet played.
  A bigger buffer survives longer dips but wastes data if the viewer leaves.
- **Two "current levels"**: the level being *downloaded* (ABR's latest
  decision) and the level *on screen* (what was downloaded up to 60 s ago).
- **`capLevelToPlayerSize`**: don't choose renditions wider than the player
  (times devicePixelRatio). A 640 px player never fetches 1080p.
- **`nextLevel` vs `currentLevel`**: `nextLevel` switches at the next
  segment boundary (smooth); `currentLevel` flushes the buffer and switches
  now (visible stall). `-1` means Auto.
- **Native HLS fallback**: iPhone Safari before iOS 17.1 has no MSE but
  plays HLS itself via `video.src = "...m3u8"`. Then no quality menu.
- **React effect cleanup**: the function returned from `useEffect` runs on
  unmount; here it destroys hls.js so downloads stop.
- **Pointer capture**: `setPointerCapture` keeps sending pointer events to
  the seek bar while the user drags outside it.
- **WAI-ARIA slider**: `role="slider"` with `aria-valuenow` etc. makes our
  `div` seek bar readable by screen readers.

## Block by block

### Imports and types
`Hls`, `Events`, `ErrorTypes` from hls.js 1.7.5 (pinned exactly in
package.json so player behaviour can't change under us). `Quality` is one
menu entry. `index` is kept as the position in `hls.levels`, because that
is what `hls.nextLevel` expects back even after we sort the menu.

### `detectEngine()`
hls.js where MSE exists, otherwise native HLS, otherwise unsupported. It
runs once in the `useState` initialiser (`useState(detectEngine)`). This
component is loaded with `ssr: false`, so `document` exists. Doing it in
an effect would mean a render with the wrong state and a lint error
(set-state-in-effect).

### State
`playing`, `waiting` (buffering spinner), `time`, `duration`, `buffered`,
`muted`, `volume`, `qualities`, `playingLevel`, `loadingLevel`,
`selected` (-1 = Auto), menu/stats toggles, `stats`, `frags` (segment count,
edge HIT/MISS, last load time), `error`, `cues` (thumbnail map), `hover`
(mouse position on the seek bar).

### Effect 1: attach the stream
- Native engine: set `video.src`; cleanup removes it and calls `load()` to
  stop the download.
- hls.js: `new Hls({capLevelToPlayerSize: true, maxBufferLength: 30,
  maxMaxBufferLength: 60})`. The default buffer can grow to 60 MB (about
  3 minutes of 720p). In our first test run that downloaded the whole
  60 s video, so throttling had no visible effect. More importantly, real
  viewers who leave early would waste CDN bandwidth.
- `MANIFEST_PARSED`: build the menu, highest bitrate first.
- `FRAG_LOADING` → `loadingLevel`; `FRAG_CHANGED` → `playingLevel`. We
  first used `LEVEL_SWITCHED`, which (surprisingly) fires when playback
  reaches the new level, not when ABR decides. The e2e test exposed this.
- `FRAG_LOADED`: reset the retry counter; read `X-Cache-Status` from the XHR
  (possible only because the edge exposes it via CORS); count HIT/MISS;
  record how long the download took.
- `ERROR`: non-fatal errors are retried by hls.js itself. Fatal network
  errors: `startLoad()` up to 3 times. Fatal media errors:
  `recoverMediaError()` (resets the decoding pipeline). Otherwise show a
  message and `destroy()`.
- `loadSource` + `attachMedia`; cleanup `destroy()`.
- Dependencies `[src, engine]`. The page renders `key={masterUrl}`, so a
  different video gets a brand-new component and all state resets naturally.

### Effect 2: thumbnails
Fetch `sprite.vtt` with an `AbortController` (cancelled on unmount) and
parse it. On any failure, empty cues: previews are optional, playback
must not depend on them.

### Effect 3: stats panel
Only while open: every 500 ms read `videoWidth/Height` (what is actually
decoding), `hls.bandwidthEstimate`, buffer ahead, and dropped/total frames
from `getVideoPlaybackQuality()`.

### Actions
- `togglePlay`: `play()` returns a promise that rejects under autoplay
  rules; we swallow it so the button just stays "Play".
- `seekTo`: clamps to [0, duration] and ignores the call before metadata.
- `chooseQuality`: `hls.nextLevel = index`.
- `onKeyDown`: Space/k play, arrows ±5 s, m mute, f fullscreen;
  `preventDefault` stops Space scrolling the page; keys typed in the volume
  slider are left to the slider.

### Render
- The container has `tabIndex=0` (keyboard focus) and `data-*` attributes
  (engine, level, loading level, auto, playing). The e2e test reads these
  rather than poking hls.js internals.
- `<video playsInline>`: iPhones would otherwise force fullscreen.
- Overlays: "Buffering..." while `waiting`; an error panel with
  `role="alert"`.
- Stats panel (monospace): engine/version, rendition on screen and whether
  auto or manual, the level downloading, decode size, bandwidth estimate,
  buffer, dropped frames, segments with edge HIT/MISS.
- Seek bar: grey = duration, lighter = buffered, red = played. Hover shows
  the time and a preview tile: a `div` with the sprite as
  `background-image`, shifted by `-x -y` so only that tile shows (one image
  download for all previews).
- Controls: Play/Pause, Mute, volume range, time, Stats, quality menu
  (`role="menu"` with `menuitemradio`), Full.

## Tested by
`web/e2e/watch-abr.mjs` (real Chromium against the full stack): ABR down
under throttling, back up after, 0 stalls, manual 240p, seek preview, stats,
and edge HITs for a second viewer. The pure helpers are unit-tested
(`format.test.ts`, `thumbnails.test.ts`). The component has no unit test.
The e2e covers it, and mocking MSE would test our mock, not playback.

## What would break if removed
- `maxMaxBufferLength: 60`: viewers download minutes of video they may
  never watch (CDN cost); network dips become invisible in testing.
- `capLevelToPlayerSize`: small players waste bandwidth on 1080p.
- The ERROR handler: one dropped connection kills playback for good.
- `hls.destroy()` in cleanup: leaving the page keeps downloading in the
  background, and the next video has two players fighting over one element.
- FRAG_LOADING vs FRAG_CHANGED split: the stats panel would mislead
  ("still 720p" while ABR has already dropped to 360p).

## M7 changes
- New `videoId` prop; the player calls `useViewTracking(videoRef, videoId)`.
  The player stays in charge of playback; the hook only listens to the
  `<video>` element's events.
