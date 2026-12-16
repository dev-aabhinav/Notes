# `server/src/models/Comment.ts`: comments

## What this file is for
`{ post, author, text (1–500), createdAt }`, a separate collection with a `commentCount` counter
on the post (ADR 0026).

## Indexes
- `{ post: 1, createdAt: 1, _id: 1 }`: comments of one post, **oldest first**, cursor-paginated.
  Oldest first because comments read like a conversation (newest-first suits feeds).
- `{ author: 1 }`: account deletion finds all comments by a user.

## Why `required: true` on text but the schema also says min 1
Zod (`createCommentSchema`) trims and rejects empty text with a clean 400 before the database is
touched. The Mongoose rule is a second net if some future code path forgets validation.
