# `client/src/api/chatsApi.ts`: chat and notification endpoints

## What this file is for
RTK Query endpoints for `/api/chats` and `/api/notifications`, injected into the shared `api`.

## Concepts first used here

### A cache that is patched, not refetched
`getMessages` provides **no tags**, so no mutation or invalidation ever refetches it. It is
updated only by the realtime layer (`updateQueryData`). Refetching would replace every loaded page
and lose the scroll position. `keepUnusedDataFor: 300` keeps a chat's history for 5 minutes after
you leave it, so going back is instant (and catch-up keeps it current meanwhile).

### Seq numbers as page params
History pages: first page with no param, then `before=<nextCursor>` (the lowest seq loaded).

### A query used as a one-off fetch
`getMessagesAfter` is called only by catch-up, with `forceRefetch` and `subscribe: false`, and
`keepUnusedDataFor: 0`: it is a typed fetch whose result is merged elsewhere and then dropped.

### `FormData` for uploads
`sendImageMessage` builds `FormData` (`clientMessageId`, `text`, `image`); the browser sets the
multipart `Content-Type` with its boundary itself, so we must not set it.

### `onQueryStarted` to update another cache
`markNotificationsRead` waits for success, then sets the cached unread count to 0. Invalidating
would refetch the list and remove the "new" highlight while the user is reading it.

## Block by block
`getChats` (infinite, tag `Chats`), `getChat` (tag `Chat`/id), `getMessages`, `getMessagesAfter`,
`openDirectChat`, `createGroup`, `leaveChat` (invalidate `Chats`), `sendImageMessage`,
`getNotifications`, `getUnreadNotificationCount` (tag `Notifications`), `markNotificationsRead`.

## What would break if removed
Tags on `getMessages`: every new chat or leave would reset open conversations to the first page.
