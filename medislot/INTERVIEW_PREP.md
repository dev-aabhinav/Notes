# MediSlot: interview preparation (private)

Everything here is true and checkable. Numbers come from `bench/results/` in
the public MediSlot repo (each record has date, command, machine, raw output);
stories come from the milestone summaries in this folder. **Never claim more
than this page says.** All load numbers are load-test traffic on one 4-vCPU
cloud container (load generator and system on the same machine). There are no
real patients, doctors or bookings. The live demo is **not deployed yet**
(ready; needs the free accounts): until it is, say "deployable on free plans with
CI/CD", not "running in production".

How to use it:
1. Learn the pitches (section 2) until you can say them without notes.
2. Draw the whiteboard (section 4) from memory once a week.
3. Know the numbers (section 6) and which record each comes from.
4. Practise the demo script (section 3) on the real app.
5. Work through the 50 questions (section 8); for depth, each milestone summary has 10 more.
6. Answer the 5 teach-back questions at the end of each milestone summary (none answered yet).

---

## 1. Why I built MediSlot
Booking systems look simple and fail in one specific way: two people get the
same thing. Doctor appointments make it concrete (one chair, one time), and
the rush for a popular doctor's next slot is the same problem as Tatkal train
tickets or a movie premiere. I wanted a project where the hard part is
correctness under concurrency, where I could **prove** the guarantee with
tests and a live demo (the Concurrency Lab), and where every performance
claim comes from a measurement I can show.

## 2. Pitches

**30 seconds.** "MediSlot is a doctor appointment booking platform built around
one rule: two patients must never get the same slot, even when hundreds try at
once. Postgres enforces it with partial unique indexes and transactions; on top
I implemented four locking strategies, pessimistic, optimistic, constraint-based
and serializable, and benchmarked them. It has holds with a five-minute
countdown, idempotency keys, atomic rescheduling, a waitlist, BullMQ background
jobs, Redis caching, and a Concurrency Lab page that fires 500 simultaneous
bookings at one slot and shows exactly one winner."

**2 minutes.** Add, in this order:
- *Booking lifecycle:* hold (5 min, by database clock) → confirm → booked;
  cancel releases and offers the slot to the waitlist; reschedule claims the
  new slot and releases the old one in one transaction, locking in id order.
- *Defence in depth:* the strategy decides the winner fast; the unique
  index is the last line that makes a bug unable to double-book; retries are safe because
  of idempotency keys stored in Postgres.
- *Measured:* 500 simultaneous holds over HTTP, exactly one winner in 12 of 12 k6 storms;
  at the database level, median 76 ms for optimistic vs 424 ms for pessimistic at 500 concurrent.
- *Load testing:* k6 found two bottlenecks in order: one Node process on one
  core (fixed with cluster mode), then Postgres busy with doctor search (5-second
  cache). Search median at 2,000 req/s went from 1.16 s to 1.8 ms; hold p95 under mixed load from 3.89 s to 56.5 ms.
- *Ops:* free-plan deployment designed around measured limits (Upstash's Redis
  command quota), CI deploys only after every check, runbook and nightly demo reset.

**10 minutes.** Walk the whiteboard (section 4) left to right, then:
1. The rule and why Postgres owns it (2 min): slots as rows, partial unique indexes, `now()` for time.
2. The four strategies and the benchmark (2 min): who waits, who fails fast, why optimistic is the default (ADR 0015).
3. Idempotency and reschedule (1 min).
4. Jobs and failure (1.5 min): at-least-once, idempotent handlers, safety-net sweeps, SIGKILL test.
5. Caching without risk (1 min): "cache reads, never decisions"; version-key invalidation; TTL-only search cache.
6. k6 story (1.5 min): bottleneck 1, wrong first guess (pool), the fix, bottleneck 2 with pg_stat_statements.
7. Deployment trade-offs (1 min): worker in the API container, Neon direct connection, Redis budget.

## 3. Two-minute live demo script
(Local `npm run dev:*` or the deployed URL once live. Log in as `asha.patel@example.com` / `demo-password`.)
1. **0:00** Home: point at the banner. "Fake data, demo only."
2. **0:10** Find a doctor → Dr Meera Iyer → a day → click a slot. "This is a hold: the
   slot is mine for five minutes by the database clock; the countdown is just a display."
