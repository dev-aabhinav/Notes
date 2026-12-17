# `client/src/lib/chat.ts`: naming a chat

- **`chatPeer(chat, myId)`**: the other member of a direct chat, or `null` for groups (or if they
  deleted their account and were left out of `members`).
- **`chatTitle(chat, myId)`**: the group's name, else the peer's name, else "Deleted user".

Used by the list, the conversation header and the presence hook, so every screen names chats the same way.
