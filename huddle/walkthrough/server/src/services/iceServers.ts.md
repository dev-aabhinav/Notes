# `server/src/services/iceServers.ts`: STUN and TURN for the browser

## What this file is for
Builds the `iceServers` list a browser passes to `new RTCPeerConnection({ iceServers })`: the
STUN URLs, and, if TURN is configured, a TURN entry with a username and password that expire.

## Concepts first used here

### NAT (why calls need help at all)
Most devices don't have a public IP address. A home router or mobile network shares one public
address among many devices and rewrites addresses on the way out: **NAT** (Network Address
Translation). A browser only knows its private address (`192.168.1.5`), which the other person
can't reach. Hostel analogy: you know your room number, but from the street outside, people only
see the building's gate.

### ICE, STUN, TURN
- **ICE** (Interactive Connectivity Establishment): the browser's procedure for finding a path.
  It collects **candidates** (possible addresses), swaps them with the other side, and tests pairs
  until one works.
- **STUN**: a server that answers "this is the address and port your request came from". That
  gives a public candidate ("server reflexive"). Cheap: one small request. Hostel analogy: asking
  someone outside what your window looks like from the street.
- **TURN**: a relay server. When no direct path works (strict NATs, firewalls that block UDP),
  both browsers send their media to the TURN server, which forwards it. Always works, but every
  byte of video passes through it, so it costs bandwidth, and it needs a password so strangers
  can't use it. Hostel analogy: passing notes through the warden.

### Time-limited TURN credentials (the "TURN REST API" scheme)
A fixed TURN password in the browser would be copied and abused within days. Instead:
- `username = "<unix time when it expires>:<user id>"`
- `credential = base64(HMAC-SHA1(TURN_SECRET, username))`
The API and the TURN server (coturn, `--use-auth-secret`) share `TURN_SECRET`. coturn recomputes
the HMAC from the username, compares, and refuses usernames whose time has passed. The secret
never leaves the servers; a stolen pair is useless after `TURN_TTL_SECONDS` (1 hour by default).

### HMAC
A **Hash-based Message Authentication Code**: a hash of a message mixed with a secret key.
Without the key you can't produce the right value for a different username, so the expiry time
in the username can't be edited. SHA-1 is weak for collision resistance but still fine inside
HMAC, and it is what the coturn scheme specifies.

## Block by block
- **`IceServer`**: the browser's shape (`urls`, optional `username`, `credential`).
- **`iceServersFor(env, userId, now)`**: STUN entry if `STUN_URLS` is non-empty; TURN entry only if
  both `TURN_URLS` and `TURN_SECRET` are set; returns `{ iceServers, ttlSeconds }`. `now` is a
  parameter so the test can fix the time and check the exact username.

## What would break if removed
- STUN: calls between two different home networks often fail (only private candidates).
- TURN: calls between strict networks (many mobile carriers, offices) fail.
- The HMAC scheme: we'd have to ship a fixed password to every browser.
- The expiry: a leaked credential would work forever and anyone could relay video on our bill.

## Updated in M8: TURN from Cloudflare in production

### Why a second credential source
Locally we run our own TURN server (coturn) and sign passwords ourselves with a shared secret.
In production we don't run a TURN server: Cloudflare does. Cloudflare doesn't share a secret with
us; instead we hold an **API token** and ask Cloudflare's API, per call, for credentials that
expire. Hostel analogy: locally the warden writes guest passes with his own stamp; in production
we phone the security company and they issue a pass that self-destructs after an hour.

### New pieces
- `CLOUDFLARE_TURN_API` — the base URL. The full request is
  `POST .../keys/<keyId>/credentials/generate-ice-servers`, header `Authorization: Bearer <token>`,
  body `{ "ttl": 3600 }`.
- `cloudflareResponse` (Zod) — we don't trust the answer's shape. It accepts `iceServers` as one
  object **or** a list, and `urls` as one string **or** a list, because examples show both. Then we
  normalise to a list. If the shape is anything else, Zod throws, and we fall back (below).
- `cloudflareIceServers(keyId, apiToken, ttl, fetchFn)`:
  - `AbortSignal.timeout(5000)`: never let a slow Cloudflare hang the request for ever.
  - drops URLs on **port 53** (regex `/:53(\?|$)/`). Port 53 is DNS's port; browsers block it or
    it times out, so it only slows ICE down. `:5349` (TURN over TLS) survives because the regex
    needs `:53` followed by `?` or the end.
  - `fetchFn` is a parameter (defaults to global `fetch`) so tests pass a fake: **dependency injection**.
- `IceServerProvider` — a type: "a function that, given a user id, returns a Promise of
  `{ iceServers, ttlSeconds }`". The route only knows this type, not where credentials come from.
- `createIceServerProvider(env, logger, fetchFn)` — decides once, at startup:
  - no Cloudflare vars → the old synchronous `iceServersFor` (coturn HMAC or STUN only), wrapped in a Promise;
  - Cloudflare vars → our STUN URLs + Cloudflare's servers;
  - Cloudflare fails → `logger.warn(...)` and **STUN only**. A broken TURN account must not break
    calls between people whose networks don't need TURN (most of them).

```mermaid
flowchart TD
  A[GET /api/calls/ice-servers] --> B{Cloudflare vars set?}
  B -- no --> C[iceServersFor: STUN + coturn HMAC creds]
  B -- yes --> D[POST to Cloudflare, 5 s timeout]
  D -- 200 + valid shape --> E[STUN + Cloudflare TURN, port 53 removed]
  D -- error / bad shape --> F[warn in log, STUN only]
```

### Why the token never reaches the browser
The browser gets only the short-lived username/credential Cloudflare minted. If someone copies
them from DevTools, they stop working after `TURN_TTL_SECONDS`. The token itself could mint
credentials forever, so it stays in the server's environment. A test checks the response JSON
does not contain the token string.

### Honest gap
Cloudflare's docs site was unreachable from the build machine, so the request shape came from
their published examples. First thing to check after deploy: a real call to the endpoint.

### Tests (`server/test/unit.iceServers.test.ts`)
1. Exact URL, `Authorization` header and body sent; port-53 URL dropped, 5349 kept; token absent from output.
2. The single-object response shape works too.
3. Fallback to STUN only for a 401, a bad shape, and a network error (fetch throws).
4. No Cloudflare vars → `fetch` is never called.
