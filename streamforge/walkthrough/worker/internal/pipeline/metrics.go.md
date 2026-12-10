# `worker/internal/pipeline/metrics.go`

## What this file is for (plain English first)
Gauges for **each step of editing a film**: how long download, probe,
encode, thumbnails, upload and publish take, plus two running totals: how
many seconds of film were finished, and how many seconds of work it took.
Dividing one by the other gives "seconds of work per minute of film".

## Concepts introduced here
- **Two counters instead of a ratio**: a ratio gauge can't be averaged
  over a window correctly. Two counters can:
  `60 * increase(processing[1h]) / increase(video[1h])` is exactly
  "processing seconds per video minute over the last hour". That is the
  Grafana tile.
- **Finished steps only**: a step that failed is not observed, so a broken
  file failing in 50 ms does not make "probe" look fast.

## Block by block
- `streamforge_pipeline_step_duration_seconds{step}`: histogram.
- `streamforge_transcode_video_seconds_total`,
  `streamforge_transcode_processing_seconds_total`: counters, successful
  transcodes only.
- `stepDone(name, d)` (called by the tracker), `transcoded(video, took)`
  (called by `Handle` on success). Nil-safe.

## What would break if removed
Grafana's "Where the time goes" row and the speed tile would be empty.
