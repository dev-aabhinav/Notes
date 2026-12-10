# `web/app/studio/videos/[id]/page.tsx`

## What this file is for (plain English first)
One film's page in the director's office: its title and status, the live
pipeline, the details form, and a Watch button once it is ready.

## Concepts introduced here
- **Lifting state up through a callback**: `PipelineView` owns the
  polling; it reports each answer through `onChange`, and the page uses it
  for the header (title, badge, duration) and the form. One poller, not two.
- **`key` to reset a component**: `<VideoDetailsForm key={video.id}>` gives
  a different video a fresh form instead of keeping the old one's typing.

## Block by block
- Logged out (`me === null`) → a login link. While the session loads
  (`undefined`), the pipeline is not mounted yet.
- Header: back link, title, `StatusBadge`, duration, Watch when ready.
- Pipeline section with a note that all qualities share one progress bar
  (one FFmpeg pass).
- Details section unless removed/abandoned; `onSaved` merges the new title
  and description into the stored answer so the header updates at once.

## What would break if removed
The pipeline view after upload would still work on the main studio page,
but there would be no way back to a video's progress or details later.

## M7 changes
- When the video is ready, shows `VideoAnalyticsSection` (totals, views
  per day, retention). Not for processing/failed videos: they have no
  views.
