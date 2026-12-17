# `bench/socket-load.mts`: the Socket.IO load generator

## What this file is for
Puts realistic chat load on the two-instance stack and measures what users would feel: how long
a message takes from one user's send to their friend's screen, at a given number of connections
and messages per second. It also counts every kind of failure. All traffic is synthetic
load-test traffic.

## Concepts first used here

### Why write one instead of using k6 or Artillery
The number that matters is **delivery latency**: from A's `emit` to B's `message:new`. Generic
tools measure request → response for ONE client. Here both A and B run in the same process, so
both timestamps come from the same clock (`performance.now()`), and there is no clock skew between
machines.

### Seeding directly in MongoDB
Signing up 4,000 users through the API would only test the sign-up rate limits. The script inserts
verified users directly. They are clearly marked: usernames start with `lt_`, and emails end in
`@loadtest.invalid`. It pairs them as friends and mints normal 15-minute access tokens with the
stack's placeholder secret. Chats are still opened through the real REST endpoint.

### Throughput: offered vs delivered
- **Offered:** how many messages per second the script tried to send.
- **Delivered:** how many arrived. If delivered falls below offered, the system is saturated:
  queues grow until messages time out.

### Percentiles, exact
p50 is the median. p95 means "95% of messages were at least this fast". p99 shows the slow tail
that averages hide. The script keeps every sample, sorts them, and takes the nearest-rank value:
exact, not estimated. A warning when reading overloaded runs: latency is computed only over
DELIVERED messages, and the slowest ones timed out, so read those rows by their error rate.

### Counting failures
- **Error ack:** the server said no, for example `RATE_LIMITED`.
- **Ack timeout:** no answer within 10 s.
- **Acked but not delivered:** stored, but the partner never got it live.
- **No ack at end:** still waiting when the run finished.

The error rate is the sum of all four as a share of messages sent.

### Checking the generator itself
If the generator's event loop is busy, its timers fire late and latencies look worse than they
are. `monitorEventLoopDelay` records that delay. It stayed at p99 of about 2 ms in every run, so
the generator was never the bottleneck.

### Which instance is each socket on?
The script reads the Redis presence hash (socket → instance id) to count sockets per instance and
pairs split across instances. Those pairs' messages travel api → Redis → the other api.

## Block by block
1. **Config from env:** `USERS`, `RATE`, `DURATION`, `BASE_URL`, `CONNECT_BATCH`.
2. **`cleanup()`:** deletes earlier load-test users, their chats and messages. It runs before and
   after each run.
3. **`seed()` and `openChats()`:** users, friend pairs, tokens, one direct chat per pair.
4. **`connect()`:** a WebSocket through Nginx, in batches of 50. It resolves on `session:ready`,
   the same "you're in your rooms" signal the real client waits for.
5. **`listen()` and `send()`:**
   - a map of in-flight messages keyed by `clientMessageId`;
   - the ack gives the ack latency;
   - the partner's `message:new` gives the delivery latency.
6. **`main()`:**
   - each user sends every `1/RATE` seconds, starting at a random offset so sends are spread out;
   - after `DURATION` it waits 5 s for stragglers, then prints one JSON result and cleans up.

## Bugs found while building it
- Usernames like `loadtest<run>u1234` passed the 20-character limit at 4-digit indexes, which gave
  a 400. The prefix was shortened.
- At 2,000 sockets, Nginx's default `worker_connections` refused 106 connections.
- At 4,000 sockets through `localhost:8080`, Docker's userland port proxy died. The fix was to
  connect straight to the Nginx container's IP; that was a sandbox issue, not the app.

## What would break if removed
- `session:ready` waiting: sends could start before the server joined the rooms, and the first
  messages would be counted as drops.
- The random start offset: every user sends at the same instant each second, which gives bursts,
  not a steady rate.
