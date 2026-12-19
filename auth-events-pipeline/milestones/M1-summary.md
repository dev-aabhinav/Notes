# M1 summary: Keycloak and the event simulator

Date: 2026-12-19. All data is synthetic.

## What was built and why
- **Docker Compose stack** (`docker-compose.yml`): PostgreSQL 18 for Keycloak,
  **Keycloak 26.8.3** (`start-dev`, realm import, health on port 9000, fixed
  hostname, `X-Forwarded-For` trusted), and the **simulator**. Secrets come only
  from `.env`; Compose refuses to start if one is missing (`${VAR:?}`).
- **Demo realm as code** (`deploy/keycloak/demo-realm.json`): user events and
  admin events with representation enabled, explicit event types, 7-day expiry
  for both, roles, three end-user apps, the least-privilege `pipeline-extractor`
  service account, three fake staff accounts. Secrets via `${...}` placeholders.
- **Simulator** (`simulator/`, standard library only): synthetic identities
  (RFC 2606 email domain, RFC 5737 IPs), seeded **plans** with Poisson arrivals
  and five modes (normal, spike, quiet, brute-force, admin), a threaded runner,
  a CLI and a tiny Docker image. Runs `forever` by default.
- **Events API verified** against the exact Keycloak version, in its source
  code and with **11 integration tests**. Written up as **ADR 0015**, which
  also decides how M2 will page (by time, not offset). ADR 0016 covers the
  simulator design.
- **API survey script** with its output saved in
  `bench/results/2026-12-19-m1-keycloak-api-survey/` (the evidence behind
  every number quoted in ADR 0015).

```mermaid
flowchart LR
    ENV[.env secrets] --> DC[docker compose up -d]
    DC --> KDB[(keycloak-db<br/>PostgreSQL 18)]
    DC --> KC[Keycloak 26.8.3<br/>realm import]
    DC --> SIM[simulator: seed + forever]
    SIM -->|logins, refreshes, logouts,<br/>admin changes| KC
    KC --> KDB
    IT[integration tests +<br/>API survey] -->|pipeline-extractor token| KC
```

## Problems hit and how they were solved (good interview stories)
1. **401 from the Admin API despite the right roles.** Keycloak's fix for
   CVE-2026-19688 requires Admin API tokens to carry the `kc-admin-api` client
   scope (an audience check). Built-in `admin-cli` already has it, so the
   simulator's staff calls worked while the pipeline's service account failed:
   confusing until I found the upgrade note. Fix: add the scope to
   `pipeline-extractor`, and fix `KC_HOSTNAME`, because the audience is
   derived from the hostname.
2. **Offset paging can lose events.** Keycloak orders only by time; 3 tied
   milliseconds appeared within a few minutes. Decision: page by time and fetch
   whole tied milliseconds.
