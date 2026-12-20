# `bench/k6/viewers.js`

## What this file is for (plain English first)
The **audience in the seats**. Each cardboard viewer looks up a film
(watch data), takes the programme (master playlist), picks the 480p reel
(rendition playlist), sits down (watch session) and then receives **one
4-second reel piece every 4 seconds**, exactly as fast as it plays, after
grabbing the first three quickly to fill the buffer. Every 10 s it tells the
usher how much it watched (heartbeat). If a piece takes longer to arrive
than it plays, a real viewer would see the spinner: that is a **late
segment**.

```mermaid
sequenceDiagram
  participant V as viewer (VU)
  participant A as API
  participant E as edge cache (CDN stand-in)
  V->>A: GET /api/videos/{id}
  V->>E: master.m3u8, then 480p/index.m3u8
  V->>A: POST watch-sessions
  loop each segment
    V->>E: GET segment (body discarded)
    Note over V: first 3 back to back, then sleep 4 s minus download time
    V->>A: heartbeat every 10 s
  end
```

## Concepts introduced here
- **`ramping-vus`**: the number of viewers rises over `RAMP`, holds for
  `HOLD`, falls over 10 s. This is a closed model on purpose: viewers really
  do wait for each segment.
- **`responseType: "none"`**: k6 reads and throws away the bytes (still
  counted in `data_received`), so 1,000 viewers do not hold gigabytes.
- **`X-Cache-Status`**: nginx's header, HIT or MISS; the hit rate is a
  `Rate` metric.
- **Custom metrics**: `Rate` (fraction true) and `Trend` (distribution).

## Block by block
- `VIEWERS`, `RENDITION` (480p), `SEGMENT_S` (4).
- `options`: stages; thresholds: segment failures under 1%, segment p95
  under 1 s, late segments under 1%.
- Metrics: `segment_late`, `edge_cache_hit`, `startup_ms`.
- `setup()`: finds `[load test] clip` videos on the feed (made by
  `uploads.js`), fails if none.
- `media()`: a labelled GET tagged by kind, records the cache status.
- default function: watch data, rewrite the master URL to `MEDIA` (so the
  same script can test the edge or storage directly), master, rendition
  playlist, start a session, then the segment loop with pacing and
  heartbeats.

## Tests
It is the test: 50 to 1,000 viewers, 0 late segments; with
`MEDIA_ORIGIN=http://localhost:9000/streamforge` it bypasses the edge.

## What would break if removed
The viewer numbers and the edge-versus-origin comparison.
