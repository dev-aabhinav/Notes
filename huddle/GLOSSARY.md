# Glossary

Analogy first, then the technical meaning. Grows every milestone. (M0–M3 terms.)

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

## M1: auth and security

| Term | Analogy | Technical meaning |
|---|---|---|
| **Access token** | hostel ID card, valid 15 minutes, checked by the gate guard without phoning the office | short-lived JWT sent as `Authorization: Bearer`; verified by signature |
| **Account enumeration** | finding out which rooms are occupied by asking the office tricky questions | learning which emails have accounts from different responses or timings |
| **argon2id** | a slow, memory-hungry fingerprint machine | memory-hard password hashing function, OWASP's first choice |
| **Atomic update** | the clerk checks and stamps the slip in one motion, nobody can cut in | a single-document MongoDB update is applied completely and in isolation |
| **Bearer token** | whoever holds the card gets in | credential that grants access to whoever presents it |
| **Closure** | a clerk who remembers the instructions given when they were hired | a function that keeps access to variables from the scope it was created in |
| **Cookie attributes** | how the sealed envelope may travel | `HttpOnly` (no JS), `Secure` (HTTPS only), `SameSite` (cross-site rules), `Path`, `Max-Age` |
| **CSRF** | a prankster slipping a pre-filled form into your bag, clipped to your ID | another site making your browser send a request that carries your cookies |
| **Declaration merging** | adding a column to the official form | TypeScript merges interface declarations, e.g. adding `userId` to Express's `Request` |
| **Dependency injection** | handing the clerk their tools instead of them fetching them | passing collaborators (logger, email, config) in, so tests can pass fakes |
| **HMAC** | a fingerprint made with the warden's personal stamp | keyed hash; cannot be recomputed without the secret key |
| **Idempotent** | pressing the lift button twice still calls one lift | repeating the operation has the same effect as doing it once |
| **JWT** | a card with your room number in plain view and a tamper-proof stamp | `header.payload.signature`, base64url; readable by anyone, unforgeable without the key |
| **Mass assignment** | ticking "warden approved" on your own form | client sets fields it shouldn't (e.g. `emailVerified`) |
| **NoSQL injection** | writing "any room" in the room-number box | sending query operators (`{ "$ne": null }`) where a plain value was expected |
| **OTP / one-time code** | a number posted to your room, read back at the counter once | short code proving inbox access; single use, expires |
| **Rate limiting** | only so many forms per visitor per quarter hour | cap requests per key (IP) per window; 429 when exceeded |
| **Refresh token** | the sealed renewal slip | long-lived opaque token, stored hashed, exchanged for new access tokens |
| **Refresh-token rotation / family** | every renewal tears up the old slip; all slips from one visit form a chain | new refresh token on each use; reuse of an old one revokes the chain |
| **Salt** | a random ink colour per student so identical passwords look different | random bytes mixed into each password hash |
| **Service layer** | the rulebook clerk in the back office | business logic with no HTTP knowledge, called by routes (and later sockets) |
| **Stateless vs stateful** | ID card checked by its stamp vs slip checked against the office ledger | verifiable by itself vs meaningful only via server-side storage |
| **Timing attack** | guessing by how long the clerk takes to answer | learning secrets from response-time differences; defeated by constant-time comparison and equal work |
| **TTL index** | a cleaner who removes expired slips about once a minute | MongoDB index that deletes documents after a date; lazy (~60 s), not for security checks |
| **Upsert** | update the slip if there is one, otherwise write a new one | update-or-insert in one operation |
| **XSS** | someone sneaking a note into the office's notice board that tricks visitors | injected script running on our page with our page's privileges |

## M2: profiles, friends and media

