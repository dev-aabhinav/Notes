# `server/src/schemas/posts.ts`: validation for posts, comments, stories

- `createPostSchema`: `text` trimmed, ≤ 2,000, defaults to `''` (an image-only post is fine;
  "text or images" is checked in the service, because files aren't part of the body schema).
- `createCommentSchema`: trimmed, 1–500. `'   '` becomes `''` and fails `min(1)`, so whitespace-only
  comments are rejected (tested).
- `createStorySchema`: caption ≤ 200, optional.
- `commentParams`: both ids in `/posts/:id/comments/:commentId` must be valid ObjectIds.
- `timeCursor`: `{ t: z.iso.datetime(), id }`. `z.iso.datetime()` is Zod 4's ISO-8601 check.

Why do limits live in the models (`MAX_POST_TEXT`…) and get imported here? One number, one place:
the database rule and the API rule can't disagree.
