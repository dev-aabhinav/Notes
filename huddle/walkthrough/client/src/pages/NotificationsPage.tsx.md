# `client/src/pages/NotificationsPage.tsx`: `/notifications`

## What this file is for
Lists notifications newest first (with Load more); each links to where it matters (the post, the
friend's profile, the requests page). Unread ones have a tinted background.

## Concepts first used here

### Exhaustive `switch` over a union
`describe(n)` switches on `n.type`. Because the type is a union of four strings and every case
returns, TypeScript knows the function always returns. Adding a fifth type on the server (and in
`types.ts`) makes this a compile error until it is handled.

### Mark read without losing the highlight
Opening the page calls `markNotificationsRead` once (if something is unread). The mutation sets the
badge count to 0 directly instead of invalidating, so the list is NOT refetched: the user still
sees which ones were new. Next time the list loads, they show as read.

What would break if removed: the bell badge would never go down.

## Updated in M6

`call_missed` reads "You missed a call from X" and links to `/calls`.