| Term | Analogy | Technical meaning |
|---|---|---|
| **Aggregation pipeline** | an assembly line in the records room; only the finished list comes out | MongoDB stages (`$match`, `$unwind`, `$group`, `$sort`, `$limit`) run in order inside the database |
| **`$addToSet` / `$pull`** | write a name in the register only if it isn't there / cross out every copy | array update operators; both idempotent |
| **base64url** | writing a slip in letters that survive being shouted down a corridor | byte encoding using URL-safe characters (`-`, `_` instead of `+`, `/`) |
| **`bulkWrite`** | handing the clerk two forms in one trip | several write operations in one round trip; not a transaction |
| **CDN** | photo copies kept in every block's common room | servers worldwide caching files near users |
| **Cursor pagination** | "continue after `meera_k`" slip | page by the last-seen sort key instead of skipping N rows |
| **Idempotent** | pressing the lift button twice still calls one lift | doing an operation again leaves the same result |
| **Magic bytes** | opening the parcel flap instead of trusting the label | fixed first bytes identifying a file format |
| **multer** | the parcel counter with a scale | Express middleware parsing `multipart/form-data` uploads |
| **Multikey index** | an index card for every word in a name, not just the first | MongoDB index on an array field: one entry per element |
| **Multipart form data** | a parcel with several labelled compartments | request body split into parts with their own headers; carries raw file bytes |
| **Opaque token** | a sealed slip you return without reading | value the client must send back unchanged and not interpret |
| **`populate`** | the clerk fetching the resident's card for each slip | Mongoose replacing referenced ids with documents via a second query |
| **ReDoS** | a riddle that keeps the clerk busy all day | regex patterns with catastrophic backtracking used to burn CPU |
| **Test double / fake** | a practice studio that only notes what it received | simplified stand-in for a real dependency in tests |
| **Transformation URL** | "reference 123, passport size" | Cloudinary URL segment (`c_fill,w_96,f_auto,q_auto`) describing resize, crop, format, quality |
| **Unique index (as a race guard)** | the register refuses a second identical entry | database-enforced uniqueness; the last line of defence against concurrent duplicates |

## M3: feed and stories

| Term | Analogy | Technical meaning |
|---|---|---|
| **502 Bad Gateway** | the studio lost your photo, not your fault or the office's | an upstream service the server depends on failed |
| **Claim-then-act** | taking the slip off the board before doing the job, so nobody else does it too | atomically take ownership of a task (e.g. `findOneAndDelete`) before its side effects |
| **Counter (denormalised)** | the "+1" tally written on the notice itself | a stored value you could compute, kept to make reads cheap |
| **Fan-out on read / on write** | reading every friend's board when you look vs copying each notice to every friend's board | build feeds at query time vs at post time |
| **`explain`** | asking the clerk how they'd search, not for the result | MongoDB's query plan with stages and execution stats |
| **Image digest** | a fingerprint of the exact photo print | content hash of a container image; same digest = same image |
| **N+1 queries** | asking the office once for the list, then once per name | one query per item after loading a list; fixed by batching with `$in` |
| **`Promise.allSettled`** | waiting until every parcel either arrived or was lost, then checking each | resolves after all promises settle, reporting each outcome |
| **Safe method (HTTP)** | looking at the board never changes it | GET/HEAD must not change server state |
| **`SORT_MERGE`** | merging already-sorted piles instead of sorting one big heap | plan stage merging several index ranges that are each already in order |
| **Sweeper** | the warden's rounds removing expired notices | periodic background job that cleans up expired data |
| **Tiebreak key** | adding room number when two names match | a unique field added to a sort so the order is total |


## M4: web app

