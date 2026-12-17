# M7 summary: several API instances, load tests, Redis outages

## What was built and why

Until M6 everything real-time lived inside one Node process. That works for one server, but the
classic scaling question is: "what happens with two?" M7 answers it with code, tests and
measurements.

1. **Optional Redis** (`REDIS_URL`). Without it nothing changes: one instance, everything in memory.
   With it:
   - **Socket.IO Redis adapter.** A broadcast on one instance reaches sockets on every instance.
     Hostel analogy: the intercoms of both blocks are wired together.
   - **Presence in Redis.** A hash per user (socket → instance) plus a heartbeat key per instance,
     so a crashed instance's users go offline within about 15 s.
   - **Shared rate limits.** REST through `rate-limit-redis`, and the socket message limit through
     a Redis counter. All fail open.
2. **`session:ready`.** The server says "you're in your rooms", and the client's catch-up waits for
   it. This fixed a real race from M5.
3. **Docker images and a two-instance stack:**
   - an API image (multi-stage, non-root, health check);
   - a web image (Nginx serving the app and load-balancing);
   - a Compose file with `api1`, `api2`, Nginx, MongoDB and Redis.
4. **Nginx balancing key.** Long-polling sticks by client IP; WebSockets spread per connection.
5. **A Socket.IO load generator** (`bench/socket-load.mts`) and **a generated endpoint count**
   (57).
6. **A performance fix found by the load test:** the chat send path went from 9 to 6 database
   round trips, which doubled the sustainable rate.
7. **A resilience fix found by a drill.** Killing Redis crashed both instances. Now they keep
   serving their own users and recover when Redis returns.

### Measured (synthetic load-test traffic, everything on one 4 vCPU machine)

**Throughput.** Sustainable means 0% errors and p99 under 1 s.

| | Sustainable rate | Latency at that rate |
| --- | --- | --- |
| Before the send fix | 500 msg/s | p95 276.6 ms, p99 508.9 ms |
| After the send fix | 1,000 msg/s | p95 484.2 / 315.9 ms, p99 819.7 / 575.5 ms (two runs) |

Before vs after was confirmed by alternating the old and new images back to back: at 800 and
1,000 msg/s the old one had 85–94% errors, the new one 0%.

**Connections at 1,000 msg/s:**

| Sockets | Errors | p99 delivery |
| --- | --- | --- |
| 2,000 | 0% | 848.5 ms |
| 4,000 | 0% | 2,248.6 ms (over the 1 s bar) |

**Redis killed for 16 s under load:**
- 0 restarts;
- 800 of 800 messages stored and acked, p99 14.1 ms;
- only cross-instance live delivery paused.

**REST endpoints:** 57, generated from the router.

The raw results are in the huddle repo under `bench/results/2026-12-17-*`.

```mermaid
flowchart LR
    U1[Browser] --> N[Nginx :8080]
    U2[Browser] --> N
    N --> A1[api1]
    N --> A2[api2]
    A1 <--> R[(Redis: adapter,<br/>presence, limits)]
    A2 <--> R
    A1 --> M[(MongoDB)]
    A2 --> M
```

## Key decisions and trade-offs

- **Redis optional, not required.** Local development and the free single-instance production
  tier stay simple. The cost is two code paths for presence and limits, kept honest by one
  contract test suite (`describe.each`) run against both.
- **Heartbeat per instance, not TTL per socket.** One write every 5 s per instance, whatever its
  socket count. The cost: a crashed instance's users look online for up to about 17 s.
- **Fail open on Redis errors.** A Redis outage must not lock every user out. The cost: no rate
  limits during the outage. Argon2's cost and the per-code attempt counter in MongoDB still apply.
- **The `session:ready` event instead of a delay.** The server knows exactly when the joins are
  done, so it says so. Guessing a delay would only make the race rarer.
- **Nginx key `$arg_transport:$arg_sid`.** It keeps the stickiness that polling needs, and spreads
  WebSockets so one machine's load test reaches both instances.
- **A custom load generator.** It measures delivery latency (A's emit → B's receive) on one clock.
  The trade-off: generator and servers share the CPU, so the numbers are a lower bound for this
  machine, not a capacity figure. Every result file says so.
- **Survive Redis outages rather than crash-and-restart.** A restart could not help: the instance
  cannot start without Redis, so it would loop, and every user would lose their connection.

## Bugs and lessons from M7 (good interview stories)

