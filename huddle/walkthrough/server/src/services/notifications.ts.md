# `server/src/services/notifications.ts`: store and push notifications

## What this file is for
Create a notification (and push it live), list them, count unread, mark all read.

## Concepts first used here

### Best-effort side effects
A notification is a **side effect** of a real action (a like, a comment, a friend request). If
storing it fails, the like must still succeed. So `notify` catches every error, logs it and
returns. It never throws. Rule of thumb: the main action must not fail because of a secondary one.

### Expected errors vs real errors
A duplicate-key error is **expected** (the partial unique index blocks a second "liked your post"
from the same person after unlike/like). It is silently ignored. Anything else is logged as a
warning, because it means something is actually wrong.

### Store, then push
Same rule as messages: write to MongoDB first, then `hub.toUsers([recipient], 'notification:new')`.
A user who is offline loses nothing: the list and the unread count come from the database.

### Populate for the push
The pushed notification includes the actor's name and avatar, so it is re-read with
`populate('actor', SUMMARY_FIELDS)` before sending. One extra read per notification; simpler
than building the summary by hand.

## Block by block
- **`NotificationView`**: `{ id, type, actor (null if deleted), postId, read, createdAt }`.
- **`notify`**: skip if user === actor (no "you liked your own post"); create; populate; push.
- **`list`**: newest first with the shared time cursor (`afterTimeCursor`, ADR 0022).
- **`unreadCount`**: `countDocuments({ user, read: false })`, served by the `{ user, read }` index.
- **`markAllRead`**: one `updateMany`. The web app calls it when the notifications page opens.

## What would break if removed
- The try/catch: a database hiccup in notifications would make likes and friend requests fail.
- The self check: liking your own post notifies you.
- Ignoring duplicate key: every repeated like would log a warning.
