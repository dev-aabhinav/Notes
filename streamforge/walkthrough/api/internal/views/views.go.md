# `api/internal/views/views.go`

## What this file is for (plain English first)
This is the **usher with a stopwatch**. When someone sits down to watch a
film, the usher opens a ticket (a *watch session*). Every ten seconds the
viewer's player says "I watched another ten seconds". The usher only
believes as much as the clock on the wall allows. When a ticket has 30
seconds of real watching on it (or half of a short film), the screening
counts as **one view**, unless this viewer was already counted for this
film today, or too many views already came from the same address today.
The usher writes tallies on a **whiteboard** (Redis); `flush.go` copies the
whiteboard into the **ledger** (Postgres). **This is the core of M7.**

```mermaid
sequenceDiagram
    participant P as Player
    participant A as API handler
    participant R as Redis (Lua script)
    P->>A: start session
    A->>R: HSET ws:{id} video, viewer, last=now, credited=0, threshold
    loop every 10 s
        P->>A: heartbeat {watchedMs, buckets}
        A->>R: EVALSHA heartbeatScript (5 keys)
        R->>R: credit = min(claimed, now-last+2s, 60s)
        R->>R: credited >= threshold? dedup SET NX, IP INCR, +1 view
        R->>R: retention buckets once each, pending hash, dirty set
        R-->>A: {credit, counted, total}
    end
```

## Concepts introduced here
- **Heartbeat**: a small periodic "still here, played this much" message.
  Gives watch time, and makes a view cost real time.
- **Server-side credit capping**: never trust a client's number. The
  client claims "10 s played"; the server allows at most *the time that
  really passed since the last heartbeat* + 2 s slack, and at most 60 s per
  heartbeat. A script claiming 10 minutes after 2 seconds gets 4 seconds.
- **Lua scripting in Redis**: Redis runs a script atomically. No other
  command runs in between, so the read (session state) and the writes
  (counters) cannot interleave with another heartbeat. Without it, two
  simultaneous heartbeats could both see "not counted yet" and count twice
  (a check-then-act race). `redis.NewScript` sends `EVALSHA` (the script's
  hash) and falls back to `EVAL` the first time.
- **Declared keys**: every key the script touches is passed in `KEYS`
  (Redis Cluster needs to know them to route the call).
- **`SET key 1 NX EX 86400`**: set only if it does not exist, with an
  expiry. The standard "first time in 24 h?" de-duplication.
- **`HSETNX`**: set a hash field only if absent: "first time this session
  reached bucket 7?".
- **Dirty set**: a Redis set of "which video-days have unflushed counts",
  so the flusher does not have to scan keys.
- **Pseudonymisation with a daily salt**: `sha256(salt | ip)` where the
  salt is random per UTC day, shared via Redis (`SET NX`), and deleted
  after two days. Equal within a day (so the per-IP cap works), unlinkable
  across days, and irreversible once the salt is gone. A plain `sha256(ip)`
  is reversible by trying all 2^32 IPv4 addresses.
- **Injected clock** (`now func() time.Time`) for deterministic tests.

## Block by block

### `Buckets` and `Config`
`Buckets = store.RetentionBuckets` (20: every 5% of the video). `Config`
holds every rule with its reason; `DefaultConfig` = 10 s heartbeats, 30 s /
50% threshold, 24 h dedup, 20 views per IP per video per day, 30 min idle
session expiry, 60 s max credit, 2 s slack.

`Threshold(duration)`: half the video if that is less than 30 s, else 30 s;
unknown duration → 30 s.

### `Counter`, `New`
Holds the Redis client, a key **prefix** (`views:` in production, a random
one per test so tests never collide), the config, the clock, and a cache of
today's salt.

Keys (with prefix):
| Key | Type | What |
|---|---|---|
| `ws:{session}` | hash | video, viewer, last, credited, counted, threshold, b0..b19 |
| `dirty` | set | `day|video` members with pending counts |
| `pending:{day|video}` | hash | v (views), w (watch ms), r0..r19 |
| `seen:{video}:{viewer}` | string, 24 h | this viewer was counted |
| `ip:{day}:{video}:{iphash}` | counter, 48 h | views counted from this address today |
| `salt:{day}` | string, 48 h | today's salt |

### `Start`
`rand.Text()` = 26 base32 characters (130 random bits): an unguessable
session id. One MULTI/EXEC sets the session hash and its expiry.

### `Beat`, `BeatResult`
Inputs: session, video, viewer, IP hash, claimed ms, buckets. Outputs:
credited ms, session total, whether this beat made it a view.

### `heartbeatScript` (read it slowly)
1. Load the session; unknown, or a different video or viewer → `{-1}`.
   Binding the session to its viewer means a leaked session id is useless
   from another browser.
2. `allowed = now - last + slack`; `credit = max(0, min(claimed, allowed,
   maxCredit))`; save `last = now` and the new total; refresh the expiry.
3. Add the credit to the pending watch time.
4. If not yet decided and the total reached the threshold: mark the session
   decided (`counted = 1`) **whatever happens next**, so a session is
   decided once. Then: dedup `SET NX EX`; if new, `INCR` the IP counter
   (setting a 48 h expiry the first time); if within the cap, `+1` view.
5. Each new bucket (first time in this session, via `HSETNX`) adds one to
   the pending retention count.
6. If anything changed, add the member to the dirty set.

### `Heartbeat`
Builds the five keys and the arguments (deduplicating and range-checking
buckets in Go), runs the script, maps `{-1}` to `ErrNoSession`.

### `IPHash` and `dailySalt`
Under a mutex: today's salt from cache, else `SET NX` a random one in
Redis (first instance wins) and `GET` it back. Only today's salt is cached.
The hash is the first 8 bytes of SHA-256 in hex (16 characters): short
keys, and collisions between two addresses on one video on one day are
irrelevant at this scale.

### `NewViewerID`, `ValidViewerID`
16 random bytes, base64url (22 characters). Validation stops a hand-made
cookie like `x:|y` from injecting separators into Redis key names.

## Tests (`views_test.go`)
See `views_test.go.md`: threshold, counting once after real time, credit
capping, per-viewer dedup, per-IP cap, session binding, retention once per
session, 20 concurrent heartbeats count one view, pop/restore, filing by
day around midnight, salted hash, flusher recovery.

## What would break if removed
- The script's atomicity: double-counted views under concurrency.
- The credit cap: anyone could post "watched 30 s" in a loop and mint views.
- The dedup key: every rewatch (or page reload) would be a new view.
- The session/viewer binding: a session id seen in one browser could be
  replayed from another.

## M8 changes
- `Counter` gains an exported `Metrics *Metrics` (nil = none).
- `Heartbeat` records the result: `error` (Redis failed), `no_session`
  (expired or someone else's), or `ok` plus "counted" when the heartbeat
  made the session a view.
