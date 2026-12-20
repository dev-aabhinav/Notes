# StreamForge learning notes

Notes for https://github.com/dev-aabhinav/streamforge. These are for me only:
never copy them into the public project repo.

> Warning: as of 2026-12-10 this Notes repository is **public** on GitHub.
> Make it private (Settings → General → Danger Zone → Change visibility) if
> these notes should stay private.

## Reading order
1. `GLOSSARY.md`: skim once, come back whenever a word is unclear.
2. `milestones/M0-summary.md`: setup and every stack decision.
3. The ADRs in the streamforge repo (`docs/adr/`), then `docs/ARCHITECTURE.md`.
4. `walkthrough/` (mirrors the streamforge repo's paths). M0 order:
   1. `go.mod.md`
   2. `pkg/buildinfo/buildinfo.go.md`, `pkg/buildinfo/buildinfo_test.go.md`
   3. `api/main.go.md` (most Go concepts are introduced here; rewritten in M1, the M0
      version's `server.go`/`server_test.go` content moved to `api/internal/httpapi/`)
   4. `worker/main.go.md`
   5. `deploy/docker-compose.yml.md`, `.env.example.md`, `.gitignore.md`, `Makefile.md`
   6. `.github/workflows/ci.yml.md`
   7. Frontend: `web/package.json.md`, `web/tsconfig.json.md`, `web/next.config.ts.md`,
      `web/eslint.config.mjs.md`, `web/app/globals.css.md`, `web/app/layout.tsx.md`,
      `web/app/page.tsx.md`, `web/.gitignore.md`, `web/go.mod.md`

5. `milestones/M1-summary.md`, then the M1 walkthroughs in this order:
   1. `pkg/store/migrations/00001_init.sql.md` (SQL concepts)
   2. `pkg/store/store.go.md`, `users.go.md`, `sessions.go.md`, `channels.go.md`,
      `invites.go.md` (the concurrency-critical one), `videos.go.md`
   3. `pkg/store/storetest/storetest.go.md`, `pkg/store/store_test.go.md`
   4. `api/internal/auth/password.go.md`, `token.go.md`, `auth_test.go.md`
   5. `api/internal/ratelimit/ratelimit.go.md`, `ratelimit_test.go.md`
   6. `api/internal/httpapi/server.go.md`, `respond.go.md`, `middleware.go.md`,
      `health.go.md`, `validate.go.md`, `auth_handlers.go.md`, `invite_handlers.go.md`,
      `channel_handlers.go.md`, `httpapi_test.go.md`
   7. `api/config.go.md`, `api/config_test.go.md`, `api/main.go.md` (M1 version)
   8. "M1 changes" sections in `web/next.config.ts.md`, `Makefile.md`, `.env.example.md`,
      `.github/workflows/ci.yml.md`, `go.mod.md`

6. `milestones/M2-summary.md`, then the M2 walkthroughs in this order:
   1. `pkg/store/migrations/00002_uploads.sql.md`
   2. `pkg/storage/storage.go.md`, `pkg/storage/storagetest/storagetest.go.md`,
      `pkg/storage/storage_test.go.md`
   3. `pkg/store/uploads.go.md` (the row lock and the one-transaction
      complete), `pkg/store/uploads_test.go.md`
   4. `api/internal/upload/policy.go.md`, `policy_test.go.md`, `sweeper.go.md`
   5. `api/internal/httpapi/upload_handlers.go.md` (the main one),
      `upload_handlers_test.go.md`
   6. "M2 changes" sections in `api/internal/httpapi/server.go.md`,
      `middleware.go.md`, `respond.go.md`, `httpapi_test.go.md`,
      `api/config.go.md`, `api/config_test.go.md`, `api/main.go.md`
   7. Frontend: `web/lib/api.ts.md`, `web/lib/upload/plan.ts.md`,
      `plan.test.ts.md`, `web/lib/upload/uploader.ts.md` (the courier),
      `web/components/AuthForm.tsx.md`, `RedeemInvite.tsx.md`,
      `UploadStudio.tsx.md`, `web/app/login/page.tsx.md`,
      `web/app/studio/page.tsx.md`, "M2 changes" in `web/app/layout.tsx.md`
      and `web/package.json.md`
   8. `web/e2e/upload-resume.mjs.md` (and the lesson about a test that could not fail)
   9. "M2 changes" in `.env.example.md`, `.github/workflows/ci.yml.md`,
      `go.mod.md`, `Makefile.md`

7. `milestones/M3-summary.md`, then the M3 walkthroughs in this order:
   1. `pkg/queue/queue.go.md` (at-least-once, permanent errors, backoff)
   2. `pkg/queue/postgres.go.md` (SKIP LOCKED, leases, **fencing**, CTEs: the core)
   3. `pkg/queue/queue_test.go.md`
   4. `worker/internal/runner/runner.go.md` (heartbeats, shutdown, panics),
      `runner_test.go.md` (the kill -9 test)
   5. `worker/internal/probe/probe.go.md`, `probe_test.go.md`,
      `worker/internal/mediatest/mediatest.go.md`
   6. `worker/internal/pipeline/transcode.go.md`, `transcode_test.go.md`
   7. `worker/main.go.md`, `worker/config.go.md`, `worker/config_test.go.md`
   8. "M3 changes" in `pkg/storage/storage.go.md`, `pkg/store/uploads.go.md`,
      `pkg/store/store.go.md`, `pkg/store/storetest/storetest.go.md`,
      `.env.example.md`, `.github/workflows/ci.yml.md`

8. `milestones/M4-summary.md`, then the M4 walkthroughs in this order:
   1. `worker/internal/encode/ladder.go.md` (which copies to make, never upscale)
   2. `worker/internal/encode/hls.go.md` (the one FFmpeg command: **the core**:
      keyframes, alignment, capped quality)
   3. `worker/internal/encode/playlist.go.md` (measured BANDWIDTH, codec strings)
   4. `worker/internal/encode/thumbs.go.md` (poster, sprite, VTT)
   5. `worker/internal/encode/encode_test.go.md`
   6. "M4 changes" in `worker/internal/pipeline/transcode.go.md`, then
      `worker/internal/pipeline/upload.go.md` (headers, cache, upload order)
   7. `pkg/store/renditions.go.md` (publish transaction),
      `pkg/store/migrations/00003_renditions_360p.sql.md`
   8. "M4 changes" in `transcode_test.go.md`, `pkg/storage/storage.go.md`,
      `storage_test.go.md`, `pkg/store/store.go.md` (CheckSchema),
      `store_test.go.md`, `uploads.go.md`, `worker/config.go.md`,
      `config_test.go.md`, `worker/main.go.md`, `api/main.go.md`,
      `.env.example.md`, `go.mod.md`

9. `milestones/M5-summary.md`, then the M5 walkthroughs in this order:
   1. `api/internal/httpapi/video_handlers.go.md` (box office: who may see
      what, absolute media URLs), `video_handlers_test.go.md`
   2. "M5 changes" in `pkg/store/videos.go.md`,
      `api/internal/httpapi/middleware.go.md` (optional session),
      `server.go.md`, `api/config.go.md`, `config_test.go.md`, `api/main.go.md`
   3. `deploy/edge/default.conf.template.md` (the local cinema: cache keys,
      request collapsing, CORS, **the core of delivery**), then "M5 changes"
      in `deploy/docker-compose.yml.md` and `.env.example.md`
   4. `web/components/player/VideoPlayer.tsx.md` (the projectionist: hls.js,
      ABR, buffer cap, two "current levels": **the core of playback**)
   5. `web/app/watch/[id]/page.tsx.md`
   6. `web/lib/player/thumbnails.ts.md`, `thumbnails.test.ts.md`,
      `format.ts.md`, `format.test.ts.md`
   7. `web/e2e/watch-abr.mjs.md` (throttling test, what is asserted vs reported)
   8. "M5 changes" in `web/lib/api.ts.md`, `web/package.json.md`

10. `milestones/M6-summary.md`, then the M6 walkthroughs in this order:
   1. `pkg/store/feed.go.md` (keyset pagination, studio queries, **the core
      of the listings**), `feed_test.go.md`, then
      `pkg/store/migrations/00004_job_started_at.sql.md` and `00005_channel_videos_index.sql.md`
   2. `api/internal/httpapi/cursor.go.md`, `feed_handlers.go.md`,
      `feed_handlers_test.go.md`
   3. `api/internal/httpapi/studio_handlers.go.md` (owner-only pipeline,
      never `last_error`), `studio_handlers_test.go.md`
   4. "M6 changes" in `pkg/queue/postgres.go.md` (started_at,
      failure_reason), `queue_test.go.md`
   5. `worker/internal/pipeline/progress.go.md`, `progress_test.go.md`, then
      "M6 changes" in `worker/internal/runner/runner.go.md` (live progress,
      final save), `runner_test.go.md`, `transcode.go.md`, `transcode_test.go.md`
   6. `web/lib/pipeline.ts.md` (**the core of the live pipeline view**),
      `pipeline.test.ts.md`, `web/components/studio/PipelineView.tsx.md`
   7. `web/lib/session.tsx.md`, `web/lib/hooks/useApi.ts.md`,
      `useCardPages.ts.md`, `useNow.ts.md`, `web/lib/format.ts.md`, `format.test.ts.md`
   8. Components: `SiteHeader`, `StateMessage`, `StatusBadge`, `VideoCard`,
      `VideoGrid`, `studio/StudioVideoList`, `studio/VideoDetailsForm`
   9. Pages: "M6 changes" in `web/app/page.tsx.md` (home feed),
      `app/c/[handle]/page.tsx.md`, "M6 changes" in `app/watch/[id]/page.tsx.md`,
      `app/studio/page.tsx.md`, `app/studio/videos/[id]/page.tsx.md`,
      `app/not-found.tsx.md`, `app/layout.tsx.md`
   10. `web/e2e/product-tour.mjs.md`, then "M6 changes" in
       `web/lib/upload/uploader.ts.md` (the blob URL bug it found),
       `UploadStudio.tsx.md`, `AuthForm.tsx.md`, `web/lib/api.ts.md`,
       `pkg/store/videos.go.md`, `store_test.go.md`,
       `api/internal/httpapi/server.go.md`, `channel_handlers.go.md`
11. `milestones/M7-summary.md`, then the M7 walkthroughs in this order:
   1. `api/internal/views/views.go.md` (watch sessions, the heartbeat Lua
      script, de-duplication, **the core of view counting**), then
      `views_test.go.md`
   2. `api/internal/views/flush.go.md` (Redis to Postgres in batches,
      restore on failure)
   3. `pkg/store/migrations/00006_view_analytics.sql.md`,
      `pkg/store/analytics.go.md` (batch writes, trending decay, dashboard
      queries), `analytics_test.go.md`
   4. `api/internal/httpapi/view_handlers.go.md` (viewer cookie, start and
      heartbeat), `analytics_handlers.go.md`, `view_handlers_test.go.md`
   5. "M7 changes" in `api/internal/httpapi/server.go.md`,
      `httpapi_test.go.md`, `api/main.go.md` (the flusher and its final
      flush), `api/config.go.md`, `config_test.go.md`, `.env.example.md`
   6. `web/lib/views/playClock.ts.md`, `playClock.test.ts.md`, then
      `useViewTracking.ts.md` (**the browser side**), and "M7 changes" in
      `web/components/player/VideoPlayer.tsx.md`, `app/watch/[id]/page.tsx.md`
   7. Charts: `web/lib/charts/scale.ts.md`, `scale.test.ts.md`,
      `web/lib/hooks/useWidth.ts.md`, `web/components/charts/ChartFrame.tsx.md`,
      `DailyViewsChart.tsx.md`, `RetentionChart.tsx.md`,
      `web/components/StatTile.tsx.md`, "M7 changes" in `web/app/globals.css.md`
   8. Pages: `web/app/studio/analytics/page.tsx.md`,
      `web/components/studio/VideoAnalyticsSection.tsx.md`, "M7 changes" in
      `web/app/page.tsx.md` (Trending tab), `app/studio/page.tsx.md`,
      `app/studio/videos/[id]/page.tsx.md`, `web/lib/api.ts.md`,
      `web/lib/format.ts.md`, `format.test.ts.md`
   9. `web/e2e/views-analytics.mjs.md`

12. `milestones/M8-summary.md`, then the M8 walkthroughs in this order:
   1. `pkg/telemetry/doc.go.md`, `tracing.go.md`, `propagation.go.md`
      (**the job sheet travels with the job**), `logging.go.md`,
      `metrics.go.md`, `telemetry_test.go.md`
   2. `pkg/store/migrations/00007_observability.sql.md`, "M8 changes" in
      `pkg/store/uploads.go.md` (the enqueue span), `pkg/queue/queue.go.md`,
      `pkg/queue/postgres.go.md` (trace context and wait on claim), then
      `pkg/queue/trace_test.go.md`
   3. "M8 changes" in `worker/internal/runner/runner.go.md` (**queue wait and
      process spans, outcome, busy signal**), `worker/internal/runner/metrics.go.md`,
      `observe_test.go.md`; "M8 changes" in
      `worker/internal/pipeline/progress.go.md` (steps as spans),
      `transcode.go.md`, `progress_test.go.md`, and
      `worker/internal/pipeline/metrics.go.md`
   4. "M8 changes" in `pkg/store/store.go.md` (SQL spans, `SpanName`),
      `pkg/storage/storage.go.md` (S3 spans), `store_test.go.md`
   5. `api/internal/httpapi/observe.go.md` (request spans, route labels),
      "M8 changes" in `server.go.md`, `middleware.go.md`, `respond.go.md`
   6. `pkg/store/system.go.md`, `system_test.go.md`,
      `api/internal/system/system.go.md` (the 5 s cache),
      `collector.go.md` (queue gauges), `system_test.go.md`,
      `api/internal/httpapi/system_handlers.go.md`, `system_handlers_test.go.md`
   7. `api/internal/views/metrics.go.md` and "M8 changes" in `views.go.md`,
      `flush.go.md`, `view_handlers_test.go.md`, `httpapi_test.go.md`
   8. "M8 changes" in `worker/main.go.md` (presence), `api/main.go.md`,
      `api/config.go.md`, `worker/config.go.md`, their tests, `.env.example.md`,
      `go.mod.md`
   9. `deploy/observability/prometheus.yml.md`, the two Grafana provisioning
      files, `grafana/dashboards/streamforge.json.md` (PromQL), "M8 changes"
      in `deploy/docker-compose.yml.md`
   10. Web: `web/components/charts/ColumnChart.tsx.md`, "M8 changes" in
       `DailyViewsChart.tsx.md`, `web/lib/system.ts.md`, `system.test.ts.md`,
       `web/app/system/page.tsx.md`, "M8 changes" in `web/lib/api.ts.md`,
       `web/components/SiteHeader.tsx.md`
   11. `web/e2e/system-observability.mjs.md`

## Coming later
- `INTERVIEW_PREP.md` (M12)
- One `milestones/MX-summary.md` per milestone, each with 10 interview
  questions and 5 teach-back questions.
13. `milestones/M9-summary.md`, then the M9 walkthroughs in this order:
   1. `bench/loadtest.sh.md` (**the rehearsal theatre**), `bench/cmd/loadseed/main.go.md`
      (and the seeder bug), `main_test.go.md`
   2. `bench/k6/lib.js.md` (**the REHEARSAL badges**), `api-read.js.md`
      (open model), `viewers.js.md`, `uploads.js.md`
   3. `api/internal/httpapi/observe_test.go.md` and "M9 changes" in
      `observe.go.md` (the `load_test` log field and span attribute)
   4. `bench/endpoint-cost.sh.md` (**cost per request, how the bottleneck
      was found**), `bench/sql/explain-read-queries.sql.md`
   5. `api/internal/httpapi/trending_cache.go.md` (**the fix**),
      `trending_cache_test.go.md`, "M9 changes" in `server.go.md`,
      `analytics_handlers.go.md`, `view_handlers_test.go.md`
   6. "M9 changes" in `pkg/store/feed.go.md` (related as two index scans),
      `feed_test.go.md`
   7. "M9 changes" in `pkg/store/storetest/storetest.go.md`,
      `worker/internal/runner/runner_test.go.md`, then
      `worker/internal/runner/throughput_test.go.md`
   8. `bench/sql/explain-claim.sql.md`,
      `pkg/store/migrations/00008_jobs_claim_index.sql.md`, "M9 changes" in
      `00001_init.sql.md`, `pkg/queue/postgres.go.md`, `queue_test.go.md`
   9. `bench/charts/api_read_p95.py.md`; then read `docs/BENCHMARKS.md` and
      `bench/results/2026-12-19-m9-load-tests.md` in the streamforge repo