1. **The catch-up race (a real bug since M5).**
   - Symptom: a cross-instance typing test failed now and then.
   - Cause: the client ran its catch-up on `connect`, but the server joins rooms a few
     milliseconds later, after a database read. A message stored in that gap reached neither the
     catch-up nor the live room.
   - Fix: `session:ready`.
   - Proof: a server test plus a client test, with mutation checks. Moving the emit earlier, or
     the catch-up back to `connect`, fails them.
   - Lesson: "connected" is not "ready". Make the server say when it is ready.
2. **"Connection is closed" at teardown.** Disconnect handlers were still publishing through Redis
   after Redis had been closed. Fix: track pending disconnect work, and wait for it
   (`socketHandlersIdle`) before closing Redis, in tests and in production shutdown.
3. **The load test found the bottleneck.**
   - At 600 msg/s the queue grew without bound; at 1,000, 81.6% of messages failed.
   - `docker stats` showed both API processes at about 100% CPU and MongoDB at about 130%, with
     Redis at 5%, so the adapter was not the problem.
   - Each message made 9 database round trips. Cutting to 6 doubled the sustainable rate.
   - I didn't trust a 2× win from one run, so I rebuilt the old image and ran old/new/old back to
     back. Same result.
   - Lesson: measure, find the saturated resource, change one thing, measure again with a fair
     comparison.
4. **`$literal`.** Merging two updates into one update pipeline meant user text was inside an
   aggregation expression, where `"$lastSeq"` means a field. Without `$literal`, a message saying
   "$lastSeq" would put a number in the chat preview. A test caught it (removing `$literal` fails
   it).
5. **Nginx's `worker_connections`.** At about 2,000 sockets, 106 connections were refused. Each
   proxied WebSocket holds two connections, and the default is 1,024 per worker. Raised to 10,240.
6. **The Redis outage drill.**
   - `docker kill` on Redis under load crashed BOTH API instances. The Redis adapter publishes
     every broadcast fire-and-forget, so each failed publish was an unhandled promise rejection,
     which ends a Node process.
   - Fixes:
     - a `Proxy` client whose `publish` catches errors;
     - `enableOfflineQueue: false` (p95 during the outage went from 6.2 s to about 10 ms);
     - recovery on reconnect: heartbeat, restore presence, `session:ready`.
   - Lesson: test what happens when a dependency dies, not just when it works. The ADR's claim
     ("same-instance delivery still works") was wrong until it was tested.
7. **Docker build behind a TLS-inspecting proxy.** `npm ci` inside the build failed after 70 s with
   "Exit handler never called". The fix is an optional BuildKit secret with the CA, used only
   during `npm ci` and never stored in a layer.
8. **Small ones.**
   - Load-test usernames went over the 20-character limit at 4-digit indexes.
   - Docker's userland port proxy died at 4,000 connections: a sandbox issue, worked around by
     connecting to the container IP.
   - Nginx caches upstream IPs, so restart it after recreating the APIs.
   - The dev databases were published on all interfaces with no password. They are now bound to
     127.0.0.1.

## How to run it

Dev stack, tests including the scaling tests:
```bash
docker compose up -d --wait mongo redis
```
```bash
npm test
```

