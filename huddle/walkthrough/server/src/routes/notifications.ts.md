# `server/src/routes/notifications.ts`: REST endpoints for notifications

## What this file is for
Three endpoints: the paginated list, the unread count (for the bell badge), and "mark all read".

## Block by block
- **`GET /`**: `{ items, nextCursor }`, newest first.
- **`GET /unread-count`**: `{ count }`. Small and cheap, so the badge can be loaded on every page
  and refetched after a reconnect.
- **`POST /read`**: 204. Marks all as read (no per-item read: opening the page is "I've seen them").

## What would break if removed
The bell badge would have no source; notifications would only exist as live events, lost while offline.
