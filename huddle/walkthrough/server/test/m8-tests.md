# M8 tests

| File | What it proves |
| --- | --- |
| `server/test/unit.iceServers.test.ts` | Cloudflare request shape (URL, Bearer header, `{ttl}` body); port 53 dropped; token never in the response; both response shapes; STUN-only fallback on 401 / bad shape / network error; no request without Cloudflare vars |
| `server/test/env.test.ts` (2 new) | Cloudflare vars both-or-neither and not with coturn; `TRUST_PROXY_HOPS` default 1, accepts 2, rejects 9 |
| `client/src/components/guards.test.tsx` | the "Waking up the server…" text appears only after 3 s (fake timers) |

## Concept: testing code that calls the internet
`createIceServerProvider` takes `fetchFn` as a parameter. The test passes `vi.fn()` returning a
`new Response(JSON.stringify(...))`, so no real network call happens: fast, deterministic, works
offline, and lets us simulate failures (401, garbage JSON, a thrown error) that are hard to
trigger against the real service. The price: it only proves we handle the shape we *think*
Cloudflare returns, which is why the live check after deploy is still on the to-do list.
