# M1 summary: API skeleton, database and accounts

## What was built and why
- **Schema + migrations** (`pkg/store/migrations/00001_init.sql`, goose, embedded
  in the binary): users, sessions, channels, invite codes + redemptions,
  videos, renditions, jobs, views_daily. All tables needed through M7 exist now,
  so later milestones add queries, not structural churn.
- **`pkg/store`**: all SQL in one package, hand-written with pgx; Postgres
  errors turned into `ErrNotFound`/`ErrConflict`/...; transactions via `inTx`.
- **Accounts** (ADR 0018): signup creates user + channel in one transaction;
  argon2id passwords; random 256-bit session tokens stored as SHA-256 hashes;
  HttpOnly + SameSite=Lax (+ Secure in prod) cookie; logout revokes instantly.
- **Abuse protection**: fixed-window Redis rate limits on signup (per IP) and
  login (per IP and per email), fail-open if Redis is down; dummy hash on
  unknown email (no timing enumeration); same error for every login failure.
- **Invite codes** (ADR 0019): admin creates/lists/revokes; users redeem to get
  `can_upload`; race-safe redemption; first admin via `api make-admin`.
- **Channel API**: public channel page (+ ready videos), update own channel.
- **Probes**: `/healthz` (liveness), `/readyz` (Postgres + Redis).
- **Hardening**: strict JSON decoding (64 KiB, no unknown fields), JSON-only
  state-changing requests (CSRF layer), no internal errors in responses,
  structured request logs with request IDs, trusted-proxy client IP logic.
- **Same-origin frontend proxy** (ADR 0021): Next.js rewrites `/api/*` to Go.
- **CI**: Postgres and Redis service containers so integration tests run.

```mermaid
flowchart LR
    B[Browser] --> N[Next.js /api rewrite]
    N --> MW[middleware: RequestID, log, recover, JSON-only]
    MW --> H[handlers]
    H -->|requireUser / requireAdmin| H
    H --> AUTH[auth: argon2id, tokens]
    H --> RL[ratelimit] --> REDIS[(Redis)]
    H --> ST[pkg/store] --> PG[(Postgres)]
```

## Problems hit and how they were solved
1. **Go version bump**: goose, go-redis and x/crypto now require Go 1.26, so
   `go.mod` moved from 1.24.7 to 1.26.0 (Go downloaded the toolchain itself).
   The local golangci-lint (built with 1.25) refused to lint; built a current one.
2. **goose parsed my comment**: quoting `-- +goose Up` inside a comment made
   goose treat it as a directive ("invalid annotation"). Reworded.
3. **The rate limiter caught my own test**: the validation test made 7 signups
   from one IP and the 6th got 429. Correct behaviour; the test now raises the
   limit for itself, and a dedicated test checks the limit.
4. **Is closing the `database/sql` adapter going to close my pool?** Checked
   the pgx source before relying on it: it does not.

## Verified results (run in this milestone)
| Check | Result |
|---|---|
| `go test -race -count=1 ./...` with Postgres + Redis | 51 test cases pass (subtests included), 0 skipped |
| Concurrency: 20 simultaneous redemptions of a 5-use code | exactly 5 succeed |
| `golangci-lint run` (v2.16, Go 1.26) | 0 issues |
| Web lint, typecheck, build | pass |
| Migration Down then Up | Down leaves only `goose_db_version`; Up recreates 9 tables |
| Manual run of the real binary | migrate ×2, signup, make-admin, create + redeem invite, 415 on form post, graceful stop |
| Through Next.js proxy (:3000) | signup 201 with `sf_session` cookie; `/api/me` works |
| GitHub Actions on `d5033af` | success |

No performance numbers were measured in M1.

## Key decisions and trade-offs
| Decision | Trade-off |
|---|---|
| Hand-written SQL with pgx (ADR 0020) | Repetitive scan code; every query visible and explainable. |
| goose migrations embedded, run by `api migrate` | A deploy step to remember; no migration races. |
| Real Postgres/Redis in tests, DB per test | Tests need Docker locally; they test real behaviour. |
| Server-side sessions, hashed tokens | One DB lookup per authenticated request; instant revocation, leak-safe. |
| argon2id 19 MiB / t=2 | Weaker than 64 MiB, but fits a small VM. |
| Fixed-window limits, fail open | 2x burst at window edges; Redis outage doesn't lock users out. |
| Same-origin proxy through Next.js (ADR 0021) | One extra hop for API calls; no CORS, first-party cookies. |
| Signup reveals "email taken" | Necessary UX; rate-limited; login reveals nothing. |
| First admin via CLI only | Operator needs DB access; no privilege-escalation endpoint. |

