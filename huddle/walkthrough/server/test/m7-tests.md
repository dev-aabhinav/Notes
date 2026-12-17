# M7 tests: `server/test/scaling.test.ts` (new), plus additions to `realtime.test.ts` and `env.test.ts`

## What these tests prove
That two API instances behave like one to users, and that an instance survives losing Redis.

## Concepts first used here

### Two instances in ONE test process
`startRealtimeServer({ redisNamespace })` builds a complete instance: Express app, HTTP server on a
random port, Socket.IO server, its own Redis connections and its own presence id. Calling it twice
with the same namespace gives two instances that share MongoDB and Redis, exactly like two
containers. Each test connects user X to instance A and user Y to instance B.

### Unique namespace per file
Redis pub/sub channels are global. Two test files running at the same time with the same channel
names would receive each other's broadcasts. A random `test-<uuid>` namespace per file isolates
them.

### `describe.each`: one contract, two implementations
The presence tests run twice, once against the memory store and once against the Redis store, with
the same expectations. If both pass the same tests, callers can swap one for the other safely.
This is the "contract test" idea.

## The tests
**Across instances:**
- a message on A reaches the friend and the sender's other tab on B;
- typing is relayed across, but not back to the typing tab;
- "log out everywhere" on A closes the sockets held by B;
- presence: online while any tab on any instance is open, offline after the last one;
- calls: caller on A, callee on B, then ring → accept → signals → hang up. "Busy" is also seen
  across instances.

**Shared limits:**
- login: 3 allowed in total across A and B, not 3 each, giving `[401, 401, 401, 429]`;
- the message limit counts sends on both instances together.

**Readiness:** reports `{ mongo: 'up', redis: 'up' }`.

**Presence contract (memory and Redis):**
- first socket → online; second tab → nothing; last one → offline;
- 10 sockets connecting and closing at once → exactly one "online" and one "offline". This proves
  that the MULTI makes add-and-count atomic.

**Crash cleanup:**
- an instance's presence is closed, so its heartbeat disappears, but its hash entries stay;
- a new instance sees the user offline and deletes the stale entries.

**Redis goes away (added after the drill):**
- `client.disconnect()` cuts a running instance's Redis;
- a message is still acked and delivered to a friend on the same instance;
- the presence keys are deleted (Redis "restarted empty");
- then reconnecting gives the open socket `session:ready`, and presence is back.

Mutation checks:
- without the safe publish, Vitest reports an unhandled rejection;
- without the recovery emit, the test times out waiting for `session:ready`.

**In `realtime.test.ts`:**
- `session:ready` arrives only once the socket is in its rooms, and a message sent right after it
  arrives;
- the preview and read-marker test (added with the 9 → 6 round trip change):
  - text `"$lastSeq"` and `"$$m"` stays plain text in the preview;
  - the sender's lastRead/DeliveredSeq move to 2, and the partner's stay 0;
  - the live message view equals the stored one from REST.

  Mutation check: removing `$literal` fails it.

**In `env.test.ts`:** `REDIS_URL` must start with `redis://` or `rediss://`.

## What would break if removed
These are the only tests that run two instances. Without them, everything would pass on one
instance and break in production with two.
