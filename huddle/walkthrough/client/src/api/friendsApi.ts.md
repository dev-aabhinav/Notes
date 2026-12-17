# `client/src/api/friendsApi.ts`: friend list, requests, suggestions

## What this file is for
Endpoints for `/api/friends/*`. Every write invalidates the same list of tags.

## Block by block
- `FRIENDSHIP_TAGS`: becoming friends changes your friend list, requests, suggestions, both
  profiles (relationship button, privacy), the feed (their posts appear) and stories (theirs
  appear). One shared constant means a new view only needs its tag added in one place.
  `as const` keeps the literal types so TypeScript accepts them as tag names.
- `getMyFriends`: infinite query (cursor `nextCursor`).
- `getSuggestions`, `getIncomingRequests`, `getOutgoingRequests`: small, bounded lists, plain queries.
- Mutations take the minimum the server needs: username to send, request id to accept/reject/cancel,
  user id to unfriend.

## Trade-off
Invalidation is coarse: accepting one request refetches up to six lists. That's a few small GETs, and
it's always correct. Precise cache patching would save requests but every patch is a place to get
the state wrong; we only do that for likes (frequent, and visible lag hurts).

*Forget `'Feed'` in the tags and:* after accepting a friend, their posts appear only after reload.

## Updated in M5
`FRIENDSHIP_TAGS` is exported, so the realtime layer can invalidate exactly the friend-related
caches when `friends:changed` arrives or after a reconnect.
