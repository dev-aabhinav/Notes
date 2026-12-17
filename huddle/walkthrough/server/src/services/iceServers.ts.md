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
