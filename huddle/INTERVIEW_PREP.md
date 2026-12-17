# Huddle: interview prep

> Built up milestone by milestone, finished in M9. Numbers: only from `bench/results/`.
> Anything not yet measured says **not measured yet**.

## Why I built this

I wanted to understand how real-time apps like WhatsApp deliver messages instantly *and*
reliably (never lost, never duplicated, in order, even across reconnects), and how two browsers set
up a direct video call through NATs and firewalls. Huddle is a full social platform built around
those two problems.

## 30-second pitch (draft, M0)

"Huddle is a MERN social platform (profiles, friends, feed, stories) with real-time chat over
Socket.IO and peer-to-peer video calls over WebRTC. The interesting parts are the delivery
guarantees: messages are stored before they're delivered, with client-generated IDs and per-chat
sequence numbers so nothing is lost or shown twice. Also scaling sockets across instances with a
Redis adapter, and load-testing delivery latency." *(Numbers: not measured yet.)*

## 2-minute and 10-minute explanations

To be written as features land (M5–M9).

## 2-minute demo script

To be written in M8 (two browsers: chat with typing and read receipts, then a video call).

## "Design WhatsApp" / "Design a chat system" using this project

Outline so far (finished in M7–M9 with measured numbers):
1. Requirements: 1:1 + groups, ordered, no loss/duplicates, offline catch-up, receipts, presence.
2. Connection layer: WebSockets (Socket.IO) with JWT handshake; rooms per user and per chat.
3. Write path: client UUID → persist (unique index) → seq from per-chat counter → ack → fan-out.
4. Read path: history by `seq` index; catch-up `seq > N` on reconnect.
5. Receipts: per-member high-water marks; unread = lastSeq − lastReadSeq.
6. Presence: socket counts (memory → Redis), friends-only fan-out, last seen.
7. Scale (M7): Redis adapter for cross-instance rooms; presence and rate limits in Redis; hot
   group counters; queues for huge fan-out.

## Auth story (M1), 60 seconds

"Login gives a 15-minute JWT, kept in memory, and a 7-day refresh token in an httpOnly SameSite
cookie scoped to the auth routes. The refresh token is random, stored only as a hash, and rotates on
every use. If an already-used one comes back after a 10-second grace window, I revoke that whole
login's token family, because it means someone copied it. Passwords are argon2id; email codes are
HMAC'd with 5 atomic attempts; login gives identical answers and timing for unknown emails and wrong
passwords; every input goes through Zod. It's covered by 65 tests against a real MongoDB, including
races, forged and `alg: none` tokens."

## Friends and media story (M2), 60 seconds

"Each user stores an array of friend ids, capped at 1,000, updated on both sides with idempotent
`$addToSet`/`$pull` in one `bulkWrite`, so a crash halfway is repaired by retrying. Requests are
documents that exist only while pending, with a unique index on (from, to) that stops duplicates
even when they arrive at the same moment; a crossing request auto-accepts. Search is an anchored,
escaped prefix regex over a multikey index of name words, with cursor pagination. Suggestions are
an aggregation ranking friends-of-friends by mutual count. Avatars go through multer with a 5 MB
cap and a magic-byte check to Cloudinary; I store only the public id and build resized,
auto-format URLs per use."

## Feed and stories story (M3), 60 seconds

"The feed is built on read: posts whose author is me or a friend, newest first, with a cursor on
(createdAt, _id) so equal timestamps never skip or repeat. A compound index lets MongoDB merge each
author's sorted range; I checked with explain that there's no in-memory sort. Likes are documents
with a unique index and the post keeps a counter that only moves on a real insert, so double-taps
count once. Stories expire exactly through a query filter, a sweeper deletes them with their
Cloudinary images and claims each one atomically so several instances can run it, and a delayed
TTL index is the safety net."

## Web app story (M4), 60 seconds

"The frontend is React with Redux Toolkit and RTK Query. The access token lives only in memory; on
load I call the refresh endpoint once with the httpOnly cookie, and protected routes wait on a
'checking' state instead of redirecting. Because refresh tokens rotate, token refresh is
single-flight: parallel 401s share one promise and then retry. Server data is cached by RTK Query
with tags, so a new post invalidates the feed; likes are optimistic across every cached copy of a
post with rollback. Tests render the real app and fake only the network with MSW, and they found a
real bug where remounting a form hid its success message."

