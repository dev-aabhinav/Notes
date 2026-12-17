# `server/src/services/posts.ts`: feed, posts, likes, comments

## What this file is for

All post logic behind `/api/posts` and `GET /api/users/:username/posts`.

**Hostel analogy.** The common-room board clerk: pins notices (with photos sent to the studio),
reads out "your board" (your and your friends' notices, newest first), keeps the "+1" book and the
comment book, and only lets you see notices you're allowed to.

## Concepts first used here

### `Promise.allSettled` vs `Promise.all`
`Promise.all` rejects as soon as **one** promise fails, and you lose track of the others.
`allSettled` waits for **all** and tells you which succeeded. `uploadAll` needs that: if image 2 of
3 fails, it must delete images 1 and 3 that did upload, then answer `502 UPLOAD_FAILED`. No
half-posted posts, no orphaned files (tested with a "flaky" media store).

### 502 Bad Gateway
"An upstream service I depend on failed". Right for Cloudinary errors: not the client's fault (4xx),
not our bug (500).

### Fan-out on read
The feed is computed when you ask for it: `Post.find({ author: { $in: [me, ...friends] } })`. The
alternative (fan-out on write: copy each new post into each friend's feed list) makes reads trivial
but turns one post into up to 1,000 writes. Our friend cap and the SORT_MERGE index make reading
cheap enough (ADR 0026).

### Avoiding N+1 queries
`toViews` gets `likedByMe` for a whole page with ONE query
(`Like.find({ post: { $in: ids }, user: me })`) and a `Set` for lookups. The naive version asks
"did I like this?" once per post: 20 posts = 20 extra queries (the "N+1 problem").
`populate('author', SUMMARY_FIELDS)` likewise loads all authors of a page in one extra query.

### `.lean<LoadedPost[]>()`
Plain objects, typed by us (populate changes the shape, so we tell TypeScript what comes back).

## Block by block

### `uploadAll` and `destroyAll`
Exported because `cleanup.ts` reuses `destroyAll`. `destroyAll` is best effort: each failure is
logged, never thrown.

### `create(userId, text, files)`
1. Nothing at all → `400 POST_EMPTY`. Files but no Cloudinary → `503`.
2. Upload all images (folder `huddle/posts`).
3. `Post.create`. If **that** fails, delete the uploaded images, then rethrow. Order: upload
   first, then save, then clean up on failure: the database never points at a missing image.

### `page(authorIds, viewerId, limit, cursor)`
Shared by feed and profile posts: cursor → filter, sort `(createdAt, _id)` desc, limit+1, populate
authors, `toPage`, `toViews`.

### `loadVisiblePost(viewerId, postId)`
Post exists, author exists, `canSeeDetails(author, viewer)` (the M2 privacy rule) → else `404`.
Used by get, like, unlike, comments. One rule, applied everywhere a post is touched.

### `remove`
`findOneAndDelete({ _id, author: userId })`: ownership is part of the filter. Then comments and
likes in parallel (`Promise.all`), then images.

### `like` / `unlike` / `likeState`
- like: visible? → insert Like → only if that worked, `$inc +1`. Duplicate (11000) = already liked
  → do nothing. Any other error → rethrow.
- unlike: `deleteOne`, and only if `deletedCount === 1`, `$inc -1`. Two parallel unlikes: only
  one deletes, so the counter drops once.
- Both return fresh `{ likeCount, likedByMe }` so the UI can't drift.
- HTTP: `PUT` and `DELETE` on "my like" are idempotent by definition, matching the behaviour.

### Comments
Oldest first with `afterTimeCursor(after, 'asc')`; `addComment` then `$inc commentCount`;
`removeComment`: the comment's author **or** the post's author (moderating your own post). Others
get `403`: they can already see the comment, so 403 reveals nothing (contrast: hidden posts → 404).

## What would break if removed
- The `deletedCount === 1` check: double-unlike would drive `likeCount` negative.
- `loadVisiblePost` in `like`: anyone could like (and so detect) private posts by guessing ids.

## Updated in M5: notifications
- New dependency: `notifications`.
- **Like**: `post_liked` to the author, only when the like is new (a duplicate like throws before
  reaching this line). Liking your own post notifies nobody (checked inside `notify`). Like →
  unlike → like again gives the author one notification (unique index, see `Notification.ts`).
- **Comment**: `post_commented` to the author (each comment is a separate notification).
- Both are awaited but can't fail the request: `notify` never throws.
