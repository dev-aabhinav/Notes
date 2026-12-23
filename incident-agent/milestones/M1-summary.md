# M1 summary: the watched system

Date: 2026-12-23

## What was built
- **The patient:** Keycloak with its own PostgreSQL, and a proxy between them that can be damaged later.
- **Normal life:** a simulator with fifty synthetic people who log in, sometimes mistype, and log out.
- **The monitors:** Prometheus (numbers), Loki and Alloy (logs), cAdvisor (containers) and Alertmanager with five alerts.
- **Checks:** tests for the alert rules, for the simulator, for settings that must match, and for the running system.

Everything starts with `docker compose up`. The agent does not exist yet.

```mermaid
flowchart LR
    SIM["Simulator"] --> KC["Keycloak"]
    KC --> TP["Proxy"] --> DB[("Database")]
    PROM["Prometheus"] --> KC
    PROM --> EXP["postgres-exporter"] --> DB
    PROM --> CAD["cAdvisor"]
    KC --> AL["Alloy"] --> LOKI["Loki"]
    DB --> AL
    PROM --> AM["Alertmanager"]
```

## Key decisions
| Decision | What we gain | What we give up |
|---|---|---|
| Hide the test equipment from the agent (ADR 0019) | An honest evaluation | The simulator's logs are only in `docker compose logs` |
| Alert on symptoms (ADR 0020) | The cause is left for the agent to find | One fault can set off several alerts |
| Exporter connects directly, Keycloak through the proxy | "Network" and "database" can be told apart | One more path to remember |
| Visits never wait for each other (ADR 0022) | An outage shows its true size | Slightly harder code |
| Keycloak logs as JSON | One entry per error, not fifty | Harder for people to read |
| Keycloak's own brute-force lock is off | An attack stays visible | Must be on in real life |

## What we learned by testing
- **"Healthy" is not "working".** cAdvisor reported healthy and measured no containers.
- **A wrong password returns 400**, not 401.
- **Keycloak's health check counts as a request.** Its 503s would have looked like user errors.
- **An old default caused a warning at every login** and would have buried real evidence.
- **Histogram buckets are not round numbers.** One of my own tests looked for a bucket at exactly 1.0 s and failed. The nearest ones are 0.984 and 1.074.
- **With the database stopped,** logins fail with 500 and are also slow, so two alerts fire and arrive as one group. The word "database" is in neither.

## Normal traffic, measured
Ten minutes at two visits per second, 61 values each. The raw data is in the project repo: `eval/results/2026-12-23T205946Z-baseline.json`.

| Signal | Lowest | Median | Highest | Alert limit |
|---|---|---|---|---|
| Requests per second | 5.16 | 6.10 | 7.52 | none |
| Share of failed requests | 0 | 0 | 0 | 0.05 |
| p95 latency (seconds) | 0.039 | 0.043 | 0.059 | 1 |
| Database connections in use | 0 | 0 | 1 | 18 |
| Failed logins per second | 0.02 | 0.08 | 0.14 | 0.5 |

No alert fired.

I also stopped the database once by hand. Both alerts reached Alertmanager after 51 seconds and cleared 66 seconds after the repair. That is **one try**, not a measurement to quote. M2 times each fault properly.

## How to run and test
```bash
python3 scripts/init_env.py
docker compose up -d --wait
./scripts/check.sh
./scripts/check_config.sh
pytest -m stack
```

Checked on 2026-12-23: 38 unit tests, the alert rule tests and 7 tests on the running system pass, and CI is green. Eight deliberate breaks were all caught, such as counting wrong passwords as server errors, removing `for:`, and making visits wait for each other.

## 10 interview questions

**1. Why alert on symptoms and not on causes?**
Users can be hurt in few ways: errors, slowness, no access. Causes are endless. Symptom alerts catch failures nobody predicted. The cause is what the investigation is for.

**2. What does `rate(x[1m])` do, and why not use the counter itself?**
A counter is a total since the start. After a million good requests, a hundred errors hardly change the ratio. `rate` looks only at the last minute, and it copes with a counter that goes back to 0 after a restart.

**3. Why p95 and not the average?**
An average hides a small group with a terrible experience. If 90 requests take 0.05 s and 10 take 5 s, the average is about 0.5 s. p95 shows the 5 s. The price is that p95 from a histogram is an estimate within a bucket.

**4. What does `for: 30s` cost, and what does it give?**
It delays every alert by 30 seconds. In return, one bad scrape does not wake anyone. It is a trade between speed and false alarms.

**5. How do you know your alert limits are sensible?**
I recorded ten minutes of normal traffic and compared the highest values with the limits. p95 never went above 0.06 s, and the limit is 1 s. That shows they do not fire in normal traffic *here*. It says nothing about a real company's traffic. Whether they catch the faults is checked in M2.

**6. How could the evaluation cheat without you noticing?**
The fault proxy logs which fault is active. If those logs reached the agent, it would read the answer. I collect only what a real operator would have, and a test searches the logs for the tool names.

**7. What is coordinated omission?**
When a load generator waits for each answer before sending the next request, a slow server gets fewer requests. The test then measures less trouble than real users would have. My visits start at random moments, whether or not earlier ones are finished.

**8. Why JSON logs?**
A Java stack trace is dozens of lines. As plain text, each line becomes its own log entry, and the first line is separated from the rest. As JSON, one error is one entry with a level, a message and the trace.

**9. Why does the exporter not go through the proxy?**
It gives a second point of view. If Keycloak cannot reach the database and the exporter can, the database is fine and the network between them is not. With both on the same path, the two faults would look alike.

**10. What is insecure here, and would you change it for production?**
Keycloak uses plain HTTP and trusts `X-Forwarded-For` from anyone. Prometheus and Loki have no login. cAdvisor is privileged, and Alloy can use the Docker socket. All ports are bound to this machine, so it is acceptable for a demo. In production I would add TLS, trust only the load balancer, put logins in front, and limit socket access with a proxy.

## Teach-back questions for you
Answer these in chat, in your own words:

1. Using the hospital, explain the difference between an alert on a symptom and one on a cause. Which one should wake the doctor, and why?
2. Keycloak gets 100 requests per minute. 92 return 200, 5 return 400 and 3 return 500. Does `HighErrorRate` fire? Show the calculation.
3. Someone changes `asyncio.create_task(visit_and_log())` to `await visit_and_log()`. Everything still works in normal traffic. What goes wrong when the database becomes slow, and what would the graphs show?
4. `pg_up` is 1, Keycloak returns 500 and its log says it cannot get a database connection. Name two causes that fit, and say what you would look at to tell them apart.
5. A colleague wants the user name as a Loki label "so we can search by user". What do you answer, and how can they search by user anyway?
