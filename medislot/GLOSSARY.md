# MediSlot glossary

Format: **Term**: clinic analogy (when one fits) → plain meaning → where it appears.

## Platform & language
- **Node.js**: runs JavaScript outside the browser. Our API and worker run on Node 22.
- **TypeScript**: JavaScript plus types (labels saying what kind of value a
  variable holds). Like a form with labelled boxes, so nobody writes a phone
  number in the date box. Checked by `tsc`.
- **Type stripping**: Node 22 deleting the type annotations from a `.ts` file
  and running the rest. Why we have no backend build step (ADR 0001).
- **`erasableSyntaxOnly`**: compiler flag banning TS features Node can't strip (enums, namespaces).
- **ES modules (`import`/`export`)**: the standard JavaScript module system; `"type": "module"`.
- **npm workspaces**: several packages in one repo sharing one install and lock file.
- **Lock file (`package-lock.json`)**: records exact versions of every dependency so every machine installs the same thing. `npm ci` installs exactly it.
- **devDependencies**: tools needed only for development/testing; skipped in production.

## Backend
- **Express**: receptionist routing each visitor to the right counter. HTTP framework.
- **Middleware**: a checkpoint every request passes through (e.g. JSON body parsing).
- **Router**: a group of related routes mounted under a prefix (`/api/health`).
- **Error handler**: Express middleware with 4 arguments, called when anything throws.
- **Dependency injection**: giving a component what it needs instead of it creating it; lets tests pass fakes. `createApp({ checks })`.
- **Environment variable**: a setting given to a process from outside; secrets and per-environment config.
- **Fail fast**: crash at startup on bad config, not later on a random request.
- **Graceful shutdown**: closing time: stop letting people in, finish those inside, lock up. On SIGTERM.
- **SIGTERM / SIGINT**: "please stop" signals from the platform / Ctrl+C.
- **Liveness vs readiness**: "is the receptionist at the desk?" vs "can they also reach the register?". Failed liveness → restart; failed readiness → stop sending traffic.
- **HTTP 503**: "Service Unavailable": temporarily can't serve.
- **`Promise.all` / `Promise.allSettled` / `Promise.race`**: wait for all (fail on first error) / wait for all (never fail) / take the first to finish.

## Data
- **PostgreSQL**: the register written in pen; the source of truth.
- **Connection pool**: a few shared phone lines to the lab instead of a new line per call.
- **`timestamptz` / UTC**: store every time in one universal zone; convert for display (default Asia/Kolkata).
- **Redis**: an in-memory data store; our whiteboard (cache) and wall to-do list (queue).
- **ioredis**: the Node Redis client.
- *(M1+) migration, transaction, row lock, exclusion constraint, isolation level.*

## Jobs
- **Job queue**: the to-do list on the reception wall.
- **Job**: one card on that list (`ping`, later `expire-hold`).
- **Worker**: an assistant taking cards off the list and doing them.
- **BullMQ**: the job-queue library, storing jobs in Redis.
- **Concurrency (worker)**: how many cards one assistant handles at once.
- **`maxRetriesPerRequest: null`**: worker's Redis connection never gives up on long waits; required by BullMQ.

## Frontend
- **React**: builds the UI from components (functions returning JSX).
- **JSX**: HTML-like syntax inside JavaScript.
- **State / `useState`**: a value React remembers; changing it redraws.
- **Effect / `useEffect`**: work done after drawing (e.g. fetch); cleanup runs on unmount.
- **StrictMode**: development-only double-running to expose bugs.
- **Discriminated union**: a type with a `kind` field so impossible states can't exist.
- **Vite**: dev server + build tool. **Proxy**: Vite forwarding `/api` to the API so the browser sees one origin.
- **CORS**: browser rule blocking calls to other origins unless allowed; avoided by same-origin proxying.
- **Tailwind CSS**: styling with small utility classes in the markup.

## Validation
- **Zod**: describes valid data; checks it at runtime; `z.infer` gives the TS type.
- **`z.coerce`**: convert (e.g. string → number) before validating.

## Tooling
- **ESLint**: finds likely bugs without running code. **Prettier**: auto-formatter.
- **Vitest**: test runner. **Supertest**: calls an Express app in memory.
- **Unit test**: one piece, with fakes. **Integration test**: real Postgres/Redis.
- **Docker image / container**: packaged app / running instance of it. **Volume**: storage that survives restarts. **Healthcheck**: command deciding a container is ready.
- **Docker layer cache**: Docker reuses unchanged build steps; why we copy `package.json` before source.
- **CI (GitHub Actions)**: every push checked on a fresh machine. **Service container**: Postgres/Redis started next to a CI job.
- **ADR**: Architecture Decision Record: one decision, alternatives, why.
