# `client/src/components/chat/chat.test.tsx`: chat UI tests

9 tests that render the whole app (router, store, MSW for REST, `FakeSocket` for real-time):

| Test | Proves |
| --- | --- |
| unread count per chat | badge from `lastSeq − lastReadSeq` |
| history oldest first, marked read | order reversal; `message:read` emitted with the last seq |
| "Sending…" then one message | outbox shows at once; ack + broadcast merged into one |
| retry with the SAME clientMessageId | ack timeout → resend; both attempts carry one id (ADR 0021) |
| refusal with Retry | error ack → error text + Retry button, no automatic resend |
| live message | appears, `message:delivered` and `message:read` emitted, "typing…" cleared |
| Sent → Delivered → Seen | receipts patch the cache and the label follows |
| reconnect catch-up | after `drop()` + connect, `GET ...?after=<last seq>` is requested and the missed message shows |
| bell badge | `notification:new` → unread count refetched → badge shows it |

## Patterns first used here
- **The test plays the server**: `socket.respond` and `socket.serverEmit`.
- **Fake timers are NOT used** for the retry test: `respond` throws immediately to simulate a
  timeout, which keeps the test fast without faking the clock for all of React.
- **Asserting on what was sent**: `socket.sent('message:send')` lists every attempt; the test
  checks they share one `clientMessageId`.

## Updated in M7
New test: "starts the catch-up only when the server says the socket is in its rooms". It connects
with `ready: false`, checks that no catch-up request was made, then sends `session:ready` and sees
the `?after=` request. Mutation check: putting the catch-up back on `connect` fails it.
