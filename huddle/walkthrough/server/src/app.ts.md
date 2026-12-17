# `server/src/app.ts`: building the Express application

## What this file is for

This file **builds** the web application (the "hostel office") and decides what happens to every
HTTP request, in order. It does **not** start listening on a port; `server.ts` does that.

**Hostel analogy.** The REST API is the hostel office. A student (the browser) walks in with a
form (an HTTP request). Before anyone reads the form, it passes a row of desks: the security desk
stamps it (helmet), the gate desk checks you are from an allowed hostel (CORS), the clerk opens the
envelope and reads the form (JSON parser). Then it goes to the right counter (a route). If no
counter handles that form, a "wrong counter" desk replies (404). If a clerk faints mid-task, the
supervisor apologises (error handler). `app.ts` is the floor plan of that office.

Where it sits:

```mermaid
flowchart LR
  server.ts -->|createApp env| app.ts
  app.ts --> healthRouter[routes/health.ts]
  app.ts --> errors[middleware/errors.ts]
  test[test/health.test.ts] -->|createApp| app.ts
```

## Concepts first used here

### Middleware
**Analogy:** the row of desks every form passes through.
**Technical:** an Express middleware is a function `(req, res, next) => ...`. It can read or change
the request, send a response (which ends the chain), or call `next()` to pass the request on. Express
runs them **in the order of the `app.use()` calls**. Order matters: if the JSON parser came after the
routes, routes would see `req.body === undefined`.

### Origin and CORS
An *origin* is scheme + host + port: `http://localhost:5173` and `http://localhost:4000` are
different origins. Browsers enforce the **same-origin policy**: JavaScript on one origin may not read
responses from another unless that server sends `Access-Control-Allow-Origin` naming it. CORS is
**enforced by the browser, not the server**; curl or Postman ignore it. So CORS is not an
auth mechanism; it only stops *other websites' JavaScript* from reading our API using a visitor's browser.

### Factory function
`createApp()` returns a new app each time it is called: a *factory*. Tests call it to get a fresh app.

## Block by block

```ts
import express from 'express';
import helmet from 'helmet';
import cors from 'cors';
import type { Env } from './config/env.js';
import { healthRouter } from './routes/health.js';
import { errorHandler, notFound } from './middleware/errors.js';
```

- `import type { Env }` imports **only the type**. It is erased at compile time, so no runtime import
  happens. It documents that we need the shape, not the code.
- Why `.js` when the file is `env.ts`? We use Node's native ES modules (`"type": "module"`).
  At runtime Node loads the **compiled** `dist/config/env.js`, and TypeScript never rewrites import
  paths, so we write the name the file will have after compiling. `tsx` (dev) and Vitest understand
  this and map `.js` back to `.ts`. *Remove the `.js`:* `tsc` errors under `NodeNext`, and if forced,
  Node would crash at startup with `ERR_MODULE_NOT_FOUND`.

```ts
export function createApp(env: Pick<Env, 'CLIENT_ORIGIN'>) {
```

- `Pick<Env, 'CLIENT_ORIGIN'>` is a TypeScript utility type: "an object with only the
  `CLIENT_ORIGIN` field of `Env`". The app only needs that one value, so tests don't have to invent
  a fake `MONGO_URL` just to build an app. Passing config in (instead of reading `process.env`
  here) is **dependency injection** in its simplest form, and it is what makes the app testable.

```ts
  const app = express();
  app.set('trust proxy', 1);
```

- In production, requests reach us through Render's proxy (and Vercel's rewrite). The TCP connection
  comes from the proxy, so without this `req.ip` would be the proxy's IP for *every* user, and the
  per-IP rate limiter in M1 would treat all users as one.
- `1` means "trust exactly one hop": take the client IP from the `X-Forwarded-For` entry added by
  the nearest proxy. `true` (trust all) would let an attacker send their own `X-Forwarded-For: 1.2.3.4`
  header and dodge rate limits by faking a new IP on every request.
- The real hop count on Render + Vercel is verified in M8 (if it is 2, this changes then, with a test).

```ts
  app.use(helmet());
```