| Term | Analogy | Technical meaning |
|---|---|---|
| **Accessible name** | the name tag a blind visitor's guide reads out | text assistive tech announces for an element (label, `aria-label`, content) |
| **`aria-pressed` / `role="alert"` / `role="status"`** | a switch that says on/off; a shout; a quiet note | ARIA attributes: toggle state; announce immediately; announce politely |
| **Closure (stale)** | a photo of the board taken earlier: it won't show new notices | a function keeps the variables of the render it was created in |
| **Infinite query** | a stack of notice pages, fetching the next only when asked | RTK Query endpoint that keeps all loaded pages and fetches the next by cursor |
| **Layout route** | the hostel corridor every room opens onto | route with an element and `<Outlet />` but no path of its own |
| **Listener middleware** | the warden's assistant who acts after each register entry | Redux middleware that runs side effects in response to actions |
| **MSW (Mock Service Worker)** | a trained friend answering the real intercom with scripted replies | intercepts network requests in tests (or the browser) and returns fake responses |
| **Object URL** | a temporary pass for a photo you're still holding | `blob:` URL pointing to an in-memory file; must be revoked to free memory |
| **Optimistic update** | saying "court booked" while walking to the office, cancelling if refused | update the UI before the server confirms, roll back on failure |
| **Provider (context)** | the hostel PA system: everyone inside can hear it | React context making a value (the store) available to all descendants |
| **RTK Query tag** | a label on a notice ("mess menu"); changing the menu takes down every notice with that label | cache key group: queries provide, mutations invalidate, invalidated queries refetch |
| **Single-flight / promise mutex** | one student goes to renew the ID cards, the others wait for them | share one in-flight promise so concurrent callers trigger one operation |
| **StrictMode** | a fire drill: doing everything twice to check you clean up | dev-only React mode that double-invokes renders and effects |
| **`useEffectEvent`** | a phone that always reaches whoever is on duty now | React hook for a function effects can call that always sees the latest state |

## M5: chat and real-time

| Term | Analogy | Technical meaning |
|---|---|---|
| **WebSocket** | an intercom line left open between your room and the office | a long-lived, two-way connection over one TCP connection, started from HTTP |
| **Socket.IO** | the hostel's intercom system: lines, channels, "did you hear me?" | library on WebSockets adding events, acks, rooms, reconnection and heartbeats |
| **Event** | an announcement on the intercom | a named message with data, sent in either direction |
| **Acknowledgement (ack)** | "got it" from the other end | a callback the receiver calls to answer an event (request/response over a socket) |
| **Room** | an intercom channel for a corridor or a club | a named group of sockets; emitting to it reaches all of them |
| **Handshake auth** | showing your ID card before getting a line | verifying the token sent with the connection request, before accepting it |
| **Heartbeat (ping/pong)** | the warden checking each line every few seconds | periodic messages that detect dead connections |
| **Presence** | the in/out board at the gate | whether a user has at least one open connection, plus last seen |
| **Idempotency key** | the number you write on your letter so the clerk spots a resubmission | a client-chosen id that makes repeating a request harmless |
| **At-least-once delivery** | resending a letter until you get a receipt | retry until acknowledged; may deliver more than once, so receivers dedupe |
| **Persist-then-deliver** | file the letter in the register before ringing the recipient | store a message before acking or broadcasting it |
| **Sequence number (seq)** | the register number stamped on each letter | per-chat increasing counter that defines message order |
| **High-water mark** | "collected everything up to letter 57" | one number marking progress through an ordered stream (read/delivered receipts) |
| **Catch-up** | "what did I miss since letter 57?" after the line comes back | fetching messages with seq greater than the last one held, after reconnecting |
| **Outbox** | the tray of letters you've written but the office hasn't stamped yet | client-side list of unsent/unconfirmed messages, retried until acked |
| **Fan-out** | the office ringing every room in a club | sending one event to many recipients |
| **Hub (in this project)** | the office's switchboard operator | small object services call to emit to users/chats without knowing Socket.IO |
| **Race condition** | two wardens updating the in/out board from different gates at once | a bug that depends on the timing of concurrent operations |
| **Flaky test** | a fire drill that sometimes "fails" because someone's watch is slow | a test that passes or fails without code changes; a question, not noise |
| **Best effort** | slipping a note under the door; if it falls, the main job is still done | a side operation whose failure is logged but never fails the main action |
| **`$max` / `$inc`** | "raise the mark only if higher" / "take the next number" | MongoDB atomic update operators |
| **`dvh`** | the room's real height with the door open or shut | CSS dynamic viewport height unit that follows mobile browser bars |


## M6: calls (WebRTC)

