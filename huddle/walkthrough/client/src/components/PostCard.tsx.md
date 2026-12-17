# `client/src/components/PostCard.tsx`: one post

## What it does
Author, time (links to the post page), text, images, like button, comments link, and Delete for
your own posts.

## Concepts first used here

### `aria-pressed` (toggle button)
Tells assistive technology the button is a toggle and whether it's on. A screen reader says "Like,
toggle button, pressed". Tests assert `aria-pressed="true"` instead of checking a red heart.

### React escapes text
`{post.text}` is inserted as text, never as HTML. A post containing `<script>alert(1)</script>`
is displayed literally. That's React's default XSS protection; it's lost only with
`dangerouslySetInnerHTML`, which the app never uses (SECURITY.md).

### `<time dateTime>`
Machine-readable timestamp next to the human "5 minutes ago".

## Block by block
- `mine = me?.id === post.author.id`: show Delete only on your posts. Again UX only: the server
  filters by `{ _id, author: me }`.
- `window.confirm` before deleting: cheap protection against a misclick. (A custom dialog would look
  nicer; confirm is accessible and one line.)
- `whitespace-pre-wrap`: keep the author's line breaks; `break-words`: a 200-character URL wraps.
- Images: one image → the `feed` size; several → a 2-column grid of `thumb`s. Each links to `full`
  in a new tab with `rel="noreferrer"` (the new tab can't reach back via `window.opener`, and no
  Referer is sent). Each link has an `aria-label` ("Open image 1 of 2 full size") because the image
  has no description yet (posts don't collect alt text: a known gap).
- Like: `setLike({ postId, liked: !post.likedByMe })`. The optimistic update lives in `postsApi`;
  the card just re-renders from the cache. Disabled while the request runs so fast double clicks
  can't race.
