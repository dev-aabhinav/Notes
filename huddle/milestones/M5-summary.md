# M5 summary: real-time chat, presence and notifications

## What was built and why

| Built | Why |
|---|---|
| Socket.IO on the same port as the API, typed event maps (`realtime/events.ts`) | push events both ways with acks and rooms (ADR 0006); typos in event names are compile errors |
| Handshake auth with the access token in `auth.token`; socket closed at token expiry and on log-out-everywhere / password change / account deletion | a socket must not outlive its session (ADR 0029) |
| Chats: 1:1 (one per pair, friends only) and groups (≤ 50, friends only), leave, last out deletes | the chat model; `directKey` unique index makes "Message" idempotent |
| Messages with **persist → ack → broadcast**, `clientMessageId` idempotency, per-chat `seq` from an atomic `$inc` that also checks membership | no lost, duplicated or reordered messages (ADR 0021 + amendment) |
| History (`before`) and catch-up (`after`) over REST; client catches up on every reconnect | anything missed while offline comes back in order |
| Receipts as per-member high-water marks (`lastDeliveredSeq`, `lastReadSeq`) with `$max`; broadcast only on change | one number per member instead of a flag per message |
| Unread counts computed on the client (`lastSeq − lastReadSeq`) | one chat object can be pushed to the whole room |
| Typing relayed (never stored), only within the chat's room | cheap, private |
| Presence: per-user socket count in memory behind an interface; online/offline + `lastSeenAt` to friends only | tabs don't flicker; Redis in M7 without changing callers |
| Image messages over REST (multipart), same send path and broadcast | sockets are capped at 64 KB; uploads already have type and size checks |
| Notifications (friend request/accepted, like, comment), best effort, one "liked" per person and post, 90-day TTL, pushed live | the bell; never breaks the main action |
| `friends:changed` events | replaced M4's 60-second polling |
| Socket rate limit (30 msgs / 10 s per user), 64 KB frames, Zod on every payload | abuse limits like REST |
| Web app: chat list, conversation, new group, notifications page, live nav badges, Message button on friends' profiles, "Reconnecting…" banner | everything usable from a browser |
| Client realtime layer: outbox with retries using the same id, cache patching, catch-up, re-auth on refused/closed sockets | the client half of ADR 0021 |
| Tests: server 174 (38 new: 20 chat, 14 socket, 4 notifications), client 29 (16 new with a `FakeSocket`); mutation checks | proves the guarantees, not just the happy path |
| Docs: `SOCKET_EVENTS.md`, API chats/notifications, ADR 0029, ADR 0021 amendment, ARCHITECTURE section 6, SECURITY v5 | |

Checks: lint, format, typecheck, build, all tests; CI green on `eb795c7`. A two-browser Playwright
walkthrough on the local stack passed (live messages, typing, Seen, presence, offline send +
catch-up, groups, phone layout). Timings seen in it are single manual samples, **not benchmarks**,
and are not quoted anywhere. Load testing is M7.

```mermaid
flowchart LR
  subgraph Browser
    UI[Conversation / ChatList] -- sendText --> OB[outbox]
    OB -- "message:send (ack, retry same id)" --> S
    RT[realtime.ts] -- patch --> C[RTK Query cache]
    C --> UI
  end
  S[Socket.IO server] --> CS[chats.send]
  CS -- "$inc seq + insert" --> DB[(MongoDB)]
  CS -- "message:new to chat room" --> S
  S -- events --> RT
  RT -- "on reconnect: GET messages?after=N" --> REST[REST API] --> DB
```

## Key decisions and trade-offs

1. **Persist before broadcast** (ADR 0021). Cost: every message waits for a database write
   (a few milliseconds locally). Benefit: nobody ever sees a message that isn't stored.
2. **Gaps in `seq` allowed** (amendment). Taking the number and inserting are two writes; a
   transaction per message to close gaps isn't worth it, because nothing waits for a missing number.
   Side effect: an unread count can be one too high after a failed send (rare; reading resets it).
3. **Text over the socket, images over REST.** Two paths, one `send` function.
4. **Auth once per connection + expiry timer + disconnect on revoke** (ADR 0029) instead of a
   check per event. Cost: sockets reconnect every 15 minutes (catch-up covers the gap).
5. **Presence in memory now.** Correct for one instance only; the interface is ready for Redis
   (M7). Counted before any `await` after CI exposed a race (see below).
6. **Client computes unread.** The server's chat view is the same for everyone, so one push
   reaches the whole room; the client does one subtraction.
7. **Cache patching instead of refetching** for messages (keeps scroll position, no request per
   message); invalidation only for rare events and after reconnect.
8. **Best-effort notifications**: a failure is logged, never thrown. Cost: a rare missing notification.
9. **`VITE_SOCKET_URL`** because the web host can't proxy WebSockets; REST stays same-origin for
   the cookie.

## Bugs found during M5 (good interview stories)

- **Presence race (found by CI).** A new tab's presence was counted only after loading its chat
  list; closing the old tab during that read told friends "offline" while a tab was open. Locally
  the database was fast enough to hide it; the slower CI runner exposed it. Fix: count the socket
  first. Verified by putting the old order back with a 50 ms delay: the test failed.