3. **0:30** Second browser (rahul.mehta@) on the same page: the slot is greyed out. "Held slots are taken for everyone."
4. **0:45** Confirm → My appointments → Booked. Mention idempotency: "if this click
   were retried after a timeout, the same key replays the first answer."
5. **1:00** Concurrency Lab: pick a free slot, 500 requests, "Compare all four" → Fire.
   "500 patients, the same chair, the same instant. Watch: one success per strategy, everything else refused."
6. **1:30** Results table: "Pessimistic queues, so it's slowest; optimistic
   and constraint fail fast. And this line comes from a database count after the run, not from the app's own counters: zero double bookings."
7. **1:50** "The same storm over real HTTP with k6 gave exactly one winner in 12 of 12 runs; the records are in the repo."

## 4. Whiteboard
```
Browser ──/api──▶ API (Express, N processes)
                   │  hold/confirm/cancel/reschedule → Postgres transaction
                   │     strategy decides → unique index guarantees
                   │  reads → Redis cache (versioned keys, TTL) → Postgres on miss
                   │  sessions, rate limits → Redis
                   └─ enqueue after commit → Redis/BullMQ ──▶ Worker
                                                            expire hold, reminders,
                                                            waitlist offers, slot generation
Postgres: users, clinics, doctors, weekly_schedules, schedule_exceptions,
          slots(version), slot_holds(expires_at), appointments, waitlist_entries,
          idempotency_keys
```
Draw the two partial unique indexes: one live hold per slot, one booked appointment per slot.

## 5. Booking-system design explanation (say it like this)
"A slot is a row, generated ahead of time from the doctor's weekly hours in the
clinic's timezone and stored in UTC. Holding a slot is a write in a transaction:
the default optimistic strategy reads the slot's version and updates it only if
the version hasn't changed, so of N simultaneous attempts exactly one update
matches; the others get a clean 409 without waiting on locks. Underneath, a partial
unique index allows only one unreleased, unexpired hold per slot, and another allows only one
booked appointment, so even a buggy strategy can't double-book. Expiry is a
comparison with the database's `now()`, so a late cleanup job can't keep a
slot hostage. Confirm turns the hold into an appointment in one transaction.
Every write takes an idempotency key, so retries replay the first answer. Jobs
and caches are helpers; none of them is needed for correctness."

### Comparisons
- **BookMyShow (movie seats):** closest match. Seats are locked for a few minutes during
  payment, like my hold. Many such systems keep the lock in Redis for speed;
  I kept holds in Postgres so the hold and the booking are protected by the same
  transaction and constraints, accepting lower write throughput (measured fine for this scale).
  Adjacent-seat selection is a harder variant I don't have (one chair per slot).
- **IRCTC (train tickets, Tatkal):** a massive rush at one release time, queueing at
  the front, and waitlist/RAC when full. My waitlist with time-limited offers is the
  same idea on a small scale; my rate limits and fast 409s are the "don't let
  the rush melt the database" part. Not comparable on scale: I measured one machine.
- **Calendly (personal scheduling):** availability computed from calendars,
  low contention (one host), books on submit, no hold. The real risk there is double
  booking against external calendars. I pre-generate slots as rows so a unique index can protect each one.
- **Airlines** (if asked): overbook on purpose because no-shows are predictable and
  resolve at the gate. A clinic chair can't be overbooked, so MediSlot never does.