## How to run it
```bash
cd streamforge
make up                      # Postgres, Redis, MinIO (creates .env on first run)
make migrate
make test                    # all tests, including integration tests
make api                     # :8080
# in another terminal
curl -c jar -H 'Content-Type: application/json' \
  -d '{"email":"you@example.com","password":"at least ten chars","handle":"you"}' \
  localhost:8080/api/auth/signup
go run ./api make-admin you@example.com    # needs DATABASE_URL (in .env)
curl -b jar -H 'Content-Type: application/json' -d '{"maxUses":3}' localhost:8080/api/admin/invites
```

## 10 interview questions (with model answers)

**1. How do you store passwords?**
argon2id with a random 16-byte salt per password, OWASP parameters (19 MiB,
2 passes), in PHC format so the algorithm and parameters travel with the hash.
argon2id is memory-hard, which removes most of a GPU's advantage. Comparison
is constant-time.

**2. Walk me through what happens on login.**
Rate-limit by IP and by email in Redis. Look up the user by lower-cased email;
if missing, run a dummy argon2id verification so timing matches, and return the
same 401 as a wrong password. If the password verifies, generate 32 random
bytes, store SHA-256(token) in `sessions` with an expiry, and set the token in
an HttpOnly, SameSite=Lax, Secure cookie.

**3. Why store a hash of the session token instead of the token?**
If the database or a backup leaks, an attacker gets hashes, which cannot be
turned back into cookie values, so no session hijacking. SHA-256 is enough
(not argon2) because the token is 256 random bits: there is nothing to guess.

**4. Why sessions instead of JWTs?**
Revocation: deleting the row logs a session out immediately, including "log
out everywhere". A JWT stays valid until expiry unless you keep a blocklist,
which is a server-side lookup again. And the cookie is HttpOnly, while JWTs
are often kept in localStorage where XSS can read them.

**5. How do you protect against CSRF?**
Two layers. Cookies are SameSite=Lax, so browsers don't attach them to
cross-site POSTs. And state-changing endpoints require `Content-Type:
application/json`: an HTML form can't send that, and a cross-site fetch with
JSON needs a CORS preflight that my API never approves (it has no CORS at all,
since the frontend proxies `/api` same-origin).

**6. Two users redeem the last slot of an invite code at the same time. What happens?**
Redemption is one transaction starting with `UPDATE invite_codes SET uses =
uses + 1 WHERE code = $1 AND uses < max_uses AND ...`. The UPDATE row-locks
the code; the second transaction waits, then Postgres re-evaluates the WHERE
on the committed row, finds no slot, updates 0 rows, and we return "invalid".
A CHECK constraint is a second guard. A test fires 20 concurrent redemptions
at a 5-use code and exactly 5 succeed.

**7. How do you detect "email already taken" safely?**
I don't check-then-insert, because two concurrent signups could both pass the
check. I insert and catch Postgres error 23505 on the `users_email_key`
constraint, which is atomic. The constraint name tells me whether the email or
the handle clashed.

**8. How does rate limiting work and what are its weaknesses?**
Fixed window in Redis: `INCR` the key for (action, client), and `EXPIRE NX` it
on the first hit, both in one MULTI/EXEC pipeline. Weakness: up to 2x the limit
in a burst across a window boundary; a sliding window or token bucket fixes
that at more cost. Behind proxies I take the client IP from X-Forwarded-For
counting trusted hops from the right, because the leftmost entries can be
forged. If Redis is down I fail open, a deliberate choice for a demo.

**9. What's the difference between your /healthz and /readyz?**
Liveness checks only that the process serves HTTP; if it fails, the platform
restarts the container. Readiness pings Postgres and Redis; if it fails, the
load balancer stops routing to the instance but doesn't restart it. Putting the
DB check in liveness would make a short DB blip restart every container.

**10. How do you test database code?**
Against real Postgres: each test creates a fresh database with a random name,
runs the embedded migrations, and drops it in `t.Cleanup`. That tests the
behaviour that actually matters (constraints, unique violations, row locks)
rather than a mock's idea of Postgres. HTTP tests run a real server with a
cookie-jar client against the same setup. CI provides Postgres and Redis as
service containers.

## 5 teach-back questions for you (answer in chat)
1. In `RedeemInvite`, why does the `UPDATE invite_codes ... uses < max_uses`
   come *before* the `INSERT INTO invite_redemptions`? What goes wrong if you
   swap them or do a SELECT check first?
2. What exactly does `BurnPasswordTime` protect against, and what would an
   attacker learn without it?
3. Why does `clientIP` take entries from the *right* of `X-Forwarded-For`, and
   what is `TRUSTED_PROXY_HOPS` for?
4. Why is the database check in `/readyz` and not in `/healthz`?
5. Explain why `run()` in `api/main.go` returns errors instead of calling
   `os.Exit` itself, and why `errCh` is a buffered channel.
