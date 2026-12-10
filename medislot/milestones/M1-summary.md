# M1 summary: database, authentication and roles

## 1. What was built and why
- **Schema (5 SQL migrations):** users, clinics, clinic_admins, doctors,
  weekly_schedules, schedule_exceptions, slots, slot_holds, appointments,
  waitlist_entries, idempotency_keys. All the tables M2–M4 need exist now, so
  later milestones add behaviour, not tables.
- **Integrity in the database:** partial unique index *one booked appointment
  per slot*, *one unreleased hold per slot*, *one live waitlist offer per slot*;
  exclusion constraints for *no overlapping slots* and *no overlapping weekly
  blocks*; CHECKs for roles, statuses, money, lower-case email.
- **Migration runner:** ~40 lines, advisory lock, one transaction per file,
  `schema_migrations` record. `npm run db:migrate`.
- **Kysely** typed query builder on the existing pool.
- **Seed:** 3 fictional clinics, 3 admins, 8 doctors with schedules, 3
  patients; password `demo-password`; refuses production unless `ALLOW_SEED=true`.
- **Auth:** scrypt password hashing (Node built-in), Redis sessions in an
  HttpOnly/SameSite=Lax cookie, signup (patients only), login (timing-safe,
  generic error, session rotation), logout (instant revocation), `/me`.
- **RBAC:** `requireAuth`, `requireRole(...)`; doctor and admin endpoints scoped
  to the logged-in user; user and role re-read from Postgres every request.
- **Errors:** `HttpError` + one JSON error shape; bad JSON now 400 (M0 gap fixed).
- **Docs:** ADR 0012 (scrypt), ADR 0013 (schema conventions), ARCHITECTURE
  schema + auth sequence diagram, API.md.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> available: generated (M2)
    available --> held: hold (M3, 5 min)
    held --> available: expires / released
    held --> booked: confirm
    booked --> available: cancel
    available --> blocked: leave / holiday
    blocked --> available: leave removed
```
*(Slot states the schema supports; transitions are implemented in M2–M4.)*

## 2. Verified results (run during M1)
| Check | Result |
|---|---|
| lint / format / typecheck | pass |
| `npm test` locally | 11 files, 67 tests pass (run twice, same result) |
| Migrations on empty DB, then re-run | applied 5 files, then "up to date" |
| 20 simultaneous INSERTs of a booked appointment for one slot | exactly 1 succeeded, 1 row (correctness test, no timing claimed) |
| 3 simultaneous signups, same email | one 201, two 409 |
| Manual: admin login → `/api/admin/clinic` 200, `/api/doctor/profile` 403 | as expected |
| GitHub Actions, commit `4cdb907` | success |

Performance numbers: **Not measured yet.**

## 3. Key decisions and trade-offs
| Decision | Trade-off accepted |
|---|---|
| Constraints are the source of truth for integrity | Business rules partly live in SQL; app must translate error codes (23505 → 409) |
| UUID keys | Bigger indexes than bigint |
| Local `time` for weekly schedules + clinic timezone | Conversion logic needed in M2; blocks can't cross midnight |
| Hold expiry in Postgres, not only Redis | Index can't express "not expired": hold logic must release stale holds first (M3) |
| scrypt N=2^15 (below OWASP's 2^17) | Faster to crack than 2^17, chosen for 512 MB RAM; params stored per hash so it can be raised |
| Redis sessions, user reloaded from DB each request | One extra PK lookup per request; Redis loss logs everyone out |
| Hand-written DB types | Can drift from SQL; integration tests are the guard |
| Hand-written migration runner | No down-migrations: fix forward with a new file |
| Test files run one at a time on a shared test DB | ~15 s test run instead of parallel |

## 4. How to run
```bash
docker compose up -d --wait
npm run db:migrate && npm run db:seed
npm run dev:api
curl -c cj -H 'content-type: application/json' \
  -d '{"email":"admin.lotus@example.com","password":"demo-password"}' localhost:4000/api/auth/login
curl -b cj localhost:4000/api/admin/clinic
```

## 5. How to run tests
`npm test` (Postgres + Redis up). API tests create and migrate `medislot_test` automatically.

## 6. Ten interview questions with model answers
1. **How does your schema guarantee no double booking, even if the code is buggy?**
   A partial unique index: `UNIQUE (slot_id) WHERE status = 'booked'` on
   appointments. The database rejects a second booked row for the same slot with
   a unique violation, whatever the application does. Cancelled rows are
   excluded, so a slot can be rebooked. I tested 20 simultaneous inserts: exactly one succeeds.
2. **Why a partial index rather than a plain UNIQUE on slot_id?**
   A plain one would block rebooking after cancellation, because the cancelled
   row would still hold the slot. The partial index only constrains active bookings.
3. **What is an exclusion constraint and where do you use one?**
   It generalises UNIQUE from "no equal values" to "no conflicting values" using
   an operator. `EXCLUDE USING gist (doctor_id WITH =, tstzrange(starts_at, ends_at) WITH &&)`
   means no two slots for the same doctor may overlap. Needs `btree_gist` to mix `=` with `&&`.
4. **Why store weekly schedules as local time but appointments as UTC?**
   A schedule is a recurring human rule ("9 am every Monday" in the clinic's
   zone) that must stay 9 am across DST changes. An appointment is a specific
   instant, so UTC `timestamptz` avoids ambiguity. Slot generation converts rules to instants per date.
5. **How do you store passwords?**
   scrypt from Node's crypto: random 16-byte salt, memory-hard parameters stored
   with the hash, constant-time comparison. Login runs a dummy hash for unknown
   emails and returns one generic error, so neither timing nor message reveals
   which emails exist.
6. **Why sessions instead of JWT?**
   I need instant revocation (logout, role change, removing a doctor). A session
   is a random token mapped to a user id in Redis; deleting the key ends it. With
   JWTs I'd need a blocklist, which is a session store anyway. The cookie is
   HttpOnly so XSS can't read it.
7. **How do you protect against CSRF and session fixation?**
   SameSite=Lax means the cookie isn't sent on cross-site POSTs, and the API only
   accepts JSON. On every login I destroy any existing session and issue a new
   random token, so a planted token is useless.
8. **How does signup avoid a race on duplicate emails?**
   No "check then insert". I insert directly and let the UNIQUE constraint
   decide, mapping error 23505 to 409. Three parallel signups → one account. Same
   principle as booking: the database arbitrates races.
9. **How does your migration runner stay safe with concurrent deploys?**
   It takes a Postgres advisory lock, so a second runner waits. Each file runs in
   a transaction together with its `schema_migrations` insert, so a file is
   fully applied and recorded or not at all. Postgres supports transactional DDL.
10. **Why is money an integer?**
    Floating point can't represent most decimal fractions exactly, so sums drift.
    Storing paise as integers makes all arithmetic exact; formatting to rupees happens in the UI.

## 7. Five teach-back questions (answer these in chat)
1. A patient cancels their appointment. Using the index definition, explain why
   another patient can now book that slot, and why two patients still can't both
   hold a *booked* row.
2. Walk through what happens, step by step, when someone logs in with an email
   that doesn't exist. Why do we still run scrypt?
3. Why does `loadUser` read the user from Postgres on every request instead of
   storing the role in the Redis session? What would break if it didn't?
4. The `slot_holds` unique index says `WHERE released_at IS NULL`, not "where
   not expired". Why can't the index check expiry, and what does that mean for the M3 hold code?
5. Why does the migration runner insert into `schema_migrations` inside the same
   transaction as the migration SQL? What could go wrong if it were a separate step?

*(The M0 teach-back questions are still open too, whenever you want to answer them.)*