## 6. Numbers (and where they come from)
| Claim | Number | Record |
| --- | --- | --- |
| HTTP storms (k6), 100 or 500 patients, 4 strategies | 12/12 runs: exactly 1 winner, 0 unexpected responses, 0 slots taken twice | `2026-12-10-k6-load-tests.md` |
| DB-level storms | 40/40: 1 winner, 0 double bookings | `2026-12-10-booking-strategies.md` |
| DB-level median wall, N = 500 | optimistic 76.1 ms, serializable 78.0 ms, constraint 142.4 ms, pessimistic 423.6 ms | same |
| HTTP hold latency, N = 500 (med / p95) | pessimistic 1.49 / 1.54 s; optimistic 603 / 891 ms; constraint 733 / 892 ms; serializable 729 / 811 ms | k6 record |
| Availability cache off → on | 1,414 → 4,262 req/s; p50 21.7 → 6.8 ms; hit rate 99.9% read-only, 94.9% with 20 writes/s | `2026-12-10-availability-cache.md` |
| Browsing, 2,000 req/s, search median | 1.16 s → 1.8 ms (cluster + search cache) | k6 record |
| Browsing capacity after | ~3,000 req/s (2,969) at search p95 41.1 ms | k6 record |
| Mixed (1,200 views/s + 30 bookings/s) | hold p95 3.89 s → 56.5 ms; confirm p95 4.63 s → 63.3 ms; Postgres CPU 143 → 58 (100 = one core) | k6 record |
| Doctor search share of DB time (mixed, before) | 47% (pg_stat_statements) | k6 record |
| Idle worker Redis traffic | ~9.1 → ~1.2 commands/s | `2026-12-10-redis-idle-worker-commands.md` |
| Tests | 260 Vitest + 12 Playwright, all in CI | CI |
| Not measured | anything on the deployed site; more than one machine | — |

## 7. Stories (practise out loud, ~2 min each)
1. **The bottleneck I guessed wrong.** At 2,000 req/s, queries waited for pool
   connections, so the pool looked guilty. Tripling it made the median worse.
   The process was at one full core; JavaScript runs on one thread. Cluster mode
   fixed it. Lesson: measure the resource, not the symptom.
2. **The second bottleneck.** With bookings mixed in, writes took ~4 s.
   pg_stat_statements showed doctor search was 47% of Postgres time. A 5-second
   TTL cache, with no invalidation on purpose, because search only displays and
   the hold re-checks. Hold p95 3.89 s → 56.5 ms.
3. **The k6 401s.** Half a storm failed with 401: k6's shared cookie jar sent
   one patient's cookie with the next patient's login, and the API (correctly) rotated the session. One jar per login fixed it.
4. **Lock and read in separate statements** (M3): under READ COMMITTED, a
   statement sees a snapshot from its start; locking and reading in one statement
   can read stale data after waiting. Lock first, then read.
5. **The free tier shaped the design** (M8): no free workers → worker in the API
   container with a shutdown hook; Upstash's quota → measured BullMQ idle traffic and cut it from ~9.1 to ~1.2 commands/s.

## 8. Fifty likely questions with answers

**Core rule and data model**
1. *How do you guarantee no double booking?* Postgres: partial unique indexes
   (one live hold per slot, one booked appointment per slot) plus transactions.
   The locking strategy picks the winner quickly; the index makes a mistake impossible.
2. *Why not check in the application first?* Check-then-insert races: two
   requests both see "free" and both insert. Only the database sees both at once.
3. *Why are slots rows instead of computed on the fly?* A row is something a unique
   index and a lock can protect. Computed availability has nothing to lock.
4. *What's a partial unique index?* A unique index with a WHERE clause, e.g.
   unique slot_id among appointments where status = 'booked'. Cancelled rows don't count, so the slot can be rebooked.
5. *How are timezones handled?* Instants stored as UTC timestamptz; weekly hours are
   clinic-local wall-clock times converted in SQL with AT TIME ZONE, so DST is right; displayed in the viewer's zone.
6. *Why use the database clock?* App servers' clocks drift; one clock (Postgres `now()`) means expiry is consistent everywhere.

