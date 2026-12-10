# `apps/api/src/lib/sessions.ts`

## Purpose
A tiny session store in Redis (ADR 0006): `create`, `get`, `destroy`.

**Clinic analogy:** at login the desk gives you a visitor badge with a random
number and writes in its book which person that number belongs to. Tearing out
the page (logout, admin revokes) makes your badge useless immediately, even
though you still hold it. That instant revocation is what JWTs lack.

## Block by block
- `randomBytes(32).toString('base64url')`: 256 random bits; guessing is
  impossible. `base64url` is safe inside a cookie.
- `keyFor(token) = 'session:' + sha256(token)`: Redis stores the **hash** of the
  token. Someone who reads a Redis backup sees hashes, which can't be sent as
  cookies. (SHA-256 is fine here, unlike for passwords: the input is already
  256 random bits, so there's nothing to brute-force.)
- `redis.set(key, json, 'EX', 7 days)`: Redis deletes the key by itself after
  7 days (**TTL**). No cleanup job needed.
- Value is only `{ userId }`. The role is **not** stored: `loadUser` reads
  the user from Postgres every request, so a role change applies immediately.
- `SessionStore` is a type with three functions, so tests could swap in an
  in-memory store.

## Trade-off
If Redis is lost, everyone is logged out (sessions are not health data, and a
re-login is acceptable). Bookings are never affected: they live in Postgres.

## Tests
`auth.test.ts`: login works; logout kills the cookie; login rotates the token;
made-up tokens → 401.