- **Flaky test, not flaky code.** The receipt test waited a fixed 500 ms; on CI the event came later.
  Fix: wait for the event itself (`nextEvent`), keep fixed windows only for "nothing else arrives".
- **Deleted user's words in a group preview.** Found while writing the cleanup walkthrough: the chat
  list's `lastMessage` copy kept their text. Test written first (it failed), then fixed.

## How to run it

```bash
docker compose up -d --wait mongo redis
```
```bash
npm run dev:server
```
```bash
npm run dev:client
```
Open http://localhost:5173 in a normal window and a private window, sign up two users (codes are
printed in the API terminal), make them friends, then press **Message** on the other's profile. Try:
typing (the other window shows "typing…"), sending while the other window is on a different tab
(Delivered) and then switching to it (Seen), a group from "+ New group", and turning the network
off in DevTools, sending, then turning it back on (the message goes out once).

Checks:
```bash
npm run lint && npm run format:check && npm run typecheck && npm test && npm run build
```

## 10 interview questions (with model answers)

1. **How do you guarantee a message is never lost or duplicated?**
   The client creates a UUID per message and keeps it in an outbox until acknowledged. The server
   stores the message first (unique index on sender + that UUID), then acks, then broadcasts. If
   the ack is lost, the client resends with the same UUID; the server finds the stored message and
   returns it instead of inserting another. At-least-once sending plus idempotent storage gives
   effectively-once delivery. Missed broadcasts are recovered by catch-up.

2. **How are messages ordered?**
   Each chat has a counter; each message takes `lastSeq + 1` with an atomic `$inc`, so the
   database serialises concurrent sends. Display order is by that `seq`, never by timestamps,
   which can disagree across machines or tie within a millisecond. 20 parallel sends in a test get
   20 different numbers.

3. **What happens when a user goes offline and comes back?**
   Socket.IO's heartbeat notices the dead connection and the client reconnects (with a fresh token
   if needed). On every connect it asks REST for each cached chat's messages with `seq > highest
   seq I have`, page by page, refetches chat list/notifications/friends, then resends anything
   still in the outbox with the same ids. Dedupe by id and clientMessageId makes overlaps harmless.

4. **How do read receipts work, and why not a flag per message?**
   Each member has `lastDeliveredSeq` and `lastReadSeq`: "everything up to N". Updates use `$max`
   with a filter that only matches if the value would grow, so duplicates are free and nothing goes
   backwards. A flag per message per member would be thousands of writes in a group; this is one.

5. **How do you authenticate a WebSocket?**
   With the same short-lived JWT, sent in the handshake's `auth` field (not the URL, which gets
   logged). A middleware verifies it before the connection is accepted. Since the socket can live
   for hours, a timer closes it when the token expires, and revoking sessions closes all the user's
   sockets immediately. The client refreshes and reconnects.

6. **How does a message reach only the right people?**
   Rooms. Each socket joins `user:<id>` and `chat:<id>` for its chats, chosen by the server from the
   database, never by the client. Sending is `io.to('chat:<id>')`. When a chat is created, members'
   open sockets are moved into the room server-side. Every stored action also re-checks membership
   in the database query itself.

7. **How is presence tracked, and what changes with multiple servers?**
   A per-user set of socket ids: online when it goes from 0 to 1, offline when it returns to 0, so
   tabs don't flicker. It's in memory, which is only right for one process. With several instances
   each sees only its own sockets, so M7 moves the counts to Redis (with expiry for crashed nodes)
   behind the same interface, and the Redis adapter makes room broadcasts reach every instance.

8. **Why are images sent over REST and not the socket?**
   Socket frames are capped at 64 KB to limit abuse, and the upload path already has magic-byte type
   checks, size limits, a per-user upload limit and Cloudinary. Both paths call the same `send`
   function with the same idempotency key and the same broadcast, so the client sees no difference.

9. **Tell me about a bug you found.**
   The presence race: a test passed locally but failed in CI. Instead of retrying it, I read the
   failure: a friend was told "offline" while a second tab was open. The new tab registered
   presence after an async database read, so the old tab's disconnect ran in between and saw zero.
   Counting the socket first fixed it, and I proved the test catches it by reintroducing the old
   order with a delay.

10. **What would you change at larger scale?**
    The per-chat counter is one hot document for very busy groups; I'd shard or move numbering to
    Redis `INCR`. Catch-up asks per cached chat; at scale I'd add one "what changed since T" call.
    Presence and rate limits move to Redis (M7). Fan-out for huge groups would go through a queue.
    And I'd measure first: M7 adds a load test with real numbers.

## 5 teach-back questions for you (answer in chat)

1. Walk through `chats.send` step by step and, for each step, say what would go wrong if it ran in
   a different order (especially: why is the image uploaded before the `$inc`, and why is the
   broadcast last?).
2. The browser sends a message, the server stores it, and the ack is lost. Describe exactly what
   each side does next, which database index matters, and what the user sees.
3. Using the in/out-board analogy, explain the presence race CI found, and why moving one line
   fixed it.
4. Why does `getMessages` in `chatsApi.ts` have no tags, and what is the difference between how a
   new message and a new chat reach the client's cache?
5. A user is logged in on a laptop and changes their password on their phone. Trace what happens
   to the laptop's socket and REST requests, second by second, until it is logged out.
