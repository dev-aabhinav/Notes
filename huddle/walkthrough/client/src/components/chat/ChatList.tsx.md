# `client/src/components/chat/ChatList.tsx`: the list of chats

## What this file is for
Every chat, most recent activity first: avatar (green dot if the direct-chat partner is online),
name (bold if unread), preview of the last message ("You: ..." or "📷 Photo"), time, unread badge,
and a "+ New group" toggle.

## Concepts first used here

### The list reorders itself without refetching
When a message arrives, `applyMessageToChatList` moves that chat to the top of the cached first
page and updates its preview and counter. This component just renders the cache.

### Unread computed on the client
`unreadCount(chat, me.id)` = `lastSeq − my lastReadSeq`. The server sends the same chat object
to everyone; each client works out its own number.

### Watching presence for what's on screen
The ids of direct-chat partners are joined into a string (`peerIds`) so the effect re-runs only
when the set of people changes, not on every render (arrays are new objects each render, strings
compare by value). `watchPresence` asks the server once and again after each reconnect.

### `NavLink` with `isActive`
Highlights the open chat on wide screens where list and chat are side by side.

## What would break if removed
`peerIds` as a string: the effect would run on every render and spam `presence:get`.

## Updated in M6

A "Calls" link in the chat list header, to the call history.
