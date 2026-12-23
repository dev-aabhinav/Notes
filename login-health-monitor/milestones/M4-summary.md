# M4 summary: anomaly detection

Date: 2026-12-23

## What was built
- **A Python service** that scores every 5-minute bucket with two methods and six detectors.
- **An `anomalies` table** with observed, expected, score and an explanation in words.
- **Alerts** `SuspiciousActivity` and `LoginsDropped`, plus two that watch the job itself.
- **The Anomalies dashboard**, and the job's status on Monitoring health.
- **A backfill tool** that invents past weeks, and **a slow attack** for the demo.

```mermaid
flowchart LR
    C["Collector"] --> J["Anomaly job"]
    J --> R["Rolling: last 2 hours"]
    J --> S["Seasonal: same time in past weeks"]
    S --> A["Alert"]
    R -.->|"only without seasonal"| A
```

## Key decisions
| Decision | What we gain | What we give up |
|---|---|---|
| Seasonal decides, rolling fills in | No false alarms from normal mornings | Little protection of quality in the first days |
| Three conditions, not only a score | Small numbers stay quiet | Changes under 3 times are missed |
| Follow the collector, not the clock | A late collector is not an outage | If it stops, nothing is scored |
| Only the worst account and address | Few series, simple history | The second-worst is not named |

## What we found by testing
- **The rolling method mistakes the morning for an attack.** A test over a simulated normal week failed. More weeks showed the same, only in the morning. The seasonal method flagged none of them.
- **The rolling method gets used to an attack.** The first bad bucket hides the following ones.
- **Fixed limits are better at night than I claimed.** At five guesses a minute, `LoginSuccessRateLow` fired 11 seconds before the anomaly alert. The anomaly job wins only when the attack is smaller: two a minute.
- **The end of an outage is tricky again.** A bucket is scored minutes after the outage, so `LoginsDropped` must look back further than the other alerts.

The simulated weeks come from the same pattern the method expects, so this is a development check. Real quality is measured in M7.

## How to run and test
```bash
docker compose up -d --build --wait
```
```bash
./scripts/anomaly_test.sh
```
It needs a freshly started stack at simulated night (put the output of `./scripts/night_zone.sh` into `.env` as `SIM_TIMEZONE`) and takes 5 to 12 minutes. Dashboard: http://localhost:3000/d/anomalies

## 10 interview questions

**1. Why anomaly detection when you already have thresholds?**
A threshold that is quiet at 6 p.m. is blind at 3 a.m. Two failures a minute is nothing by day and many times normal at night. But I tested the overlap too: a stronger night attack also trips my success-rate rule.

**2. What is a z-score?**
The distance from normal, measured in usual variation. (observed − expected) ÷ spread.

**3. Why median and MAD instead of mean and standard deviation?**
One old attack distorts a mean and a standard deviation. The median and MAD barely move.

**4. What if the MAD is 0?**
That happens at night, when all past counts are equal. I use at least √expected, the natural variation of independent arrivals, and at least 1.

**5. How do you avoid alerts on tiny numbers?**
Three conditions: a high score, at least three times the expected count, and a minimum number of events.

**6. Which method is better?**
They fail differently. Rolling needs no history but is fooled by mornings and gets used to attacks. Seasonal needs weeks of history. So seasonal decides, and rolling covers a new installation. I will measure both in M7.

**7. Why not machine learning, such as Isolation Forest?**
Each detector watches one number. I can explain "25 observed, 1 expected" to anyone on call. I would consider it for many features at once.

**8. What happens when the collector is late?**
Nothing is scored until it has read past the end of the bucket. An empty bucket could otherwise look like an outage.

**9. How would an attacker avoid your detector?**
Stay under three times normal, spread over many accounts and addresses, or attack at the same time every week until it becomes normal. The median resists one bad week out of four, not three.

**10. How did you choose your limits?**
By reasoning about random counts, then checking on simulated weeks. They are starting points, and M7 tests them on labelled data.

## Teach-back questions for you
1. Past counts are `1, 2, 1, 300, 2`. Work out the mean and the median. Which would you compare tonight's 40 with, and why?
2. An attack sends 40 failures per bucket for 30 minutes. Why does the rolling method stop flagging it after the first bucket?
3. The collector crashes at 12:02 and returns at 12:20. What does the anomaly job do in between, and what would go wrong if it used the clock?
4. At 3 a.m., usually 0 logins fail. Tonight 4 fail. Go through the three conditions. Alert or not?
5. The hostel's new guard and the old warden disagree at 8 a.m. on Monday. Who says what, and whom do we believe?
