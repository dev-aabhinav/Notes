# M3 tests: `posts.test.ts`, `stories.test.ts`

136 server tests after M3 (114 before, 22 new).

## Patterns first used here

### A hand-written failing dependency
The "flaky" `MediaStore` in `posts.test.ts` fails on the 2nd upload. Proves `uploadAll` deletes the
others and that no post is saved. A fake with a scripted failure is the simplest way to test error
paths of outside services.

### Forcing identical timestamps
`Post.insertMany` with a fixed `createdAt` for 7 posts, then paging by 3. Without the `_id`
tiebreak this test fails. Good tests target the exact edge the design exists for.

### Time travel without waiting
Stories don't wait 24 hours: the test sets `expiresAt` in the past with `updateOne`, then checks
the tray hides it at once, and calls `sweepExpiredStories` directly (not via the timer).

### Simulating two instances
`Promise.all([sweep(), sweep()])` = two servers sweeping at the same moment; assert each image
destroyed once.

### Test isolation lesson
The sweeper test first expected exactly 3 removals and got 4: an earlier test in the same file had
left an expired story in the shared database. The code was right, the test's assumption was wrong.
Fix: count what is expired before sweeping. Tests that share a database must not assume it's empty.

## Coverage
| File | Covers |
|---|---|
| `posts.test.ts` | JSON and multipart creation, three image sizes, empty/too long/5th image/fake image, rollback on failed upload, feed contents and order, 7 same-time posts paginated, privacy (403 list, 404 post/like/comment), public profile posts, 5 parallel likes → 1, idempotent unlike, comments order/pagination/count, empty comment, who may delete comments, post deletion cascade and image deletion, account deletion counters |
| `stories.test.ts` | 24 h expiry and URL, friends-only, views idempotent, viewers author-only, tray order, instant hiding of expired, parallel sweepers, 20-story cap, delete, 400 without image, 503 without Cloudinary |