3. **"HTTPS required" for fake public IPs.** Keycloak's default `sslRequired:
   external` treats documentation-range IPs as external. Set to `none` for the
   local demo.
4. **Disable/enable aren't their own admin event types.** They're `UPDATE USER`
   with `{"enabled":false}`; M3's transform must derive them.
5. **Can't fake old timestamps through Keycloak.** It stamps events itself, so
   late-event tests (M3/M8) will inject at the raw-landing stage, and say so.

## Verified results (run in this milestone)
| Check | Result |
|---|---|
| `docker compose up -d --build` | keycloak-db healthy, keycloak healthy, simulator up, 60 residents seeded |
| Scenarios via `docker compose run --rm simulator run --mode ...` | brute-force: 40 failed logins; admin: 20 changes; spike: 1 minute, 0 errors |
| `ruff check`, `ruff format --check`, `mypy` (strict, 8 files) | pass |
| `pytest` (unit) | 31 passed |
| `pytest -m integration` | 11 passed (saved in bench/results) |
| Mermaid diagrams (README + ARCHITECTURE) | 11/11 render |
| GitHub Actions on `024a359` (run 50544801619) | success |

Scenario counts above are from single runs used to check the modes work; they
are not performance measurements (those come in M8).

## Key decisions and trade-offs
| Decision | Trade-off accepted |
|---|---|
| Password grant for simulated logins (ADR 0016) | Not how real web apps log in; same LOGIN/LOGIN_ERROR events with far less code |
| Fake IPs via X-Forwarded-For | Only safe because Keycloak isn't reachable from outside |
| Keycloak brute-force protection off | Realistic attacks reach the data; not a production setting |
| `start-dev` mode | Plain HTTP, no clustering; local only |
| Page by time, not offset (ADR 0015) | One extra request per full page |
| Use Keycloak's UUID as the event key basis | Depends on Keycloak keeping IDs stable (verified by test) |
| 7-day event expiry | Backfills limited to 7 days unless replayed from raw landing |

## How to run it and its tests
```bash
cp .env.example .env           # replace every CHANGE_ME
docker compose up -d --build
docker compose logs -f simulator
docker compose run --rm simulator run --mode brute-force --minutes 1
. .venv/bin/activate && pytest && pytest -m integration
python bench/keycloak_api_survey.py
```

## 10 interview questions with model answers
1. **Why does the pipeline use a service account instead of the admin user?**
   Least privilege: it can only view events and users. A leaked secret can't
   create users or change roles, and the admin password is never in the
   pipeline's configuration.
2. **What's the difference between user events and admin events?** User events
   are things people do (login, failed login, refresh, logout). Admin events are
   changes made through the Admin API (create/update users, role mappings),
   with the actor and, if enabled, the changed object's JSON.
3. **How does the events endpoint filter by time?** `dateFrom`/`dateTo` in epoch
   milliseconds or `yyyy-MM-dd` (a whole UTC day), both inclusive.
4. **Why not offset paging?** Results are ordered by time only; same-millisecond
   events have no defined order, and events inserted during a read shift
   offsets. Either can skip or repeat rows. Time-based (keyset) paging doesn't
   depend on either.
5. **How do you handle a millisecond that spans a page boundary?** When a page is
   full, keep the rows before its last millisecond, fetch every event in that
   millisecond in one request, and continue from the next millisecond.
6. **Why can an event appear "late"?** Its timestamp is set during the request;
   it's visible only after the request's transaction commits. The overlap window
   re-reads the recent past so these are caught, and dedupe by ID prevents
   duplicates.
7. **What's a Poisson process and why use it?** A model of independent random
   arrivals at an average rate, with exponentially distributed gaps. It
   produces natural bursts and lulls, unlike a fixed timer.
8. **How do you keep a simulator deterministic but realistic?** A private random
   generator per plan with a fixed seed; planning is a pure function of the seed,
   separate from execution. Same seed, same plan.
9. **How did you make sure no real personal data is used?** Names are random
   pairs from short lists; emails use the reserved `.example` domain; IPs only
   from RFC 5737 documentation ranges, checked by a unit test.
10. **What does a healthcheck + `depends_on: service_healthy` buy you?**
    Start-up order based on readiness, not just "process started": Keycloak
    waits for Postgres to accept connections, the simulator waits for Keycloak
    to report ready.

## 5 teach-back questions for you (answer in chat)
1. Keycloak's `dateTo` is inclusive and our windows are `[start, end)`. What do we
   send as `dateTo`, and what exactly goes wrong (and what saves us) if we send
   `end` instead?
2. Walk me through time-based paging when a page of 100 ends with three events
   in the same millisecond, two of them on this page and one not yet returned.
3. Why did the simulator's admin calls work while the pipeline's service account
   got 401, even though the service account had the `view-events` role?
4. Why is the simulator split into `scenarios.py` (plan) and `runner.py`
   (execute)? Name one test that would be hard to write without the split.
5. Our realm disables Keycloak's brute-force protection and trusts
   `X-Forwarded-For`. Why is each acceptable here, and what would you do in
   production?
