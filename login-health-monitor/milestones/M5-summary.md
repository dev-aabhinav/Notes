# M5 summary: fault injection

Date: 2026-12-23

## What was built
- **`chaos/`**, a small program that causes nine faults, notes the exact time, waits for the alert and always repairs.
- **Toxiproxy** between Keycloak and its database, to slow the link down or cut it.
- **A second attack** in the simulator: credential stuffing.
- **`docs/CHAOS.md`** with a timeline for every fault. Detection times follow in M6.

```mermaid
flowchart LR
    A["Wait for calm"] --> B["Note the time"] --> C["Cause the fault"] --> D["Wait for the alert<br/>at the receiver"] --> E["Always undo"]
```

**Hostel:** a fire drill with a stopwatch. We light the smoke at a known moment and see when the bell rings.

## The nine faults
| Fault | Who should notice |
|---|---|
| `brute-force` | `SuspiciousActivity` (anomaly job) |
| `credential-stuffing` | `ManyFailedLogins` |
| `db-slowdown`, `cpu-pressure` | `SlowLogins` |
| `db-outage` | `DatabaseDown` |
| `db-blocked` | `HighErrorRate`: only a symptom shows |
| `keycloak-crash` | `KeycloakDown` |
| `collector-bad-secret` | `CollectorLagging` |
| `traffic-loss` | `LoginsDropped` (anomaly job) |

The brief asked for seven. `db-blocked` and `traffic-loss` are extra, because each shows something the others cannot.

## Key decisions
| Decision | What we gain | What we give up |
|---|---|---|
| Proxy always in the path | Exact start time, no restart | A tiny delay in every request |
| Python with the standard library only | Reliable cleanup, nothing to install | More lines than a shell script |
| Clock starts before the command | Never flatters us | Includes the moment Docker needs |
| Wait for calm between faults | One fault cannot distort the next | `run all` takes well over an hour |

## What we found by testing
- **My first version measured wrongly.** It waited until Prometheus was calm, but Alertmanager still held the old group. A new alert can then wait up to 2 minutes instead of 10 seconds. Now it also waits for every "resolved".
- **An alert fired and nobody was told.** `DatabasePoolNearlyFull` flickered: it was gone before Alertmanager's 30 seconds of waiting ended. To be tuned in M6.
- **`LoginsDropped` is blind when the database is unreachable.** The login events are stored in that same database. The alert arrived only after the repair.
- **A small delay grows.** 100 ms per database answer made a login take about two seconds, because one login asks many times.

## How to run and test
```bash
docker compose up -d --build --wait
```
```bash
python3 -m chaos run keycloak-crash
```
```bash
python3 -m chaos list
```
For the faults that need traffic or history, see `docs/CHAOS.md` in the project repo.

## 10 interview questions

**1. Why break your own system?**
An alert that never fired is only a guess. Breaking things on purpose shows whether it works and how fast.

**2. How do you measure detection time?**
From just before I cause the fault until the alert arrives at the receiver, using the receiver's own time.

**3. Why Toxiproxy?**
I can add a delay or cut the link with one API call, without restarting anything and without special rights in the kernel.

**4. What is the difference between `kill` and `stop`?**
`stop` asks politely, so the program can finish its work. `kill` ends it at once, like a crash. I test crashes.

**5. How do you make sure a fault is always removed?**
The undo step is in a `finally` block, so it also runs after an error or Ctrl-C. Every undo can be repeated safely, and there is a separate `undo` command for a hard kill.

**6. Why wait between faults?**
Old alerts can silence, fake or delay new ones. I found this by looking at my own log: messages from the last fault arrived in the middle of the next one.

**7. The database is healthy but Keycloak cannot reach it. What do you see?**
`DatabaseDown` stays silent, because its exporter has another path. `HighErrorRate` fires. That is why I alert on symptoms as well as causes.

**8. What did fault injection teach you about your alerts?**
One flickered and was never sent. Another depends on the very database it should warn about. Unit tests of the rules could not show either.

**9. Is this chaos engineering as large companies do it?**
A small version. They test in production, with a limited group of users and an automatic stop. I test one machine with invented users.

**10. How realistic are your faults?**
Simpler than real ones: they start and end at once. A real failure often creeps in, for example a disk that slowly fills. So my times are for sudden faults.

## Teach-back questions for you
1. We note the time before the `kill` command, not after. What would change in our results if we did it after, and who would be fooled?
2. Why does `DatabaseDown` stay silent in `db-blocked`? Draw the two paths to the database.
3. An alert is active for 15 seconds. Alertmanager's `group_wait` is 30 seconds. What does the person on call see, and name two ways to change that.
4. One login asks the database about 20 times, one after another. The delay grows by 100 ms per answer. How much slower is the login, and which alert fires?
5. The fire drill is over, but the bell is still ringing. Why should the hostel not start the next drill now?