## Chat story (M5), 60 seconds

"Chat runs over Socket.IO on the same port as the API, authenticated with the same 15-minute JWT
in the handshake; the server closes the socket when that token expires or the user logs out
everywhere. Each message carries a client-generated UUID. The server stores it first, with a
unique index on sender plus that UUID, numbers it with an atomic per-chat counter, then acks the
sender and broadcasts to the chat's room. Lost acks are retried with the same UUID, so nothing is
duplicated; on reconnect the client fetches everything after the last sequence number it has.
Receipts are per-member high-water marks, presence is a per-user socket count, and CI caught a
real race in presence that I fixed and proved with a mutation check."

## Calls story (M6), 60 seconds

"Calls are 1:1 WebRTC: media goes browser to browser, my server only does signaling over the
Socket.IO connection that's already authenticated. A call is a MongoDB document, and every state
change is one atomic update that only matches from the expected status, so accept-versus-cancel
races have exactly one winner, even across instances. The call records the two exact sockets in
it: all your tabs ring, but the SDP and ICE candidates only travel between those two sockets.
STUN finds public addresses; for strict networks the API hands out one-hour TURN credentials
signed with HMAC, so no TURN password ships to the browser. I test it with two real Chromium
browsers in Playwright, also forced through a local coturn relay, and measured setup at a 68 ms
median from Accept to connected on one machine, 178 ms through TURN."

## Scaling story (M7), 60 seconds

"I ran Huddle as two API instances behind Nginx, with Redis connecting them:
- the Socket.IO Redis adapter for broadcasts across instances;
- presence as a Redis hash per user, plus a heartbeat per instance, so crashes clean themselves up;
- rate limits as shared Redis counters that fail open.

Running two instances exposed a real race: the client's 'what did I miss' query ran before the
server had joined it to its rooms. A `session:ready` event fixed it.

Then I wrote a Socket.IO load generator that measures delivery latency from one user's send to
the other's receive. It found the API and MongoDB saturating at about 500 messages a second.
Cutting the send path from 9 database round trips to 6 doubled that to 1,000 messages a second
with 0 errors, on one 4 vCPU machine running everything. 2,000 concurrent WebSockets at that rate
also had 0 errors.

Finally I killed Redis under load. Both instances crashed, because the adapter's fire-and-forget
publishes were unhandled rejections. Now a 16-second outage causes 0 restarts and every message
is stored and acked; only cross-instance live delivery pauses, and clients catch up when Redis
returns."

## Top questions

Collected per milestone in `milestones/MX-summary.md`; the best 50 are gathered here in M9.

## Resume bullets (measured numbers only)

| Claim | Number | Source |
|---|---|---|
| REST endpoints, generated from the router | 57 | `bench/results/2026-12-17-endpoint-count.md` |
| Socket.IO chat throughput, 2 API instances behind Nginx + Redis, all on one 4 vCPU machine, synthetic traffic | 1,000 messages/s at 0% errors; delivery p50 40 ms, p95 484.2 ms, p99 819.7 ms (second run: p95 315.9, p99 575.5) | `bench/results/2026-12-17-socket-load.md` |
| Concurrent WebSockets at 1,000 messages/s (same setup) | 2,000 at 0% errors, p99 848.5 ms | `bench/results/2026-12-17-socket-load.md` |
| Send path optimisation, 9 → 6 database round trips | sustainable rate 500 → 1,000 messages/s (0% errors, p99 < 1 s); old image 85–94% errors at 800–1,000 msg/s in back-to-back runs | `bench/results/2026-12-17-socket-load.md` |
| Redis outage, 16 s under load | 0 restarts, 800 / 800 messages acked, ack p99 14.1 ms (before the fix: both instances crashed) | `bench/results/2026-12-17-redis-outage.md` |
| Call setup, Accept → both connected, two Chromium browsers on one machine (loopback), 50 calls per mode | direct: median 68 ms, p95 80 ms; TURN-only: median 178 ms, p95 192 ms | `bench/results/2026-12-17-call-setup.md` |
| Call setup over a real network | not measured yet | (M8, deployed) |
| Image payload reduction | not measured yet | image benchmark (needs a Cloudinary account, M8) |
