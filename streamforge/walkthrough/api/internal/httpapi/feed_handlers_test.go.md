# `api/internal/httpapi/feed_handlers_test.go`

## What this file is for (plain English first)
Asks the listings desk real HTTP questions and checks the answers: page
sizes, the bookmark slip, poster addresses, and that nonsense slips are
politely refused.

## Concepts introduced here
- **Seeding with SQL instead of the real flow**: `readyVideos` inserts 26
  ready rows directly. Doing 26 real uploads and transcodes would take
  minutes; listings only read these columns.
- **Testing as an attacker would**: `encodeRaw` builds a cursor from any
  text, including an injection attempt.

## Block by block
- `readyVideos(t, e, channelID, n)`: n ready videos one minute apart, the
  last newest; returns their ids.
- `TestFeedPagination`:
  1. 26 videos → page 1 has 24, a cursor, the newest first, the right
     poster URL on `https://media.test`, handle and duration.
  2. Following the cursor → 2 videos, empty cursor, the oldest last.
  3. The channel page pages the same way (24 then 2).
  4. Bad cursors `!!!`, `bm90LWEtY3Vyc29y` and an injection-like one → 400.
- `TestRelatedVideos`: 3 ready videos; related for the oldest returns the
  other 2, newest first. A video still uploading and `not-a-uuid` → 404.

## What would break if removed
Paging and cursor regressions in the HTTP layer would only show up in the
browser.