**Concurrency strategies**
7. *Explain pessimistic locking.* `SELECT … FOR UPDATE` locks the row; others wait, then see it's taken. Simple and correct, but everyone queues: slowest at N = 500 (423.6 ms DB-level median).
8. *Explain optimistic locking.* Read the version, `UPDATE … WHERE version = read`; zero rows updated = someone else won. No waiting. Default.
9. *Constraint strategy?* Just insert the hold and let the unique index reject duplicates (catch 23505 → 409). Simple; failures cost an index check and a rollback.
10. *Serializable?* Postgres detects conflicting transactions and aborts one (40001); you retry. Correct by construction, but you need retry logic and aborts grow with contention.
11. *Why optimistic as default?* Fastest at high contention in my benchmark (76.1 ms median at 500 DB-level), no lock waits, and simple to reason about; the index still backs it.
12. *When would you pick pessimistic?* Low contention with complex multi-row read-modify-write where retries are expensive.
13. *How did you avoid deadlocks in reschedule?* Lock both slots in a fixed order (by id), so two swaps can't wait on each other in a cycle.
14. *READ COMMITTED gotcha you hit?* Locking and reading in one statement can return the pre-wait snapshot; I lock, then read in a second statement.
15. *How did you test concurrency?* Tests fire N parallel claims at one slot per strategy and assert exactly one success and zero double bookings by counting in the database; k6 does the same over HTTP.

**Holds, idempotency, lifecycle**
16. *Why a hold at all?* Gives the patient time to confirm without someone else taking the slot; mirrors a seat lock.
17. *What if the expiry job doesn't run?* Nothing breaks: every query treats `expires_at <= now()` as released. The job only tidies.
18. *How does idempotency work?* Client sends `Idempotency-Key` per action; the server stores (user, key, request hash, response). A repeat replays the response; a different body with the same key is 422; a repeat while the first is running is 409.
19. *Why store keys in Postgres, not Redis?* The key and the booking must commit together; if Redis lost the key, a retry could book twice.
20. *How is rescheduling atomic?* One transaction: claim the new slot, release the old, move the appointment. Any failure rolls back and the original stays.
21. *How does the waitlist avoid two acceptors?* The offer is a hold on the slot, so the same unique index applies; offers expire and promote the next patient.

**Background jobs**
22. *Why BullMQ?* Redis is already there; delayed jobs, retries with backoff, stalled-job recovery and schedulers out of the box (ADR 0005/0016).
23. *What happens if a worker dies mid-job?* Its lock expires, BullMQ marks the job stalled and another worker re-runs it. Tested with SIGKILL: the reminder was still sent exactly once.
24. *How do you avoid duplicate reminders with at-least-once delivery?* Handlers re-read state and check a "notification already sent" record before sending.
25. *Why do jobs carry only ids?* State may change before the job runs; the handler reads the current truth.
26. *What if Redis is down when you enqueue?* The booking is committed and stays; the enqueue error is logged; the minute sweep and hourly reminder scheduler re-create lost work.
27. *Graceful shutdown?* Stop taking jobs, wait for in-progress ones (`worker.close()`), then close connections; safety timeout.

**Caching and rate limiting**
28. *What do you cache?* Availability calendars (TTL 30 s, versioned keys) and doctor search (TTL 5 s, no invalidation). Never decisions.
29. *How is the calendar cache invalidated?* Each doctor has a version counter in Redis; any change INCRs it, so all that doctor's keys change name at once; old ones expire.
30. *Why is a stale cache safe?* The hold always goes to Postgres; worst case a "free" slot returns 409.
31. *What did caching buy?* 1,414 → 4,262 req/s on availability reads; 94.9% hit rate with writes.
32. *How do rate limits work?* Sliding window in Redis via a Lua script; per IP and email for login, per patient for booking writes.
33. *Fail open or closed?* Open: a Redis outage shouldn't lock every patient out; trade-off is no brute-force protection during it (a bank would fail closed).

**Load testing and performance**
34. *How did you load test?* k6 with arrival-rate scenarios (requests per second regardless of latency): one-slot storms, browsing, mixed.
35. *Why arrival rate, not VUs?* A closed VU model slows down when the server slows, hiding the problem.
36. *First bottleneck?* One Node process at one full core; evidence: CPU samples, pool wait times, a bigger pool made it worse, CPU profile with no single hotspot.
37. *Fix?* node:cluster with WEB_CONCURRENCY processes; moved the one in-memory lock (Lab) to a Postgres advisory lock.
38. *Second bottleneck?* Postgres CPU; pg_stat_statements: doctor search 47% of DB time. Fixed with a 5 s TTL cache.
39. *Results?* Search median 1.16 s → 1.8 ms at 2,000 req/s; ~3,000 req/s at p95 41 ms; hold p95 3.89 s → 56.5 ms under mixed load.
40. *Limits of those numbers?* One machine, k6 sharing it; relative before/after, not production capacity.