| Term | Analogy | Technical meaning |
|---|---|---|
| **WebRTC** | talking through the windows, room to room | browser APIs for real-time audio, video and data directly between browsers |
| **Signaling** | the notes the warden carries between two rooms so they can find each other's windows | exchanging setup messages (SDP, ICE candidates) through a server; not part of WebRTC itself, we use Socket.IO |
| **`getUserMedia`** | asking permission to use the room's microphone and camera | browser API that returns a MediaStream from the camera/mic after the user allows it |
| **MediaStream / track** | the bundle of what you send / one cable in it (sound or picture) | a stream holds tracks; each track is one audio or video source; `track.stop()` releases the device |
| **RTCPeerConnection** | the open window between two rooms | the browser object that negotiates, connects and carries a call |
| **SDP** | a note listing "I can speak Hindi or English, and show pictures at these sizes" | Session Description Protocol: text describing media, codecs and encryption fingerprints |
| **Offer / answer** | "here's what I can do" / "here's what we'll use" | the caller's SDP and the callee's reply; both are set as local/remote descriptions |
| **NAT** | the building's gate: outsiders only see the gate, not your room number | routers share one public IP among many devices and rewrite addresses |
| **ICE** | trying every window, door and passage until one gets through | Interactive Connectivity Establishment: gather candidate addresses, exchange them, test pairs, pick one that works |
| **ICE candidate** | one possible way to reach your room | an address/port/protocol (host, server-reflexive from STUN, or relay from TURN) |
| **Trickle ICE** | shouting each route as soon as you find it instead of after checking them all | sending candidates as they are discovered, to connect sooner |
| **STUN** | asking someone outside what your window looks like from the street | a server that tells a client its public address and port |
| **TURN** | passing notes through the warden when the windows can't see each other | a relay server that forwards media when no direct path works; costs bandwidth |
| **Symmetric NAT** | a gate that gives you a different outside door for every person you talk to | NAT that maps each destination to a new port, so STUN's answer doesn't work for the peer; needs TURN |
| **DTLS-SRTP** | the two rooms agree a secret code before talking, so the warden can't listen | the encryption every WebRTC media stream uses: keys agreed with DTLS, media sent with SRTP |
| **`iceTransportPolicy: 'relay'`** | only ever talk through the warden | tells the browser to use TURN candidates only (we use it to test the relay) |
| **TURN REST credentials** | a day pass whose expiry date is signed by the office | username `expiry:user`, password HMAC(secret, username); the TURN server checks it with the same secret |
| **HMAC** | a stamp only the office can make, unique to each pass | a hash of a message mixed with a secret key; can't be forged without the key |
| **Compare-and-set (atomic transition)** | take the key from the hook only if it's still on the hook | update a document only if a field still has the expected value, in one atomic operation |
| **Liveness check** | before saying a room is busy, check someone is really in it | verifying the sockets of an active call still exist, to clean up after crashes |
| **`fetchSockets`** | asking every block's intercom desk who is on a given line | Socket.IO call returning the sockets in a room, across instances with the Redis adapter |
| **`useSyncExternalStore`** | a window into a room React doesn't manage | React hook to read and subscribe to data kept outside React/Redux |
| **E2E test (Playwright)** | a full fire drill with real people, not a tabletop exercise | a test driving real browsers against the real running system |
| **Percentile (p50/p95)** | the time by which half / 95 of 100 calls had connected | the value below which that share of samples fall; p50 is the median |
| **Loopback** | calling the room next door through the building's internal line | network traffic that never leaves the machine (127.0.0.1); no real network delay |

## M7: several instances and load tests

