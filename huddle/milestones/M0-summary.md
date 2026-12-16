# M0 summary: repo setup and decisions

## What was built and why

| Built | Why |
|---|---|
| Fresh `huddle` repo, only my commits | original-work rule; the previous repo at this address held someone else's code and committed secrets, so I chose to delete and recreate it |
| Monorepo: `server/`, `client/`, `bench/`, `deploy/`, `docs/` with npm workspaces | server and client change together (socket events); one install, one lockfile, one CI (ADR 0002) |
| Express 5 + TypeScript API skeleton | `createApp()` (testable, no port) + `server.ts` (connect DB, listen, graceful shutdown) |
| Zod-validated config | fail fast at startup with a message naming the bad variable |
| `/api/health` (liveness) + `/api/health/ready` (readiness, pings MongoDB) | platforms and load balancers need both; they trigger different actions |
| JSON 404 + error handler | consistent `{ error: { code, message } }`, no leaked internals |
| React + Vite + Tailwind client scaffold | proves browser → proxy → API works; real app in M4 |
| Docker Compose for MongoDB 8 + Redis 7.4 | same engines locally and in CI |
| GitHub Actions CI | lint (0 warnings), format, typecheck, tests with real DB service containers, build |
| 22 ADRs + ARCHITECTURE v1 + API.md + CREDITS | every choice written down with rejected alternatives |

Tests: **13 passing** (server 11: 6 config, 5 health/HTTP; client 2). Lint, format, typecheck, build all clean.

## Key design decisions and trade-offs

1. **TypeScript 6, not 7:** typescript-eslint doesn't support TS 7 yet. Trade-off: one major
   version behind, but working lint.
2. **Real MongoDB in tests, a random database per test file:** catches real index/query behaviour;
   costs needing Docker. mongodb-memory-server rejected (downloads binaries at test time).
3. **Token storage (ADR 0011):** access token in memory; refresh token in an httpOnly SameSite=Lax
   cookie; `/api` proxied so the API is same-origin (Vite proxy in dev, Vercel rewrite in prod);
   Socket.IO connects directly with the access token. This avoids Safari's third-party cookie blocking.
4. **Delivery guarantees (ADR 0021):** persist → ack → broadcast; unique `(sender, clientMessageId)`;
   per-chat `seq` via atomic `$inc`; catch-up with `seq > lastSeen`.
5. **Custom load generator instead of Artillery (ADR 0018):** Artillery can't match one virtual user's
   send to another's receive, which is the latency we need.
6. **Hosting (ADR 0019, proposed):** Render free (WebSockets; ~1 min cold start after 15 idle min),
   Atlas free, Upstash Redis free, Vercel. Production = 1 instance; the multi-instance setup is demonstrated locally.
7. **Pending owner approval:** Cloudflare TURN (ADR 0009), Brevo email (ADR 0014), hosting accounts (ADR 0019). All free tiers.

## How to run it

```bash
cd huddle && npm install
```

```bash
docker compose up -d --wait mongo redis
```

```bash
cp server/.env.example server/.env && npm run dev:server
```

```bash
npm run dev:client
```

Open http://localhost:5173 (shows "API: up"). All checks:

```bash
npm run lint && npm run format:check && npm run typecheck && npm test && npm run build
```

## 10 interview questions (with model answers)

**1. Why separate `createApp()` from `server.ts`?**
So tests can use the app without opening a port: Supertest feeds requests to it in memory, and
parallel test files don't fight over ports. `server.ts` is thin wiring (config, DB, listen,
shutdown). It also lets Socket.IO attach to the same `http.Server` in M5.

**2. What's the difference between liveness and readiness, and why doesn't liveness check the DB?**
Liveness says "the process answers": failure means restart it. Readiness says "it can do real work":
failure means stop routing traffic to it. If liveness checked the DB, a DB outage would make the
platform restart every healthy API instance in a loop, which can't fix the database.

**3. Why validate environment variables with Zod at startup?**
Env vars are untyped strings that may be missing. Validating once at boot fails fast with a message
naming the variable, instead of crashing on the first request that needs it. It also coerces types
(`"4000"` → 4000) and gives a TypeScript type from the same schema.

**4. What does `app.set('trust proxy', 1)` do and what's the risk of `true`?**
Behind a proxy, the TCP peer is the proxy, so `req.ip` would be the proxy's IP for every user.
Trusting one hop reads the client IP from the last `X-Forwarded-For` entry the proxy added. `true`
trusts the whole header, so a client could spoof any IP and bypass per-IP rate limits.

**5. Is CORS a security feature for your API?**
It protects users, not the API: it stops other websites' JavaScript from reading our responses
through a visitor's browser. It does nothing against curl or a script; authentication and
authorization protect the API. We allow exactly one origin and `credentials: true` for the refresh cookie.

**6. How does your server shut down gracefully, and why does it matter?**
On SIGTERM it stops accepting connections (`server.close`), lets in-flight requests finish, closes
the Mongo pool, exits 0; a 10 s `unref`'d timer forces exit if something hangs. Without it, every
deploy would cut off requests mid-flight.

**7. Why test against a real MongoDB instead of mocks?**
Mocks only confirm my assumptions about the database. Real bugs live in unique-index violations,
TTL, operators and sort order. Each test file gets a randomly named database, so files run in
parallel with no shared state; CI runs MongoDB as a service container.

**8. Why npm workspaces rather than two repos or Turborepo?**
A socket event changes server and client together, which is one PR and one CI run in a monorepo.
Turborepo/Nx caching pays off with many packages; with two, it's extra concepts for no gain.

**9. Where do you store the JWTs in the browser and why?**
Access token in memory (not localStorage, which any XSS script can read); refresh token in an
httpOnly, Secure, SameSite=Lax cookie scoped to `/api/auth`. The frontend proxies `/api` through
Vercel so the cookie is first-party (Safari blocks third-party cookies). Sockets authenticate with
the access token in the handshake, so they can connect cross-origin directly.

**10. How will you guarantee a chat message is never lost or duplicated?**
Client generates a UUID; server writes to MongoDB with a unique index on `(sender, clientMessageId)`,
then acks and broadcasts. Retries reuse the UUID, so duplicates are rejected by the index and the
saved message is returned. A per-chat atomic `seq` gives clock-independent order and gap-free
catch-up after reconnect (`seq > lastSeen`).

## 5 teach-back questions for you (answer in chat)

1. Walk me through what happens, desk by desk, when the browser requests `GET /api/whatever-unknown`.
   Which middlewares run, in what order, and which one finally answers?
2. In `server.ts`, why do we connect to MongoDB *before* calling `server.listen`, and what happens
   (exact sequence) if the MongoDB URL is wrong?
3. Explain in hostel terms *and* technical terms why the refresh token can't simply live in
   `localStorage`, and why Socket.IO doesn't need the cookie at all.
4. In `pingMongo`, why isn't `readyState === 1` enough on its own? What would the readiness
   endpoint wrongly report without the real ping?
5. Two test files run at the same time and both create a user with email `a@test.com`. Why does
   this not cause a unique-index failure in our setup? What would happen if we used one shared test database?