**System design and scaling**
41. *How would you scale to many cities?* Stateless API horizontally; read replicas for search/calendars (decisions still on the primary); shard by clinic since every booking touches one clinic.
42. *Why shard by clinic?* All rows of a booking transaction share the clinic, so no cross-shard transactions.
43. *Read replicas and consistency?* Replicas lag; fine for display (like the cache), never for the claim.
44. *Postgres failover?* Managed standby; with async replication the last moments can be lost, so run the double-booking check after; idempotency makes client retries safe.
45. *Single points of failure?* The Postgres primary and Redis (sessions). Next steps: managed HA, sessions in Postgres if Redis becomes the weak point.

**Frontend, security, deployment**
46. *Sessions or JWT?* Server-side sessions in Redis with an HttpOnly, Secure, SameSite=Lax cookie: instant logout/revocation, nothing secret in the browser (ADR 0006).
47. *How does the Lab stay honest?* Runs the real strategy functions in the API, streams progress, and the verdict is a database count after the run.
48. *How is it deployed?* Vercel for the React app with `/api` rewritten to one Render service running API + worker, Neon Postgres, Upstash Redis; CI migrates, deploys, waits for the new commit, deploys the frontend and smoke-tests. Free plans; not live yet.
49. *Why run the worker inside the API container?* Render's free plan has no background workers; one worker in the primary process, shut down via a hook so it finishes its job.
50. *What would you do next?* Payments with the hold as the payment window, external calendar sync, observability (metrics on 409 rate and job lag), paid always-on hosting with a separate worker.

## 9. Resume bullets (only verified work and measured results)
- Built MediSlot, a doctor-appointment booking platform (TypeScript, Express, PostgreSQL, Redis, BullMQ, React) that guarantees zero double bookings with database constraints; **exactly one winner in 12/12 k6 storms of up to 500 simultaneous HTTP booking requests** across four locking strategies.
- Benchmarked pessimistic, optimistic, constraint-based and serializable booking strategies (40/40 storms correct; **optimistic 76 ms vs pessimistic 424 ms median at 500 concurrent**) and chose the default through an ADR.
- Load-tested with k6 and fixed two bottlenecks in order (single-core Node process, then doctor search at 47% of Postgres time): **search median at 2,000 req/s 1.16 s → 1.8 ms; booking hold p95 under mixed load 3.89 s → 56.5 ms**.
- (Alternative) Added a versioned Redis availability cache with correct invalidation: **1,414 → 4,262 req/s, 94.9% hit rate with concurrent writes**.
- (Alternative) Designed a $0 deployment (Vercel, Render, Neon, Upstash) with CI-gated continuous deployment, smoke tests and a runbook; cut idle BullMQ Redis traffic from ~9.1 to ~1.2 commands/s (measured) to fit the free quota. *Say "deployable"; say "deployed" only after it is live.*

## 10. Roadmap for the next two weeks
| Day | Do |
| --- | --- |
| 1–2 | Pitches (30 s, 2 min) out loud; whiteboard from memory |
| 3–4 | M3 summary + CONCURRENCY.md: explain all four strategies without notes; run the Lab |
| 5 | M1/M2: schema, indexes, timezones; draw the ER diagram |
| 6 | M4: jobs, failure, SIGKILL test story |
| 7 | M5 + M7: cache, rate limits, the two bottleneck stories with numbers |
| 8 | SYSTEM_DESIGN.md: failure table and sharding answer |
| 9 | M8: deployment; ideally deploy it for real and update this page |
| 10 | Questions 1–25 timed (≤ 1 min each) |
| 11 | Questions 26–50 timed |
| 12 | Two-minute demo, recorded, watch it back |
| 13 | Answer all 5 teach-back questions of every milestone in chat for review |
| 14 | Mock interview: 10-minute explanation + 10 random questions |
