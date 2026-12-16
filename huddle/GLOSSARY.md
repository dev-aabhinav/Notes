# Glossary

Analogy first, then the technical meaning. Grows every milestone. (M0 terms.)

| Term | Analogy | Technical meaning |
|---|---|---|
| **ADR** | the hostel's minutes book: why each rule was made | Architecture Decision Record: one short doc per decision with context, alternatives, consequences |
| **async/await** | dropping a request slip and serving the next student until the cabinet rings | `await` pauses one async function until a promise settles; the thread keeps serving others |
| **CI** | the inspector who checks every room after any change | Continuous Integration: automated lint/test/build on every push |
| **Connection pool** | a few phone lines to the records room kept permanently open | reusable open DB connections shared by all requests |
| **Container** | a prefabricated room delivered ready to use | an isolated process with its own filesystem, started from an image |
| **CORS** | the gate desk: only students from listed hostels may read the office's replies | browser rule: a page may read a cross-origin response only if the server allows its origin |
| **Dependency injection** | handing the clerk the key they need instead of them fetching it | passing what a function needs (config, services) as arguments, so tests can pass fakes |
| **Environment variable** | the keys in the key cabinet, different in every building | key/value strings given to a process; config and secrets live here, not in code |
| **ES modules** | — | JavaScript's standard `import`/`export` module system; `"type": "module"` in package.json |
| **Event loop** | one clerk who never waits at the cabinet, always serving the next person | Node's single thread runs callbacks as I/O completes; blocking it stalls everyone |
| **Express** | the hostel office building | minimal Node.js HTTP framework built from middleware and routes |
| **Fail fast** | not opening the office at all if the gate key is missing | detect bad config/state at startup and stop immediately with a clear error |
| **Health check (liveness)** | "is anyone at the desk?" | endpoint showing the process is up; failure → restart |
| **Health check (readiness)** | "can you process forms right now?" | endpoint showing dependencies work; failure → stop routing traffic |
| **Helmet** | the security stamp on every reply | Express middleware that sets protective HTTP headers |
| **HTTP status 404 / 500 / 503** | wrong counter / clerk fainted / office temporarily closed | not found / server error / service unavailable |
| **jsdom** | a cardboard model of a room for rehearsals | a JavaScript implementation of the browser DOM, used in tests |
| **Lockfile** | the exact shopping receipt | `package-lock.json`: exact versions + checksums of every installed package |
| **Middleware** | a desk in the row every form passes | `(req, res, next)` function in Express's request pipeline |
| **Mongoose** | the records-room clerk who knows the filing rules | ODM for MongoDB: schemas, validation, models |
| **Monorepo** | all hostel blocks managed by one office | one repo holding several packages (server, client) |
| **Origin** | which hostel you come from | scheme + host + port of a URL |
| **Promise** | a receipt for something that will be ready later | object representing a future value: pending → fulfilled / rejected |
| **Proxy (dev)** | your floor desk that passes forms to the office | Vite forwards `/api` requests to the API, making them same-origin |
| **React component / state / effect** | a room's layout / what's on its whiteboard / chores done after setting up the room | function returning UI / remembered value causing re-render / side effect after render |
| **SIGTERM** | the warden's closing bell | OS signal asking a process to stop gracefully |
| **Supertest** | a rehearsal where you hand forms to the office without walking through the street | sends HTTP requests to an Express app in memory for tests |
| **TypeScript** | labels on every box saying what may go inside | JavaScript plus static types, checked at compile time, erased at runtime |
| **Volume (Docker)** | a storage locker that survives when the room is removed | persistent storage outside a container's lifecycle |
| **Zod** | the form checker who rejects forms with missing or wrong fields | runtime schema validation library that also produces TypeScript types |