Two API instances behind Nginx (http://localhost:8080):
```bash
docker compose -f deploy/docker-compose.scale.yml up -d --build --wait
```
```bash
curl http://localhost:8080/api/health/ready
```

Load test (synthetic users; change USERS and RATE):
```bash
USERS=500 RATE=1 DURATION=60 npx tsx bench/socket-load.mts
```

Endpoint count:
```bash
npx tsx bench/endpoint-count.mts
```

Redis outage drill (while a load test runs in another terminal):
```bash
docker kill huddle-scale-redis-1
```
```bash
docker start huddle-scale-redis-1
```

## 10 interview questions (with model answers)

**1. How does Socket.IO work across several server instances?**
Each instance only knows its own sockets. The Redis adapter makes every room broadcast a Redis
PUBLISH. Every instance is subscribed, and each delivers to the sockets it holds. The same goes
for `fetchSockets`, `socketsJoin` and `disconnectSockets`. In Huddle, a chat between two users on
different instances goes api1 → Redis → api2. The load test had about half the pairs split like
that.

**2. Do you still need sticky sessions with the adapter? Why?**
Only for long-polling. Polling is several HTTP requests with a session id that lives in one
instance's memory, so they must reach the same instance. A WebSocket is one TCP connection and
needs no stickiness. My Nginx key hashes polling requests by client IP and new WebSockets by a
random request id. Plain `ip_hash` would have sent the whole load test, which comes from one
machine, to one instance.

**3. How do you know if a user is online when they have tabs on two instances?**
In a Redis hash per user, mapping socket id to instance id. On connect, HSET plus HLEN run in one
MULTI. If the count is 1, they just came online. On disconnect, HDEL plus HLEN; if the count is
0, they went offline. MULTI makes add-and-count atomic, so two simultaneous first tabs announce
"online" exactly once. I test that with 10 concurrent connects.

**4. What happens to presence when an instance crashes?**
Its disconnect handlers never run, so its entries would stay "online" forever. Each instance
refreshes a heartbeat key every 5 s with a 15 s expiry. Before counting a user's sockets, any
entry whose instance has no heartbeat is deleted. So a crash is cleaned up within about 15 s,
plus a 2 s liveness cache, with no extra cleanup process.

**5. Your rate limits use Redis. What if Redis is down?**
They fail open: requests are allowed. Failing closed would lock every user out, including from
logging in. During an outage, password guessing is still slowed by argon2, and email codes still
have an attempt counter stored in MongoDB. Readiness reports `redis: down`, so it is visible. It
is a deliberate trade-off, written down in an ADR and in SECURITY.md.

**6. Tell me about a bug you found by testing at scale.**
The catch-up race. The client asked "what did I miss?" on `connect`, but the server joins the
socket to its rooms a few milliseconds later, after a database read. A message stored in that
window was missed by both. It only showed up as a flaky cross-instance test. I added a
`session:ready` event that the server sends after the joins, and moved the client's catch-up to
it. Tests on both sides have mutation checks.

**7. How did you load-test it, and what did you find?**
I wrote a generator with socket.io-client:
- it seeds synthetic friend pairs and connects them over WebSockets through Nginx;
- each user sends at a fixed rate;
- it measures delivery latency from sender's emit to receiver's event on one clock, with exact
  percentiles, plus every kind of error.

At 600 msg/s the queue grew without bound. Both API processes were at about 100% CPU and MongoDB
at about 130%, with Redis at 5%. Each message was making 9 database round trips. I cut it to 6,
and the sustainable rate went from 500 to 1,000 msg/s with 0 errors, on one 4 vCPU machine
running everything. I confirmed it by running old and new images alternately.

**8. What did you change to go from 9 round trips to 6?**
Three changes:
- **Merged queries.** The friend check and the sender's name/avatar became one query
  (`findOne({ _id: me, friends: them })` with a projection).
- **No read-back.** I build the message view from the saved document instead of reading it back
  with a populate.
- **One update pipeline.** The chat preview and my read marker became one update pipeline:
  `$cond` for "only if newer", and `$map` with `$max` for my counters. It is atomic inside
  MongoDB. User text is wrapped in `$literal`, because inside a pipeline `"$x"` means a field.

**9. What happens if Redis dies while users are chatting?**
At first, both instances crashed. The adapter publishes fire-and-forget, so every failed publish
was an unhandled promise rejection, which kills Node. I found that by killing Redis during a load
test. Now:
- the adapter gets a client whose publish failures are logged and swallowed;
- commands fail fast while disconnected;
- each instance keeps storing, acking and delivering messages between its own users;
- when Redis returns, each instance restores its presence entries (Redis may come back empty) and
  sends `session:ready`, so clients catch up on cross-instance messages.

Measured: 16 s outage, 0 restarts, 800 of 800 messages acked.

**10. Your benchmark runs on one machine. How meaningful are the numbers?**
They are a lower bound for that machine, not a capacity claim. The generator, Nginx, two APIs,
MongoDB and Redis share 4 vCPUs. I check that the generator isn't the bottleneck through its
event-loop delay, which was p99 about 2 ms. Every result file states the machine, the command and
the raw output. What the numbers are good for: comparing two versions on the same setup, finding
the bottleneck, and showing the design works across instances. For real capacity, I'd run the
generator from separate machines against the deployed stack.

## 5 teach-back questions for you (answer in chat)

1. Explain, with the hostel analogy, why a chat message between users on two different API
   instances needs Redis, and what exactly travels through it.
2. Draw the catch-up race: what happens, in order, if the client asks "what did I miss?" on
   `connect` instead of on `session:ready`?
3. Why does presence use one heartbeat key per INSTANCE rather than an expiring key per socket?
   What does a crash cost a user's friends, in seconds?
4. Walk through the Redis outage drill: why did killing Redis crash the API, and what three
   changes made it survive and recover?
5. Read one row of the load-test table out loud and explain every column, including why the
   latency numbers in an overloaded row are misleading.
