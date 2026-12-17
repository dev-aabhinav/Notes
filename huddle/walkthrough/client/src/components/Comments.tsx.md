# `client/src/components/Comments.tsx`: comment list and form

## What it does
On the post page: comments oldest first with "Load more", a delete ✕ where allowed, and a form.

## Block by block
- `useGetCommentsInfiniteQuery(post.id)`: one cache entry per post holding all loaded pages;
  `data.pages.flatMap((p) => p.items)` turns pages into one list.
- Delete ✕ appears if you wrote the comment **or** you own the post: the same rule as the server's
  `removeComment` (403 otherwise). The `aria-label` names whose comment it deletes.
- Form: `maxLength={500}` (server's `MAX_COMMENT_TEXT`), Send disabled when blank or sending. On
  success the input clears; `addComment` invalidates this post's `Comments`, the `Post` (count) and
  `Feed` (count on cards).
- Loading, error and empty states each have their own line, so the user is never left with a blank box.

## Trade-off
Comments aren't optimistic: a comment needs a server id and timestamp, and posting one is less
frequent than liking. The refetch makes it appear a moment later, with real data.
