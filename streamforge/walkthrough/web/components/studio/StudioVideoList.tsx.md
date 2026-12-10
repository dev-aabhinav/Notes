# `web/components/studio/StudioVideoList.tsx`

## What this file is for (plain English first)
The director's production sheet: every one of my films in any state, with
a status badge and one line on what is happening right now ("Transcode and
package HLS: 57%", "Waiting to retry (attempt 1 failed)", or the failure
reason). It refreshes every 3 s while anything is still in progress.

## Concepts introduced here
- **Conditional polling**: the interval exists only while `busy` (some
  video not terminal). When all are done, the effect cleans the interval up.
- **`refreshKey` prop**: the parent bumps a number when an upload finishes,
  which triggers `reload()`: a simple way for a sibling component to say
  "something changed".

## Block by block
- `progressText(v)`: failed → reason; queued → waiting (or waiting to
  retry); processing → the current step's label from `WORKER_STEPS` plus
  percent during encode.
- `useApi("/me/videos")`, `useNow()`, `busy`.
- Two effects: reload on `refreshKey`, poll while busy.
- States: loading, error, empty ("No videos yet"), the list. Each row:
  poster (null until ready), title linking to the studio page, badge, age,
  duration, progress line, Details/Watch links.

## What would break if removed
Creators would have no list of their own videos (unpublished ones are not
on the public channel page).
