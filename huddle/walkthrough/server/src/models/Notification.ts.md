# `server/src/models/Notification.ts`: "Asha liked your post"

## What this file is for
Stored notifications: who gets it, what happened, who did it, which post (if any), read or not.

## Concepts first used here

### `as const` arrays as the single source of a union type
```ts
export const NOTIFICATION_TYPES = ['friend_request', ...] as const;
export type NotificationType = (typeof NOTIFICATION_TYPES)[number];
```
`as const` keeps the exact strings (not just `string[]`). `(typeof X)[number]` means "the type of
any element", giving `'friend_request' | 'friend_accepted' | ...`. The same array feeds the
Mongoose `enum` (runtime check) and the TypeScript type (compile-time check), so they can't drift.

### TTL index for automatic cleanup
`{ createdAt: 1 }, { expireAfterSeconds: 90 days }`: MongoDB deletes notifications 90 days after
they were made (a background job checks about once a minute). No cron job of ours needed.

### Partial unique index as spam protection
Like → unlike → like → unlike... would send the post's author a notification each time. The
unique index on `{ user, actor, post }`, **only for `type: 'post_liked'`**, allows one such
notification per person and post. The second insert fails with a duplicate-key error, which the
notification service ignores. Comments are not covered (two comments are two real events).

## Block by block
- **Fields**: `user` (recipient), `type`, `actor` (who caused it), `post` (likes/comments only),
  `read`. Only `createdAt` is kept.
- **`{ user, createdAt: -1, _id: -1 }`**: my notifications, newest first, cursor-paginated.
- **`{ user, read }`**: the unread count (`countDocuments({ user, read: false })`) and "mark all
  read" (`updateMany`).
- **TTL**: 90 days.
- **Partial unique**: one "liked your post" per person and post.
- **`{ actor }`**: deleting everything a user caused when they delete their account.

## What would break if removed
- The partial unique index: like/unlike spam floods the author's notifications.
- The TTL index: the collection grows forever.
- `{ actor }`: account deletion would scan the whole collection.

## Updated in M6

New type `call_missed` (actor = the caller, no post). Created for every unanswered call:
cancelled, timed out, busy or offline. A declined call creates none: the callee chose not to answer.
