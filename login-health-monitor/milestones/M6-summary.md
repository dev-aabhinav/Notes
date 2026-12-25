# M6 summary: detection time

Date: 2026-12-25 (measured on 2026-12-24)

## What was built
- **`bench/detection.py`** repeats every fault and splits each time into four steps.
- **`bench/report.py`** turns the raw data into tables.
- **`bench/copies.sh`** runs four complete stacks side by side.
- **Two measurements**, before and after tuning: 72 and 32 runs, all data saved.

**Hostel:** eight fire drills per kind of fire, and a note of who lost how many seconds: the smoke detector, the guard, or the person ringing the bell.

## The steps between fault and message
```mermaid
flowchart LR
    A["Fault"] -->|"scrape, average, bucket"| B["Visible in<br/>the data"] -->|"next rule check,<br/>0 to 15 s"| C["Pending"] -->|"for:"| D["Firing"] -->|"group_wait<br/>10 or 30 s"| E["Received"]
```

Keycloak crash, median of each step: 8 + 6 + 31 + 10 seconds. The median of the whole is 55.

## Results
| Fault | Noticed by | Median | Worst |
|---|---|---|---|
| Keycloak killed | `KeycloakDown` | 55 s | 62 s |
| Database killed | `DatabaseDown` | 54 s | 59 s |
| Collector with wrong secret | `CollectorLagging` | 106 s | 114 s |
| Database unreachable | `HighErrorRate` | 143 s | 158 s |
| Slow database | `SlowLogins` | 178 s | 190 s |
| CPU pressure | `SlowLogins` | 194 s | 225 s |
| Credential stuffing | fixed rule | 194 s | 202 s |
| | anomaly job | 269 s | 393 s |
| Slow brute force | fixed rules | **missed, 0 of 8** | missed |
| | anomaly job | 389 s | 535 s |
| No visitors | anomaly job | 421 s | 553 s |

## The tuning
| Change | Median before | Median after |
|---|---|---|
| `SlowLogins`: `for:` 5 → 2 minutes (slow database) | 364 s | 178 s |
| `HighErrorRate`: `for:` 2 → 1 minute | 209 s | 143 s |
| `ManyFailedLogins`: `for:` 2 → 1 minute | 246 s | 194 s |
| `DatabasePoolNearlyFull`: highest value of the last minute | sent in 3 of 8 runs | 8 of 8 |

**Why it was allowed:** the metric is already an average over 5 minutes. Waiting 5 more minutes was the same caution twice.

**What we checked afterwards**
- In normal operation none of the conditions held for two checks in a row (6.6 to 9.6 hours, added up over four copies).
- A 4-minute outage still sends exactly one alert.
- The anomaly job, which was not changed, stayed the same (261 s and 269 s). So the day was not simply faster.

## Key decisions
| Decision | What we gain | What we give up |
|---|---|---|
| Median and worst, no average | One slow run distorts nothing and hides nothing | One more number to explain |
| A miss counts as slowest | A blind rule cannot look fast | |
| Different starting moments | No lucky timing | More waiting |
| Four copies at once | About 6 hours instead of 23 | They share one machine, so we save its load |

## What to say honestly
- One machine, invented traffic, faults that begin at once.
- Eight runs show the usual time. The true worst case can be longer.
- The collector case is easy, because our fault restarts it. A secret expiring in a running collector would take longer. Not measured.

## How to run and test
See `bench/README.md` in the project repo. The tables can be made again without a stack:
```bash
python3 -m bench.report bench/results/monitoring/2026-12-24-detection-before bench/results/monitoring/2026-12-24-detection-after
```

## 10 interview questions

**1. How fast does your system notice that Keycloak is down?**
Median 55 seconds, worst 62, over 8 runs on one machine. 30 of them are deliberate, to ignore a single missed read.

**2. How exactly did you measure that?**
From just before the kill command until the alert reaches the receiver. Both times come from the same machine.

**3. Why not simply add up the configured times?**
I would have missed a real problem: one alert fired but was usually never sent. Only an end-to-end measurement shows that.

**4. Why median and worst, not the average?**
One slow run pulls an average up. The median shows the usual case, and the worst shows what can happen. With 8 runs a "95th percentile" would just be the worst one with a nicer name.

**5. What did you do with missed detections?**
Counted them as slower than any time. Leaving them out would make a rule that misses half its faults look fast.

**6. What did the measurement change?**
Slow logins took 364 seconds, 301 of them in one setting. I cut that wait and halved the time.

**7. How do you know you did not buy speed with false alarms?**
I checked the recorded normal hours: no condition held for two checks in a row. That is a first check. A week of normal traffic is the real test, in M7.

**8. Fixed rules or anomaly detection?**
Both. For a loud attack the fixed rule was faster, 194 against 269 seconds. The slow attack was found only by the anomaly job, 8 of 8 against 0 of 8.

**9. Why is the anomaly job so slow, and so uneven?**
It judges complete 5-minute buckets. An attack at the start of a bucket waits for its end, and one near the end adds too little to that bucket and waits for the next. So the time went from 265 to 535 seconds.

**10. How could it be faster?**
Overlapping windows, for example the last 5 minutes checked every minute. It would find attacks sooner, but one attack would be scored several times and the baseline would need more work.

## Teach-back questions for you
1. Prometheus scrapes every 15 seconds. Keycloak dies at a random moment. What are the shortest, average and longest waits until the next scrape?
2. Eight runs: `50, 52, 53, 55, 57, 60, 61, 300`. Work out the median and the mean. Which one do you report, and what do you say about the 300?
3. A rule finds 3 of 8 faults, in 20 seconds each. Another finds 8 of 8 in 60 seconds. What median does our report show for each?
4. Why was `for: 5m` on `SlowLogins` "the same caution twice"? What would go wrong with no `for:` at all?
5. The unchanged anomaly job took the same time before and after. Why is that worth reporting?
