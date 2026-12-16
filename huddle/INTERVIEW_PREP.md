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

To be written in M7–M9.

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

## Top questions

Collected per milestone in `milestones/MX-summary.md`; the best 50 are gathered here in M9.

## Resume bullets (measured numbers only)

| Claim | Number | Source |
|---|---|---|
| REST endpoints | not measured yet | router script (M7) |
| Concurrent socket connections, p95 delivery latency | not measured yet | `bench/results/` (M7) |
| Call setup time (median / p95) | not measured yet | Playwright runs (M6/M7) |
| Image payload reduction | not measured yet | image benchmark (M7) |
