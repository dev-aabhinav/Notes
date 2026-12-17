# `client/src/pages/FriendsPage.tsx`: requests, suggestions, friends

## What it does
Two columns on wide screens (`md:grid-cols-2`), one on phones:
- left: incoming **friend requests** (Accept/Decline), **people you may know** (with mutual count and
  Add), **sent requests** (Cancel, shown only if any);
- right: **your friends**, with Load more.

## Block by block
- Four queries run in parallel when the page opens; RTK Query deduplicates with the header's
  incoming-requests query (same endpoint, same cache entry, one request).
- `Section`: a tiny local component for the repeated card + heading.
- After any action, `FRIENDSHIP_TAGS` invalidation refetches every list here, so an accepted
  request moves from "Friend requests" to "Your friends" by itself, and the header badge drops.
- Suggestions come from the server (friends of friends, ranked by mutual count; ADR 0025).
- Only accept/send errors are displayed; reject/cancel failures are rare and the list refetch shows
  the true state anyway. (A simplification to remember.)
