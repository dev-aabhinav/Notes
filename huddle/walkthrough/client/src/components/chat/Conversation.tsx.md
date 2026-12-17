# `client/src/components/chat/Conversation.tsx`: one open chat

## What this file is for
The right-hand pane: header (name, presence or "typing…", Leave for groups), a "Reconnecting…"
banner, the message log (history + unsent outbox items), receipt text, and the composer
(text over the socket, photos over REST, typing signals).

## Concepts first used here

### Two sources, one list
Confirmed messages come from the RTK Query cache (`useGetMessagesInfiniteQuery`); unsent ones from
the outbox in the chat slice. They are rendered one after the other: confirmed (oldest at top,
so the newest-first pages are reversed with `toReversed()`, which returns a copy instead of
reversing in place), then pending ones with "Sending…" or an error and **Retry**. When the ack
arrives, the item leaves the outbox and appears in the cache: same text, now with a time and receipt.

### Receipt label from high-water marks
Only my newest message shows a receipt. Direct chat: "Seen" if the other person's
`lastReadSeq ≥ seq`, else "Delivered" if `lastDeliveredSeq ≥ seq`, else "Sent". Group: "Seen by N"
or "Seen by everyone". No per-message flags needed (ADR 0021).

### Marking read only when visible
An effect calls `realtime.markRead(chatId, lastSeq)` when there is something unread **and**
`document.visibilityState === 'visible'`. It also listens for `visibilitychange`, so a chat open
in a background tab is marked read when you switch back, not while you aren't looking. Otherwise
the sender would see "Seen" for a message nobody saw.

### Typing signals without flooding
`onChange` sends `typing: true` once when typing starts (a ref remembers it is active), then
restarts a 3 s idle timer on each keystroke; when it fires, `typing: false`. Sending the message
or leaving the chat (effect cleanup) also stops it. A `useRef` holds this because it must survive
renders without causing them.

### Scroll to the newest message only when it changes
`newestKey` = id of the newest message + number of pending ones. The effect scrolls to the bottom
when it changes; loading older pages at the top doesn't change it, so the view doesn't jump.

### `aria-live` and `role="log"`
The status line ("Asha is typing…", "online") is `aria-live="polite"`, so screen readers announce
changes. The message list is `role="log"`, the ARIA role for a list where new entries are appended.

### Images over REST, then into the same pipeline
Picking a photo calls `sendImageMessage` (multipart) with its own UUID. The response's message is
passed to `realtime.received`, the same `receive` used for socket messages, so it appears
instantly and is deduped against the `message:new` broadcast that also arrives.

## Block by block
- **`receiptLabel`**, **`usePresenceLine`** (asks the realtime object to watch the peer's presence).
- **`Conversation`**: queries, derived values, mark-read effect, scroll effect, loading / not found
  (`CHAT_NOT_FOUND` after leaving or for strangers) / error states, header, banner, log, composer.
- **`MessageComposer`**: typing logic, `onSubmit` → `realtime.sendText`, `onImage` (5 MB check
  in the browser first, same as the server's limit).

## What would break if removed
- The visibility check: "Seen" would be sent for chats open in hidden tabs.
- The typing idle timer: "typing…" would stay on after the person stopped (until the 6 s expiry).
- Rendering the outbox: messages would vanish between pressing Send and the ack, and failed ones
  would be lost silently.

## Updated in M6

In a direct chat, the header shows `<CallButtons peer={peer} />` (📞 and 🎥). Group chats have
no call buttons (calls are 1:1).
