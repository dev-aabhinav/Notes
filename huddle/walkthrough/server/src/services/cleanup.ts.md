# `server/src/services/cleanup.ts`: delete a user's content

## What this file is for
`deleteUserContent(userId, media, logger)`, called by `auth.deleteAccount` before the user
document is removed. Removes posts (with their comments and likes), the user's likes and comments
elsewhere (fixing counters), stories, and every related image.

## Order and why
1. **Own posts first**, with everything on them. Done first so step 2 doesn't waste time fixing
   counters on posts that are about to vanish.
2a. **Likes on others' posts.** One like per post (unique index), so every liked post loses
   exactly 1: one `updateMany` with `$inc: -1`.
2b. **Comments on others' posts.** Several per post possible, so an aggregation counts them per
   post (`$match` → `$group` by post with `$sum: 1`), then one `bulkWrite` decrements each post by
   its own count.
3. **Stories.**
4. **Images**, best effort.

Each step can safely run again, so if the deletion fails halfway the user just retries (the
account still exists, because the user document is deleted last in `deleteAccount`).

## Tested (`posts.test.ts`)
A user with one own post, a like and two comments on someone else's post deletes their account:
own post gone, the other post shows `likeCount 0, commentCount 1` and only the other person's
comment remains.
