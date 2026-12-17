# `client/src/api/postsApi.ts`: feed, posts, likes, comments

## What this file is for
Endpoints for the feed, a single post, creating/deleting posts, liking, and comments. The
interesting part is the **optimistic like**.

## Concepts first used here

### Optimistic update
Hostel analogy: you tell your friend "I've booked the badminton court" *as you walk to the office*.
If the office says no, you tell them "sorry, cancelled". Most of the time it was true, and nobody
waited.

In code: patch the cache **before** the request, keep an **undo**, then either replace the guess
with the server's real numbers or run the undo.

```mermaid
sequenceDiagram
    participant U as User
    participant C as Cache (feed, profile lists, post page)
    participant S as Server
    U->>C: click ❤️ → likedByMe=true, likeCount+1 (instant)
    C->>S: PUT /posts/p1/like
    alt success
      S-->>C: {likeCount: 8, likedByMe: true} → overwrite with real numbers
    else failure
      S-->>C: 404 / network error → undo patches
    end
```

### Immer patches and undo
`dispatch(updateQueryData(...))` returns `{ patches, inversePatches, undo }`. If `patches` is empty,
nothing changed (the post wasn't in that cache), so there's nothing to undo.

### `selectCachedArgsForQuery`
Lists the arguments of every cached `getUserPosts` entry (`['asha', 'ravi']`), so we can patch the
post wherever it appears. `getUserPosts` belongs to `usersApi`, so its util is used for it.

## Block by block
- `getFeed`: infinite query, tag `{ type: 'Feed', id: 'mine' }`.
- `createPost`: JSON when there are no images; FormData (field `images`, repeated) when there are.
  Invalidates `'Feed'` → your feed and profile lists refetch.
- `deletePost`: invalidates `Feed` and that `Post`.
- `setLike({ postId, liked })`: PUT to like, DELETE to unlike (both idempotent on the server).
  - `apply(post, next?)`: without `next`, the guess (flip, ±1, only if the state really changes);
    with `next`, copy the server's numbers.
  - `patchEverywhere(next?)`: feed + each cached profile list + the single-post cache; collects undo
    functions; returns one function that runs them all.
  - `rollback = patchEverywhere()` → `await queryFulfilled` → `patchEverywhere(data)` or `rollback()`.
- Comments: infinite, oldest first. `addComment`/`deleteComment` invalidate that post's comments,
  the post (its `commentCount`) and `Feed` (the count on the card).

## Trade-off
A new list that can hold posts must be added to `patchEverywhere`, otherwise it shows a stale count
until it refetches (written down in ADR 0028).

*Remove the rollback and:* a failed like stays red on screen although the server never saved it.
