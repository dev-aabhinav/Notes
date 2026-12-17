# `client/src/api/usersApi.ts`: profiles, search, avatar

## What this file is for
Endpoints for `/api/users/*`: a profile, search, a user's friends and posts, editing yourself and
your avatar.

## Concepts first used here

### Infinite queries (cursor pagination on the client)
The server returns `{ items, nextCursor }` (ADR 0022). `build.infiniteQuery<Page, Arg, PageParam>`
tells RTK Query:
- `initialPageParam: ''`: the first page has no cursor.
- `getNextPageParam: (last) => last.nextCursor ?? undefined`: the next page's cursor, or
  `undefined` = "no more pages" (`hasNextPage` becomes false).
- `query({ queryArg, pageParam })`: builds the request for one page.

The hook returns `data.pages` (an array of pages) plus `fetchNextPage`, `hasNextPage`,
`isFetchingNextPage`. The UI flattens with `data.pages.flatMap((p) => p.items)`. All pages of one
list share one cache entry, so going back to the feed shows everything you had scrolled through.

### Tags with ids
`{ type: 'Profile', id: username }` lets a mutation invalidate one profile. Invalidating the plain
`'Profile'` hits every Profile tag, with or without id.

### `FormData` uploads
`new FormData(); body.append('avatar', file)` makes a `multipart/form-data` body, what multer on
the server expects. Never set `Content-Type` yourself: the browser adds it **with the boundary
string**; a hand-written header has no boundary and the server can't parse the body.

### `encodeURIComponent`
A username is safe today (`[a-z0-9_]`), but encoding path segments is a habit that prevents `../`
or `?` from changing the URL if rules ever loosen.

## Block by block
- `syncAccount`: after `updateMe`/`setAvatar`/`removeAvatar`, put the returned account in the auth
  slice, so the header updates at once.
- `getUserPosts` provides `Feed` with id `user:<name>`: `createPost` invalidates plain `'Feed'`,
  so your own profile's post list refreshes too.
- Avatar mutations invalidate `Feed`, `Friends`, `Stories`, `Profile`: your face appears in all of
  them.

*Set `Content-Type: multipart/form-data` by hand and:* uploads fail with 400 because the body has no
boundary.