Sets protective response headers, for example `X-Content-Type-Options: nosniff` (the browser must
not guess a file's type, which blocks some script-injection tricks), `Strict-Transport-Security`
(always use HTTPS), and a basic `Content-Security-Policy`. Tested: `health.test.ts` checks `nosniff`.

```ts
  app.use(cors({ origin: env.CLIENT_ORIGIN, credentials: true }));
```

- `origin`: only our frontend's origin gets `Access-Control-Allow-Origin`. A wildcard `*` would let
  any website's JavaScript read our responses.
- `credentials: true` sends `Access-Control-Allow-Credentials: true`, required for the browser to
  include cookies (our refresh cookie, ADR 0011) on cross-origin requests. Browsers refuse
  `credentials` together with `*`, which is another reason to name the origin.
- Note: in our design the browser calls `/api` on its own origin (Vite proxy / Vercel rewrite), so
  most REST calls are not even cross-origin. CORS matters for the direct Socket.IO connection (M5)
  and for anyone running the client against a different API URL.

```ts
  app.use(express.json({ limit: '100kb' }));
```

Reads the request body stream and, if `Content-Type: application/json`, parses it into `req.body`.
The `limit` rejects bodies over 100 kB with `413 Payload Too Large`. Without a limit, a client could
send a huge JSON body, and parsing it would block the event loop (see `server.ts` notes) for everyone.
Images never come through here; uploads use multipart (M2).

```ts
  app.use('/api/health', healthRouter);
```

Mounts a *router* (a mini-app with its own routes) under a path prefix. Inside the router, `'/'`
means `/api/health` and `'/ready'` means `/api/health/ready`.

```ts
  app.use(notFound);
  app.use(errorHandler);
  return app;
}
```

- `notFound` has no path, so it matches everything that got this far, meaning nothing else answered.
- `errorHandler` is special: Express recognises a 4-argument function as an error handler and only
  calls it when something earlier threw or called `next(err)`.
- *Swap the order of these and the routes?* If `notFound` were registered before the routes, every
  request would get 404.

## Edge cases and tests

| Case | Covered by |
|---|---|
| Security header present | `health.test.ts` "sends security headers…" |
| CORS header names our origin | same test, sends `Origin: http://localhost:5173` |
| Unknown route → JSON 404 | `health.test.ts` "unknown routes get a JSON 404" |
| Body over 100 kB → 413 | not tested yet: no route accepts a body until M1, test added then |

## What would break if we removed…

| Line | Effect |
|---|---|
| `trust proxy` | in production every user shares one IP for rate limiting (M1); one abuser blocks everyone |
| `helmet()` | missing protective headers; header test fails |
| `cors(...)` | the browser blocks the frontend from reading API responses on cross-origin calls (sockets in M5) |
| `express.json` | `req.body` is `undefined` in every route that reads JSON |
| `notFound` | unknown URLs get Express's default HTML 404 instead of our JSON shape |

---

## Updated in M1

`createApp` now takes **`AppDeps`**: `{ env, logger, email, rateLimits? }`. Everything that talks to
the outside world is passed in, so tests build the app with a silent logger, a console email outbox
and generous rate limits (`test/helpers/app.ts`). This is dependency injection again, scaled up.

New middleware, in order:

1. **`pinoHttp({ logger, autoLogging: { ignore: health } })`**, first so every request, even a
   failing one, gets a log line and `req.log`. Health checks are skipped (the platform polls them
   every few seconds; they'd drown the logs).
2. helmet, cors, `express.json` as before.
3. **`cookieParser()`**: parses the `Cookie` header into `req.cookies`, needed for `huddle_rt`.
4. Services and limiters are created once per app: `createAuthService({ env, email })`,
   `createAuthRateLimiters({ ...DEFAULT_RATE_LIMITS, ...deps.rateLimits })` (spread merges: later keys win).
5. `app.use('/api/auth', createAuthRouter({ env, auth, limits }))`.
6. `notFound`, `errorHandler`, as before (now a richer handler).

`trust proxy` comment updated: rate limiters key on `req.ip`, so it is now load-bearing.

---

## Updated in M2: users, friends, media

```ts
const images = createImageUrls(env.CLOUDINARY_CLOUD_NAME);
const auth = createAuthService({ env, email, images, media, logger });
const users = createUserService({ images, media, logger });
const friends = createFriendService({ images, users });
...
const loggedIn = [requireAuth(env.JWT_ACCESS_SECRET), userLimits.api];
app.use('/api/users', ...loggedIn, createUserRouter({ users, friends, limits: userLimits }));
app.use('/api/friends', ...loggedIn, createFriendRouter({ friends }));
```

- **`media: MediaStore | null`** is a new dependency, like `email`: the real server passes
  Cloudinary (or `null`), tests pass `FakeMediaStore`. This is **dependency injection**: the app
  receives its collaborators instead of creating them, which is what makes it testable.
- **Services are built once** at startup and shared by every request. `friends` receives `users`
  (it reuses `findVisibleUser`), so the dependency direction is friends → users, never back.
- **`loggedIn`** is an array of two middleware spread into `app.use`. Order matters:
  `requireAuth` first sets `req.userId`, then the per-user limiter uses it as its key. Swap them and
  every request would be counted under `user:undefined`, one shared bucket for everybody.
- `/api/auth` is **not** behind `loggedIn`: signup and login happen before you have a token; its
  own routes add `requireAuth` where needed.

---

## Updated in M3
Two more services (`posts` needs `users` for `findVisibleUser`; `stories` stands alone) and two
more routers behind `loggedIn`: `/api/posts` and `/api/stories`. Both get `userLimits` so their
upload routes can use the upload limiter.

## Updated in M5: `buildApp` and the realtime wiring
- **`buildApp(deps)`** creates everything and returns `{ app, hub, chats, notifications }`.
  `createApp(deps)` still exists and returns just `buildApp(deps).app`, so older callers and
  tests didn't change.
- The **hub** is created here (or taken from `deps.hub`), then handed to the services that push
  events: auth, friends, notifications, chats. `server.ts` needs the same hub and the chat
  service to attach Socket.IO, which is why `buildApp` returns them.
- Order matters: `notifications` is built before `friends` and `posts`, which depend on it.
- New routers: `/api/chats` and `/api/notifications`, both behind `loggedIn`.

## Updated in M6

`buildApp` creates the calls service (`createCallService` with the hub, images, notifications and
an optional `callRingMs` for tests), mounts `/api/calls` behind login, and returns `calls` so
`server.ts` can hand it to the socket server and stop its timers on shutdown.

## Updated in M7

`AppDeps` gained `redis?: RedisConnections | null`. `buildApp` passes it to both rate-limiter
factories and to `createHealthRouter`. `null` or absent means everything stays in memory, which
is what tests and a single instance use.

## Updated in M8

- `app.set('trust proxy', env.TRUST_PROXY_HOPS)` — was hard-coded to 1. Now configurable per
  deployment because production has a different chain (Vercel → Render) than local Nginx. See
  the env.ts walkthrough for what "hops" means. `req.ip` (used by every per-IP rate limit) is
  the result.
- Calls router now receives `iceServers: createIceServerProvider(env, logger)` instead of the env
  values directly: the route asks a function for servers, and the decision "coturn or
  Cloudflare" is made once here at startup.