| Term | Hostel analogy | Plain meaning |
|---|---|---|
| **Horizontal scaling** | opening a second hostel block instead of building a taller one | running more copies of a server behind a load balancer, instead of a bigger machine |
| **Load balancer / reverse proxy (Nginx)** | the gatekeeper who sends each visitor to block A or B | a server that receives every request and forwards it to one of several backend servers |
| **Sticky session** | a visitor who must keep seeing the same warden, because that warden holds their file | routing all requests of one client session to the same backend instance |
| **Long-polling** | asking at the window again and again "anything for me?", each time a fresh trip | Socket.IO's fallback transport: repeated HTTP requests carrying a session id kept in one server's memory |
| **Redis** | the shared corridor between blocks: notice board and wired intercoms | an in-memory key-value server with pub/sub; very fast because it keeps data in RAM |
| **Pub/sub** | a warden announces on the shared line; every block's speaker plays it | publish a message to a channel; every subscriber receives it; nothing is stored |
| **Redis adapter** | the intercoms of the blocks wired together | Socket.IO plugin that turns each room broadcast into a Redis PUBLISH so every instance delivers it |
| **Redis hash** | one page of the board with a line per phone a student has checked in | a key holding a small map of field → value (`HSET`, `HDEL`, `HLEN`, `HGETALL`) |
| **MULTI / transaction** | two entries written on the board in one go, nobody can write between them | Redis runs the queued commands back to back with no other client's command in between |
| **Heartbeat** | the warden signs the register every few minutes; a stale signature means the block is empty | a key each instance rewrites periodically with a short expiry; missing = instance dead |
| **TTL / expiry (`PX`)** | a notice that removes itself after a set time | Redis deletes the key automatically after that many milliseconds |
| **Fail open / fail closed** | if the tally sheet is lost: let everyone in, or let nobody in | when a safety check's dependency fails, allow requests (open) or refuse them (closed) |
| **Namespace (key prefix)** | each building's notices start with its name | a prefix on every key/channel so several apps or test files can share one Redis |
| **`session:ready`** | the warden says "your intercom is now connected to all your groups" | Huddle's event sent after a socket joined its rooms; the client's catch-up starts on it |
| **Race condition** | two people act on the same board at the same moment and the result depends on who was faster | a bug where the outcome depends on timing between concurrent operations |
| **Unhandled promise rejection** | a failed errand nobody was waiting to hear about; the office closes in alarm | a rejected promise with no `.catch`; Node.js ends the process by default |
| **Fire and forget** | posting a letter without asking for a receipt | starting an operation without waiting for or checking its result |
| **`Proxy` (JavaScript)** | a secretary who passes everything to the boss but handles one kind of call herself | an object that wraps another and intercepts property access, e.g. to change one method |
| **Docker image / container** | a packed suitcase / the suitcase opened in a room | image: read-only filesystem snapshot plus start command; container: a running instance of it |
| **Multi-stage build** | build the furniture in a workshop, then move only the furniture into the room | a Dockerfile with several `FROM` stages; the final image copies only what it needs |
| **Build secret** | a key lent for one job and taken back, never left in the room | a file mounted during one `RUN` step only, never stored in an image layer |
| **Docker Compose** | the plan of which blocks, offices and corridors to open together | a YAML file describing several containers, their networks, ports and start order |
| **Load generator** | volunteers sending each other notes all day while you time the deliveries | a program that creates artificial traffic to measure a system under load |
| **Throughput (offered vs delivered)** | notes handed in per second vs notes that arrived per second | the rate of work attempted vs completed; delivered < offered means saturation |
| **Saturation / bottleneck** | the one desk where the queue keeps growing | the resource at its limit (here: API CPU and MongoDB); queues grow until requests time out |
| **Tail latency (p99)** | the slowest 1 in 100 deliveries | high percentiles that show what the unluckiest users experience |
| **Round trip (to the database)** | one walk to the records room and back | one request/response between the API and MongoDB; each costs time and CPU on both sides |
| **Update pipeline (MongoDB)** | the records clerk computes the new entry from the old one at the desk, in one go | an update given as aggregation stages, so new values are computed from the stored document atomically |
| **`$literal`** | "copy this text exactly, don't treat it as an instruction" | MongoDB operator that stops a value starting with `$` being read as a field path |
| **Lean query** | a photocopy of the record instead of the bound original | Mongoose `.lean()`: return a plain object, skip building a full document (faster) |
| **Mutation check** | removing a lock to make sure the alarm actually rings | deliberately breaking the code to confirm a test fails, proving the test checks something |
| **Chaos / outage drill** | a surprise fire drill: block the corridor and watch what happens | deliberately killing a dependency to see how the system behaves and recovers |

