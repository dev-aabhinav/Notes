# `web/components/studio/PipelineView.tsx`

## What this file is for (plain English first)
The director's live view of the editing room: a vertical timeline of
stages with a green tick for done, a pulsing amber dot for running, a red
cross for failed, and how long each stage took. It checks with the box
office every 2 seconds until the film is ready or has failed. **This is the
core of M6's "live pipeline view".**

```mermaid
sequenceDiagram
    participant V as PipelineView
    participant A as API
    loop until ready/failed
        V->>A: GET /api/videos/{id}/pipeline
        A-->>V: PipelineInfo
        V->>V: buildTimeline → stages
        V->>V: setTimeout(2 s, or 10 s if tab hidden)
    end
```

## Concepts introduced here
- **Polling** instead of push (SSE / WebSockets). ADR 0026: one more plain
  GET through the same proxy and cookie; no long-lived connections through
  Next's rewrite, nginx and later the CDN; the worker saves progress about
  once a second, so 2 s polling is as fresh as the data. Cost: a request
  every 2 s per open studio tab, only while a video is processing.
- **`setTimeout` chain, not `setInterval`**: the next request is scheduled
  only after the previous answer. A slow response can never cause
  requests to pile up.
- **Backing off when hidden** (`document.hidden` → 10 s): a background tab
  does not need live updates.
- **Stop on terminal state**: no requests once nothing can change.
- **Keep polling through errors**: a network blip shows "Live updates
  paused... Retrying" and keeps the last good timeline visible.
- **Accessibility**: the state is in visually hidden text (`sr-only`) so a
  screen reader says "Transcode and package HLS (active)"; the dots are
  `aria-hidden`.
- **Test hooks**: `data-testid="stage-encode"` and `data-state="active"`
  let the e2e test sample the timeline without depending on styles.

## Block by block
- State is stored with the id it belongs to (`{id, p}`) so switching videos
  never shows the previous one's data.
- The effect: `tick()` fetches, stores, calls `onChange` (the page shows a
  Watch button once ready), returns if terminal, otherwise schedules the
  next tick. Cleanup sets `stopped` and clears the timer.
- `onChange` is deliberately left out of the effect's dependencies (with a
  lint comment): the parent passes a new function each render, and
  re-subscribing would restart polling every render.
- Render: loading text or error; otherwise `buildTimeline(p)` →
  `StageRow`s, and "Upload finished to ready: 8.8 s" when ready.
- `StageRow`: dot + connecting line, label, detail (red when failed),
  duration on the right ("running 4.0 s" while active).

## Measured
In the recorded e2e run the view showed encode at 22%, 57%, 95%, then all
stages done; upload finished to ready 8.8 s
(streamforge `bench/results/2026-12-10-m6-product-tour.md`).

## What would break if removed
Creators would see "processing" and nothing else until it finished.
