# `client/src/pages/PostPage.tsx`: one post with its comments

- `useParams()` reads `:id`; `= ''` default keeps the type a string.
- 404 `POST_NOT_FOUND` covers both "deleted" and "not allowed to see it". The server deliberately
  doesn't say which (it would reveal that a private post exists), so the page says "This post isn't
  available" for both. `VALIDATION_FAILED` (a malformed id in the URL) gets the same message.
- `showCommentLink={false}`: we're already on the comments page.
