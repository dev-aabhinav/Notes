# M0 summary: setup and decisions

Date: 2026-12-23

## What was built
- Project structure, licence, secret handling and CI.
- 13 ADRs, each with alternatives and an interview explanation.
- One real alert, `TargetDown`, with a unit test and a runbook entry.
- `scripts/check.sh`, which runs every check locally and in CI.

There is no running system yet. That is M1.

```mermaid
flowchart LR
    R["Alert rule"] --> T["promtool test"]
    R --> L["Runbook link test"]
    A["ADRs"] --> S["Section test"]
    T --> C["scripts/check.sh"]
    L --> C
    S --> C
    C --> G["GitHub Actions"]
```

## Key decisions
| Decision | What we gain | What we give up |
|---|---|---|
| Prometheus | Keycloak already speaks its format | Nothing faster than the scrape interval |
| Poll the events API | User and IP detail | Some delay, and an admin credential |
| 5-minute buckets | Enough events to judge | Up to 5 minutes' wait |
| Two baselines | A measured comparison | More code |
| No log stack | Fewer services | Harder root-cause analysis |
| Own Toxiproxy image | Current version, checksum verified | One small Dockerfile to maintain |

## What we learned by testing
- A throwaway Keycloak 26.8.4 showed that `keycloak_user_events_total` has labels for realm, client, event, error and identity provider, but **not user or IP**. That decided the collector's design.
- Keycloak's own build file names PostgreSQL 18 as its test version. The first draft of ADR 0012 said 17 and was corrected.
- A single-node test does not prove everything: paging and admin-event IDs are still to be checked in M1.

## How to run and test
```bash
pip install -r requirements-dev.txt
./scripts/check.sh
```

Checked on 2026-12-23: 16 Python tests and the alert rule tests pass, and CI is green. Two deliberate breaks (a shorter `for:` and a wrong runbook link) were both caught.

## 10 interview questions

**1. Why have both fixed thresholds and anomaly detection?**
They fail differently. A fixed threshold is fast, simple and right for clear failures such as "the server is down". It has no idea what time it is, so a limit that suits 6 p.m. misses an attack at 3 a.m. Anomaly detection knows what is usual for the hour, but needs history and is slower.

**2. Why does Prometheus pull instead of having services push?**
If a scrape fails, Prometheus knows the target is in trouble. With push, silence could mean "broken" or "nothing to report". Pull also keeps the target list in one place. It suits short-lived jobs poorly, since they may end before being scraped.

**3. Why not add the user name as a metric label?**
Every distinct label value creates a new time series. Thousands of users times several event types would use a lot of memory, and an attacker trying random names could create unlimited series. Per-user detail goes to PostgreSQL.

**4. What does `for: 1m` do, and what does it cost?**
The condition must stay true for a minute before the alert fires. It filters out blips, and adds a minute to detection time.

**5. How can you test an alert without breaking production?**
`promtool test rules` replays invented samples through the real rule. I check just before and just after the moment it should fire. That proves the logic; fault injection proves the whole path.

**6. How do you avoid counting an event twice when polling?**
Each poll overlaps the last one, so late events are not missed, and duplicates are dropped by event ID. That is the design; I build and test it in M1.

**7. Why median and MAD instead of mean and standard deviation?**
Mean and standard deviation are pulled up by the very spikes I am looking for, so a spike can hide itself. For 2, 3, 3, 4, 100, the 100 is only about 2 standard deviations from the mean, but 97 MADs from the median.

**8. Why 5-minute buckets?**
One-minute buckets at night would hold 0 or 1 events, so any statistic is noise. Hourly buckets would delay detection by up to an hour. Five minutes is a reasoned starting point that I will test, not a proven optimum.

**9. What happens if Prometheus itself dies?**
No alert fires, because Prometheus evaluates the rules. The usual fix is a "dead man's switch": an alert that always fires to an outside service, which complains when the signal stops. This demo accepts the gap and documents it.

**10. Why a long-running service for the anomaly job, not cron?**
A cron job that stops looks like a quiet night. A long-running service can be scraped, so a crash shows as `up == 0`, and a "last success" timestamp shows when it is alive but stuck.

## Teach-back questions for you
Answer these in chat, in your own words:

1. Explain to a non-technical friend, using the hostel, why 40 failed logins can be fine at 6 p.m. and alarming at 3 a.m.
2. The collector crashes at 2 a.m., and at 2:10 the login error rate jumps to 30%. Which alerts still work, and why?
3. A target goes down 1 second after a successful scrape. With a 15s scrape interval, 15s evaluation interval and `for: 1m`, roughly how long until `TargetDown` fires in the worst case? Show your steps.
4. A colleague suggests adding `ip` as a Prometheus label "so we don't need the collector". What do you say?
5. If every past count for 3 a.m. is exactly 0, what is the MAD, what goes wrong in the score, and how would you handle it?
