# `server/src/models/Like.ts`: one user liking one post

## What this file is for
A document per like: `{ post, user, createdAt }`.

**Hostel analogy.** The "+1" signature book next to the notice: one line per person per notice,
and the book refuses a second line from the same person.

## Concepts first used here

### Unique index as the source of truth for "is this a new like?"
`{ post: 1, user: 1 }` unique. The service tries to insert; if MongoDB says "duplicate key"
(11000), the like already existed, so the counter is **not** incremented. Only a successful
insert does `$inc: { likeCount: 1 }`. Five parallel likes → one document, `likeCount` 1 (tested).

The same index answers "which of these 20 posts did I like?":
`Like.find({ post: { $in: ids }, user: me })`. The index starts with `post`, then `user`, so each
of the 20 lookups is an exact index hit.

### `{ user: 1 }`
For account deletion: "all likes by this user".

## Compare: friend requests
Same "unique index guards a race" pattern as `FriendRequest` (M2). It's the most reused idea in
this codebase: code checks give nice messages, the index gives the guarantee.
