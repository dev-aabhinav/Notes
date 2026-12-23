# M3 summary: alerts

Date: 2026-12-23

## What was built
- **Eleven alerts and one silent helper** in two rule files: causes (something is down) and symptoms (logins fail or are slow).
- **Alertmanager** with grouping, inhibition and repeat times.
- **A webhook receiver** that logs every alert with its arrival time.
- **A runbook entry for each alert**, checked by a test.
- **Four kinds of tests**, from single rules to the whole path.

```mermaid
flowchart LR
    P["Prometheus<br/>rule true for the whole for: time"] --> A["Alertmanager<br/>group, silence symptoms"] --> R["Receiver<br/>writes the arrival time"]
```

## Key decisions
| Decision | What we gain | What we give up |
|---|---|---|
| Causes wait 30 s, symptoms 1 to 5 min | The cause fires first and can silence the rest | Slow faults are found minutes later |
| Minimum volume for every ratio | Quiet nights stay quiet | Problems with very few users go unnoticed |
| Inhibit by name | Unrelated problems stay visible | The list needs upkeep |
| Local receiver | Exact arrival time, no secrets | It wakes nobody |

## What we found by testing
- **An alert that could never fire.** `SlowLogins` joined two series with different labels. Valid syntax, no error, no result. The unit test caught it.
- **Inhibition worked during the outage but not after it.** We stopped the database for about four minutes: four alerts fired and one was sent. But when the database returned, two false alerts went out, because symptoms look back over 5 minutes. `RecentOutage` was added to fix that (we repeated the outage: only `DatabaseDown` was sent, firing and later resolved).
- **The first live test proved less than it claimed.** It was too short for symptoms to fire. Now a separate test checks inhibition.
- **Limits belong to a traffic level.** Our CI traffic is 75 times the default, and there `ManyFailedLogins` would fire on typing mistakes alone.

These are development checks, not results. Detection times are measured in M6.

## How to run and test
```bash
docker compose up -d --build --wait
```
```bash
./scripts/alert_test.sh
```
Received alerts: http://localhost:8085/alerts. Alertmanager: http://localhost:9093.

## 10 interview questions

**1. What does `for:` do?**
The condition must stay true that long before the alert fires. It filters out blips and costs exactly that much detection time.

**2. What is alert fatigue, and how do you fight it?**
People stop reading alerts that are often wrong or repeated. I use `for:`, minimum volumes, grouping, inhibition and repeat intervals.

**3. Grouping or inhibition: what is the difference?**
Grouping puts related alerts into one message. Inhibition holds an alert back completely because its cause is already firing.

**4. Why did you not inhibit by severity?**
Because unrelated problems would hide each other. If Keycloak is down and the collector is down too, I want both.

**5. What happens if a symptom fires before its cause?**
It is sent, because Alertmanager checks at the moment of sending. So causes have the shortest `for:`, and `group_wait` adds a small margin.

**6. Why a separate alert for "no logins"?**
With no attempts, the success rate is 0 divided by 0, which has no value. A comparison with "no value" never fires.

**7. How do you test alerts?**
Rules with promtool and made-up samples, including cases that must stay quiet. Inhibition against a temporary Alertmanager. The whole path by killing Keycloak.

**8. Why `pg_up` and not `up` for the database?**
`up` only says that the exporter answered. The exporter survives when PostgreSQL dies.

**9. What if Prometheus itself dies?**
Then no alert is sent. The usual answer is a "dead man's switch": an alert that always fires to an outside service, which complains when it stops. I have not built that; it is a documented gap.

**10. Which attack do your thresholds miss?**
A slow one at night. Three failures a minute is far above normal for 3 a.m. but below the limit of 10. I have a test that documents it, and the anomaly detector is meant to catch it.

## Teach-back questions for you
1. Keycloak's database dies. Walk through what happens, from the first failed read to the message in the receiver. Which alerts fire, and which arrive?
2. A colleague changes `for:` on `DatabaseDown` from 30 seconds to 10 minutes "to reduce noise". What goes wrong?
3. Why does `SlowLogins` need `on ()`, and why did nothing complain when it was missing?
4. At 3 a.m. there are two attempts and one fails. Which alerts look at this, and why does none fire?
5. The desk clerk received "Keycloak is down" and "the collector is down". Why should the clerk report both, but not also "logins are slow"?
