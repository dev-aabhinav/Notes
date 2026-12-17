# M5 tests: `chats.test.ts`, `realtime.test.ts`, `notifications.test.ts`

174 server tests after M5 (136 after M3, 38 new: 20 chat, 14 realtime, 4 notifications).

## Patterns first used here

### Testing idempotency directly
- Same `clientMessageId` twice → second answer is 200 with the same message id, one document stored.
- `Promise.all` of three identical sends (a "retry storm") → still one message.
- 20 different messages at once → 20 different `seq` values (the atomic `$inc`).

### Testing races with parallel requests
Two people opening the same direct chat at the same moment (`Promise.all`) → one chat. This
exercises the unique `directKey` and the "read the winner" fallback.

### Proving the absence of an event
`collect(socket, 'typing')` returning `[]` proves the typing user doesn't see their own event and
a stranger's typing never reaches the chat. Same for presence noise from a second tab, and for
"a repeated read sends no second receipt".

### Mutation checks (do the tests really catch bugs?)
A test that passes whatever the code does is worthless. After writing these tests, the code was
broken on purpose and the tests run again:
- removing the `message:new` broadcast → 6 tests failed;
- removing the typing room check → 1 test failed;
- moving `presence.connect` after the database read again, plus a 50 ms delay → the presence test failed.
Each change was then reverted.

### CI as a slower machine
Two realtime tests passed locally but failed on GitHub Actions:
1. the receipt test waited with a fixed 500 ms window (a test problem: now `nextEvent`);
2. the presence test exposed a **real race** in the server (tab 2's presence was counted after a
   database read, so tab 1's disconnect saw zero and broadcast "offline"). Fixed in `socket.ts`.
Lesson: a flaky test is a question, not noise. Find out whether the test or the code is wrong.

## Coverage
| File | Covers |
| --- | --- |
| `chats.test.ts` | friends-only direct chats; created once (201 then 200, either side, parallel); self/unknown; after unfriending history readable but sending refused; groups (friends only, outsiders 404, leave, last out deletes, direct can't be left); seq 1,2,3; retries and parallel retries; 20 parallel sends; empty text, id reused in another chat, non-members; image message with three sizes; 503 without media; `before`/`after` paging; chat list order and cursor; unread = lastSeq − lastReadSeq, never back or past the end; account deletion removes direct chats, own group messages, memberships and the preview |
| `realtime.test.ts` | handshake refusal (no token, bad token); disconnect at token expiry; log-out-everywhere closes all sockets; ack then delivery to the other member and the sender's other tab; resend acked with the same message, broadcast once; error acks (bad input, non-member, rate limit); new chat reaches both users live; REST image messages broadcast; typing relay rules; receipts once; catch-up with `after`; presence across tabs with last seen; `presence:get` friends only; leaving stops delivery and tells the others |
| `notifications.test.ts` | friend request stored and pushed, accept notifies sender, `friends:changed` to both; like/comment notify once per liker, never for your own post; unread count, mark all read, cursor pages; only the recipient gets the push |

## Updated in M7
`realtime.test.ts` gained the `session:ready` test and the preview and read-marker test. See
[m7-tests.md](m7-tests.md).
