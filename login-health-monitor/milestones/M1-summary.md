# M1 summary: the monitored system

Date: 2026-12-23

## What was built
- **Keycloak 26.8.4** with its own PostgreSQL 18 and a demo realm.
- **A simulator** with 200 fake users, real login flows, and a daily and weekly pattern.
- **A collector** that turns events into 5-minute counts.
- **An end-to-end test** that kills the collector during traffic and compares totals.

Everything starts with `docker compose up -d --build --wait`.

```mermaid
flowchart LR
    S["Simulator<br/>200 fake users"] -->|"logins, refreshes, edits"| K["Keycloak"]
    K --> KD[("Keycloak database")]
    C["Collector<br/>every 30 s"] -->|"what is new?"| K
    C -->|"5-minute counts"| E[("Events database")]
    R["reconcile.sh"] -.->|"compare totals"| KD
    R -.-> E
```

## Key decisions
| Decision | What we gain | What we give up |
|---|---|---|
| Overlap + event IDs + one transaction | Exact counts through crashes | An extra table |
| Store hashes, not IPs or typed names | Privacy | Cannot look up an address later |
| Real browser login flow | Tests what users feel | More code than a password request |
| Open-loop traffic | Slowdowns stay visible | A limit on parallel visits is needed |
| Two databases | Our queries cannot slow logins | One more container |

## What was tested
| Test | Result |
|---|---|
| 44 Python tests, 6 of them on a real PostgreSQL | pass |
| Kill the collector for 10 s during traffic | totals match exactly |
| Stop the events database for 20 s, then restart Keycloak | totals match exactly |
| Change one count on purpose | the check reports the difference |

These prove correctness. They are not performance results, and nothing has been measured for the results table yet.

## How to run it
```bash
cp .env.example .env
```
```bash
docker compose up -d --build --wait
```
```bash
./scripts/smoke_test.sh
```

## Known limits
- The traffic pattern is invented.
- An event saved more than 2 minutes late would be missed.
- Creating 200 users at first start makes a burst of admin events. M4 must not learn that as normal.
- Nothing alerts yet if the collector stops (M2 and M3).

## 10 interview questions

**1. How do you make sure no event is counted twice?**
Every event has an ID. I insert IDs with `ON CONFLICT DO NOTHING RETURNING`, and only the returned ones are counted. IDs, counts and position are saved in one transaction.

**2. How do you make sure none is missed?**
Each read starts 2 minutes before the last position, so events saved slightly late are still seen. The position moves only when the counts are saved. An event more than 2 minutes late would be missed; that is a known limit.

**3. What happens if the collector crashes in the middle of saving?**
PostgreSQL undoes the unfinished transaction. On restart the old position is still there, so the same range is read again.

**4. How did you test that?**
I kill the container during traffic, restart it, and compare its totals with Keycloak's own database, an independent source. I also changed a count on purpose, to prove the check can fail.

**5. Why hash IP addresses, and why with a key?**
I need to know whether two events share an address, not which address it is. Without a key, someone could hash all 4.3 billion IPv4 addresses and look mine up.

**6. Why not read Keycloak's database directly in the collector?**
Its tables are private and may change in any upgrade, and my queries would load the database that logins depend on. The API is the supported way. The test script does read them, because there I want an independent check.

**7. What is an open-loop load generator?**
Users arrive on schedule whatever the server does. In a closed loop each waits for the previous answer, so a slow server receives less traffic and looks better than it is.

**8. Why Poisson arrivals?**
Independent people arrive at random, so some minutes are empty and some busy. Smooth traffic would make false alarms look rarer than they are.

**9. Why does the authorization code flow have two steps?**
The redirect passes through the browser, where it can leak. A code is short-lived and, with PKCE, useless without the secret kept by the app.

**10. What permissions does the collector have?**
Only `view-events` in one realm. If its secret leaked, the thief could read events but not change users or settings.

## Teach-back questions for you
1. The collector reads up to 12:00:00 and saves. An event stamped 11:59:59 is stored at 12:00:03. Is it counted? Walk through the next round.
2. Suppose we saved the position first and the counts second, in two transactions. Describe a crash that loses data.
3. Using the hostel, explain the difference between "started" and "healthy", and what went wrong with our first health check.
4. Keycloak becomes ten times slower. What happens to the number of logins per minute in our simulator, and what would happen in a closed loop?
5. Someone suggests deleting `seen_events`, because "the position already tells us where we stopped". What breaks?
