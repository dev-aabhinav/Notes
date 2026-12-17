# `client/src/pages/ChatsPage.tsx`: `/chats` and `/chats/:id`

## What this file is for
The chat screen layout. On wide screens (`md:` and up) a two-column grid: list on the left,
conversation on the right. On phones, one at a time: `/chats` shows the list, `/chats/:id` the
conversation (with a back arrow in its header).

## Concepts first used here

### One route component, two URLs
Both routes render `ChatsPage`; `useParams().id` decides what is shown. Tailwind's `hidden md:block`
hides a column on small screens only.

### `key` to reset a component
`<Conversation key={id} ... />`: when the id changes, React throws away the old component and
mounts a new one, so typed text, typing timers and scroll position don't carry over to another chat.

### `100dvh`
"Dynamic viewport height": on phones it accounts for the browser's address bar appearing and
disappearing, unlike `100vh`. The composer stays on screen.

## What would break if removed
Without `key`, half-typed text would follow you into the next chat, and its typing signal would go
to the wrong chat.
