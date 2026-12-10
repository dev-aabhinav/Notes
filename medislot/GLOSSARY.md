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
- **Migration**: a numbered SQL file that changes the schema; applied once, in order, never edited.
- **Transaction**: a group of statements that succeed or fail together (`BEGIN … COMMIT` / `ROLLBACK`).
- **Constraint**: a rule the database enforces on every write: `NOT NULL`, `UNIQUE`, `CHECK`, `FOREIGN KEY`, `EXCLUDE`.
- **Foreign key**: "this value must exist in that table". `CASCADE` deletes dependants; `RESTRICT` refuses.
- **Index**: a sorted lookup structure (a book's index) making `WHERE` fast. FKs aren't indexed automatically.
- **Partial unique index**: uniqueness only for rows matching a `WHERE`, e.g. one *booked* appointment per slot.
- **Range type / `tstzrange`**: a "from–to" value; `&&` means overlaps. `[)` = start included, end excluded.
- **Exclusion constraint**: "no two rows with equal X and overlapping Y", e.g. no overlapping slots for a doctor.
- **`btree_gist`**: extension letting one exclusion constraint mix `=` and `&&`.
- **Advisory lock**: a named lock the app asks Postgres for; used so two migration runs can't overlap.
- **UUID**: random 128-bit id; not guessable or countable like 1, 2, 3.
- **Paise**: 1/100 rupee; money stored as an integer to avoid float rounding.
- **Denormalisation**: copying a value (e.g. `doctor_id` onto appointments) to avoid a join.
- **Version column**: counter used for optimistic locking (M3).
- **Postgres error codes**: `23505` unique violation, `23P01` exclusion violation, `23514` check violation.
- **TRUNCATE … CASCADE**: empty tables instantly, including tables that reference them.
- **Query builder (Kysely)**: builds SQL from typed method calls; parameters (`$1`) prevent SQL injection.
- **SQL injection**: user input interpreted as SQL. Prevented by sending values as parameters.
- **Seed data**: fake data loaded for development and demos.
- **Correlated subquery**: a subquery that refers to the outer row (count doctors *of this clinic*).
- **Materialised slots**: slots stored as real rows (so they can be locked and constrained), not computed on the fly.
- **`generate_series`**: SQL function producing a sequence of rows (days, times), like a loop inside SQL.
- **`LATERAL`**: a subquery that runs once per outer row and can use its columns.
- **`AT TIME ZONE`**: `timestamp AT TIME ZONE 'Asia/Kolkata'` = "this wall-clock time in Kolkata" → a UTC instant.
- **IANA timezone** (`Asia/Kolkata`, `America/New_York`): named zone with its full DST history; Postgres ships the database.
- **DST**: daylight saving time. Spring forward = an hour that doesn't exist; fall back = an hour that happens twice.
- **Clinic-local day**: a calendar date in the clinic's zone; for IST it runs 18:30Z → 18:30Z.
- **Half-open interval `[)`**: start included, end excluded; back-to-back ranges don't overlap.
- **`ON CONFLICT DO NOTHING`**: skip a row that would violate a unique/exclusion constraint instead of failing.
- **Idempotent job**: running it twice has the same effect as once (e.g. slot generation).
- **Row lock / `SELECT … FOR UPDATE`**: lock a row until the transaction ends; others wanting to lock it wait. Used to serialise schedule edits.
- **`ILIKE`**: case-insensitive pattern match; `%` and `_` are wildcards (escape them in user input).
- **Stable ordering**: an `ORDER BY` that ends with a unique column so pagination doesn't repeat or skip rows.
- **`bigint` in JS (`0n`)**: counts from Postgres/Kysely can be bigint; convert with `Number()`.
- *(M3) isolation level, serializable, optimistic vs pessimistic locking.*

## HTTP & API
- **PUT vs PATCH**: PUT replaces the whole resource ("here is my full schedule"); PATCH changes part of it.
- **Query string**: `?specialty=x&limit=20`; always text, so numbers need coercion.
- **Pagination (`limit`/`offset`)**: return results in pages; caps stop huge responses.
- **404 vs 403 for others' resources**: 404 doesn't confirm the id exists.

## Auth & security
- **Authentication vs authorisation**: who are you (login) vs what may you do (roles).
- **RBAC**: role-based access control: permissions by role (patient, doctor, clinic admin).
- **401 vs 403**: not logged in vs logged in but not allowed.
- **Hash (password)**: one-way transformation; **salt**: random bytes per password; **scrypt**: slow, memory-hard password hash.
- **Timing attack**: learning secrets from how long a response takes. Countered with `timingSafeEqual` and a dummy hash.
- **User enumeration**: discovering which emails have accounts; login gives one message for both failures.
- **Session**: the visitor badge: random token in a cookie → `{ userId }` in Redis with a TTL.
- **TTL**: time to live; Redis deletes the key automatically.
- **Session rotation / fixation**: new token at every login, so a planted token is useless.
- **Cookie flags**: `HttpOnly` (no JS access), `Secure` (HTTPS only), `SameSite=Lax` (not sent on cross-site POSTs).
- **XSS**: injected script running in our page. **CSRF**: another site making your browser send requests to ours.
- **Privilege escalation**: gaining a higher role; prevented by signup ignoring `role`.
- **Check-then-act race**: two requests both pass a "SELECT first" check, then both act. Fixed by letting a constraint decide.
- **Idempotency key**: client-chosen id making a retried request safe: same key → same saved response.
- **Declaration merging**: adding fields to an existing TS interface (e.g. `res.locals.user`).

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
- **SPA (single-page app)**: one HTML page; JavaScript swaps screens without full reloads.
- **React Router**: maps URLs to pages; `Link`/`NavLink` change the URL without reloading; `Outlet` is where child pages render.
- **Context**: a value (here: the logged-in user) any component can read without passing props down.
- **Custom hook**: a function starting with `use` that bundles state/effects (`useAsync`, `useCountdown`).
- **`useRef`**: a box that keeps a value across renders without causing a re-render (idempotency keys).
- **`useMemo` / `useCallback`**: keep the same object/function between renders unless inputs change.
- **Controlled component**: the parent owns the value and passes `value` + `onChange`.
- **Render prop**: passing a function as `children` that receives data (`AsyncView`).
- **AbortController**: cancels a fetch; used so stale responses never land.
- **Route guard**: hides pages from the wrong role; not security, the API checks again.
- **Loading / error / empty states**: the three things every data screen must handle besides the data.
- **ARIA (`aria-pressed`, `aria-invalid`, `role="alert"`)**: attributes that tell screen readers what an element is or its state.
- **Responsive (`sm:`, `md:`, `lg:`)**: Tailwind prefixes applying styles from a screen width up.
- **NDJSON**: newline-delimited JSON, one object per line; good for streaming.
- **Streaming response / `ReadableStream`**: reading the body piece by piece as it arrives.
- **Async generator (`async function*`)**: a function that `yield`s values over time; consumed with `for await`.
- **TextDecoder `stream: true`**: keeps half a multi-byte character for the next chunk.
- **End-to-end (e2e) test / Playwright**: a real browser clicking the real app.
- **Locator by role**: finding elements the way users do (`getByRole('button', { name })`).
- **Browser context**: an isolated browser session (own cookies); two of them = two different users.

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

## M3: booking & concurrency
- **Race condition**: result depends on who gets there first; two patients both see "free" and both book.
- **Transaction**: group of statements that all happen or none (rollback). *One visit to the register: either the whole line is written or nothing.*
- **Isolation level**: how much running transactions see of each other. **READ COMMITTED** (Postgres default): each *statement* sees a fresh snapshot of committed data. **SERIALIZABLE**: result equals some one-at-a-time order, or a transaction is aborted.
- **Snapshot**: frozen view of committed data a statement (or transaction) reads. Why lock-then-read must be two statements (pessimistic bug).
- **SSI (Serializable Snapshot Isolation)**: how Postgres implements SERIALIZABLE; detects dangerous read/write patterns and aborts with 40001.
- **Row lock / `FOR UPDATE`**: "hand over this register line"; others wanting it wait.
- **Pessimistic locking**: lock first, then read and write. **Optimistic locking**: read freely, write only if `version` is unchanged; 0 rows updated = lost.
- **Version column**: counter bumped on every write; lets optimistic locking detect changes.
- **Deadlock**: A waits for B's lock while B waits for A's. Postgres kills one (40P01). Avoided with **lock ordering** (always lock lower id first).
- **Check-then-act**: read a condition, then act on it; racy unless the read and the act are atomic (`UPDATE … WHERE … RETURNING`).
- **Idempotency key**: client-chosen id per action; repeats return the saved answer. **Replay**: returning that saved answer (`Idempotent-Replayed: true`).
- **409 Conflict / 410 Gone / 422 Unprocessable**: state clash (slot taken) / thing existed but expired (hold) / request understood but invalid (key reused with different body).
- **Exponential backoff + jitter**: wait longer after each failure, plus randomness so retries don't collide.
- **Latency / p50 / p95 / p99**: time per request; the value 50% / 95% / 99% of requests are under. **Throughput**: requests finished per second. **Wall time**: start of first to end of last.
- **Connection pool**: fixed set of open DB connections shared by requests; when all are busy, requests queue.
- **Strategy pattern**: several interchangeable implementations behind one interface.

## M4: background jobs
- **Job queue**: list of work to do later or elsewhere. *The to-do list on the reception wall.* **Producer**: adds jobs (API). **Consumer / worker**: takes and runs them.
- **BullMQ**: Node job-queue library storing jobs in Redis. **Delayed job**: runs at a future time (hold expiry, reminders). **Job scheduler / repeatable job**: created on a schedule (`every` or cron).
- **Cron expression**: `minute hour day month weekday`; `30 0 * * *` = 00:30 daily. **tz**: which timezone the cron time means.
- **At-least-once delivery**: a job may run more than once (crash after work, before acknowledgement). **Exactly-once**: impossible across two systems without help; we approximate with idempotency.
- **Idempotent handler**: safe to run twice; re-reads state and skips finished work. *Assistant checks the register before acting on a card.*
- **Retry / attempts**: run a failed job again. **Exponential backoff**: 1 s, 2 s, 4 s, 8 s between attempts.
- **UnrecoverableError**: "don't retry, this will never work" → straight to failed.
- **Dead-letter / failed list**: where jobs go after their last attempt; reviewed and retried by an admin.
- **Job lock / stalled job**: a running job's lease in Redis; if the worker dies the lease expires and the job is put back. *Assistant must keep saying "still on it".*
- **Graceful shutdown**: stop taking work, finish what's running, then exit (SIGTERM).
- **SIGTERM / SIGINT / SIGKILL**: polite stop from the platform / Ctrl+C / instant kill that can't be caught.
- **Enqueue after commit**: queue jobs only once the transaction is durable, so jobs never refer to rolled-back data.
- **Transactional outbox**: write outgoing messages to a DB table in the same transaction, relay them later; closes the commit→enqueue gap.
- **Safety-net sweep**: periodic job that repairs anything a lost job missed.
- **Test inbox (Mailpit)**: fake mail server that catches all emails. **Mock provider**: pretend implementation (SMS) that records instead of sending.
- **Interface / dependency inversion**: code depends on `EmailSender`, not on a provider.
- **SKIP LOCKED**: `FOR UPDATE SKIP LOCKED` skips rows other transactions have locked instead of waiting; queue-style "take the next free one".
- **Waitlist offer**: a freed slot held for the first waiting patient for 15 minutes.

## M5: caching and rate limiting
- **Cache**: fast copy of data that's slow to compute. *The whiteboard by the entrance.* **Hit** = found in cache; **miss** = had to compute. **Hit rate** = hits / (hits + misses).
- **Cache-aside (lazy loading)**: read cache → on miss read DB and fill cache. Writes go to the DB and invalidate.
- **Write-through**: writes update DB and cache together. **TTL**: seconds before an entry expires by itself.
- **Invalidation**: making cached data stop being served. *Wiping the whiteboard.* **Versioned keys**: put a version number in the key and INCR it to invalidate.
- **Cache-aside race**: a slow reader stores data it read before a write, after the write's invalidation; fixed by versions.
- **Stale data**: cached copy that no longer matches the DB.
- **Fail open / fail closed**: on dependency failure, allow (keep working, less protection) / refuse (safe, unavailable).
- **Kill switch**: config to turn a feature off instantly (`AVAILABILITY_CACHE=off`).
- **Rate limiting**: max requests per key per time window. *The door guard.* **429 Too Many Requests**, **Retry-After** header.
- **Fixed window / sliding window log / token bucket**: three counting algorithms; we use the sliding log (exact, last N seconds).
- **Sorted set (ZSET)**: Redis set ordered by a score (here a timestamp). **Lua script**: runs atomically inside Redis.
- **Brute force / credential stuffing**: guessing passwords / trying leaked passwords across many accounts; why we limit per IP and per email.
- **X-Forwarded-For / trust proxy**: header proxies add with the client IP; trust only the known number of hops.
- **Closed-loop load test**: each client waits for a reply before the next request.

## M6: frontend and Concurrency Lab
| Term | Clinic analogy |
| --- | --- |
| Patient dashboard | The self-service kiosk |
| Doctor day view | The printed daily sheet |
| Admin dashboard | The practice manager's office |
| Hold countdown | The egg timer while your name is pencilled in |
| Concurrency Lab | 500 people rushing the desk for one chair, then checking the register |
| Load-test patient | A cardboard cut-out in the queue: counts, can't log in |
| Pool size | How many clerks can open the register at once |

## M7: load testing and scaling
| Term | Meaning | Clinic analogy |
| --- | --- | --- |
| k6 | Load-testing tool; scripts in JS, engine in Go | The fire-drill coordinator with a stopwatch |
| VU (virtual user) | One simulated user running the script in a loop | One stand-in actor |
| Arrival rate | Start N requests per second no matter how slow the server is | Actors walk in on a timetable, even if the queue is long |
| Dropped iterations | Requests k6 wanted to start but had no free VU for | Actors who gave up at the door |
| p95 | 95% of requests were faster than this | The wait that 1 patient in 20 suffers |
| Bottleneck | The one resource that limits everything else | The single receptionist everyone queues for |
| Load-test traffic | Simulated requests, never real users | Drill, not a real emergency |
| node:cluster | Several Node processes sharing one port | More desks under one sign, a manager who opens and closes them |
| WEB_CONCURRENCY | How many API processes to run | How many desks are open |
| Advisory lock | A named lock in Postgres your app defines the meaning of | "Room in use" sign hung on the register itself |
| pg_stat_statements | Postgres extension: time spent per query | The register's log of who kept the clerks busy longest |
| TTL-only cache | Kept for N seconds, never wiped early | Leaflet reprinted every 5 seconds |
| Fail open | If the helper is down, carry on without it | If the leaflet printer jams, ask the register |
| Connection pool wait | Request waiting for a free DB connection | Waiting for a free clerk |

## M8: deployment
| Term | Meaning | Clinic analogy |
| --- | --- | --- |
| Free tier / quota | A plan with hard monthly limits instead of a bill | A rent-free room with a meter that switches off at the limit |
| Cold start | A sleeping service waking on the first request (~1 min on Render free) | Unlocking and switching on the lights when the first patient knocks |
| Blueprint (render.yaml) | Service settings as code in the repo | The written lease |
| Rewrite (Vercel) | The edge server forwards `/api/*` to another host; the browser sees one origin | Front desk passes questions through the back corridor |
| Same origin | Same scheme + host + port; cookies and fetches need no CORS | One address for the whole clinic |
| Deploy hook | A secret URL that starts a deploy when POSTed | A doorbell only the builder has |
| Continuous deployment | Every green commit on main goes live automatically | Renovations happen only after the inspector signs off |
| Smoke test | A few real requests after deploying to catch obvious breakage | Walking through after renovations |
| Backward-compatible migration | Schema change the old code still works with (add, don't rename/drop) | New shelves added before the old ones are removed |
| Rollback | Go back to the previous working version | Reopen yesterday's room while the new one is fixed |
| Connection pooler (PgBouncer, transaction mode) | Shares few DB connections among many clients per transaction; loses session settings | Clerks swap desks between every task, so sticky notes don't stay |
| Direct connection | One client owns the connection for its lifetime | Your own clerk for the whole visit |
| Drain delay | How long an idle worker waits on Redis before asking again | How long the assistant waits by the phone before checking the to-do list |
| Shutdown hook | Work to finish before the process exits | "Is anyone still on a call?" before locking up |
| Demo reset | Nightly wipe and reseed of the public demo | The night cleaner |
| Runbook | Symptom → check → fix instructions | The laminated sheet behind the desk |

## M9: system design and polish
| Term | Meaning | Clinic analogy |
| --- | --- | --- |
| Consistency guarantee | What a reader is promised about freshness/correctness of data | "The register is always right; the whiteboard may be a minute old" |
| Strong vs eventual consistency | Always the latest truth vs becomes correct after a short delay | Register vs whiteboard |
| Failure mode | A specific way the system can break, and its effect | "If the phone lines go down…" |
| Read replica | A read-only copy of the database that lags slightly | A photocopy of the register for the waiting room |
| Sharding (by clinic) | Splitting data across databases by a key | Each clinic keeps its own register |
| Single point of failure | One component whose loss stops everything | The only key to the register cupboard |
| Overbooking | Selling more than capacity on purpose (airlines) | Never allowed: one chair, one patient |
| CSRF | A hostile site making your browser send a request to another site | A forged note handed to the receptionist |
| Global rate limit | One budget shared by everyone | The reset switch's 10-minute timer |
