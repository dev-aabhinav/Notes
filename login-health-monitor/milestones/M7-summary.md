# M7 summary: how good are the detectors, and what do they cost?

Date: 2026-12-26

**Open:** the week of real normal traffic. The tool is ready, the result is *not measured yet*.

## What was built
- **`bench/quality.py`** and **`labelled.py`**: 200 simulated weeks with 1,400 labelled incidents, judged by our real detector code.
- **`bench/p95.py`**: a live example of what an average hides.
- **`bench/overhead.py`**: what the monitoring costs.
- **`bench/normal_week.py`**: counts false alarms over real days.
- **`bench/charts.py`**: draws charts from saved data.

## Result 1: precision and recall (simulated weeks!)
| Method | Precision | Recall | Median delay | False alarms per week |
|---|---|---|---|---|
| Fixed limits | 95% | 51% | 6.0 min | 0.21 |
| Rolling | 70% | 75% | 5.5 min | 2.22 |
| Seasonal | 54% | 82% | 5.8 min | 5.00 |
| Fixed + seasonal (what we run) | 54% | 84% | 5.2 min | 5.08 |

**Hostel:** the old guard (fixed) only shouts at a crowd. He is nearly always right and misses half the thieves. The new guard (seasonal) knows every evening of the last month and spots nearly everyone, but also shouts on every holiday.

**One example each way**
- **Rolling wrong, seasonal right:** an ordinary morning at 7:50. Rolling compares with the quiet two hours before.
- **Seasonal wrong, rolling right:** a public holiday. Seasonal expects a normal Monday and complains all day.

## Result 2: p95 and the mean (live)
The database stalled for 2 seconds in every 20.

| | Normal | Some logins slow |
|---|---|---|
| Mean, highest | 0.04 s | 0.15 s |
| p95, highest | 0.05 s | 1.45 s |

The limit is 0.5 s. The mean never came near it.

## Result 3: overhead (live, light weekend traffic)
0.047 processor cores and 685 MB for ten services. No measurable change in login speed.

## Key decisions
| Decision | What we gain | What we give up |
|---|---|---|
| Simulated weeks | 1,400 incidents with known truth | They are not reality |
| Holidays and busy days built in | An honest precision | A less impressive one |
| Nothing tuned afterwards | The number means something | We leave a known weakness in |
| Checked against live times | We may trust the simulation | Extra tests |

## What to say honestly
- Always say "**simulated** weeks" with precision and recall.
- Precision depends on how many holidays we invented. The comparison between methods is more solid than one number.
- p95 is an estimate: 2.42 s means "between 1 and 2.5 s".
- The overhead was measured at about 13 logins per minute, with no dashboard open.

## How to run and test
See `bench/README.md` in the project repo. The simulated weeks need no stack:
```bash
python3 -m bench.quality --out bench/results/monitoring/my-quality --weeks 200
```

## 10 interview questions

**1. What is the precision of your anomaly detection?**
54% on simulated weeks in which I included holidays and busy days. Recall is 82%. Without the harmless oddities it would look much better and mean less.

**2. Is 54% good enough?**
Not to wake someone at night. So most of it is a warning, looked at during the day. It finds the slow attacks that my fixed limits miss.

**3. What is the difference between precision and recall?**
Precision: how many of my alarms were real? Recall: how many real incidents did I find?

**4. Why simulated weeks?**
Precision needs hundreds of incidents with a known truth. Live, one takes over ten minutes. I checked that the simulation gives the same detection times as the live system.

**5. How did you avoid fooling yourself?**
I fixed all choices before the first result, added things that look odd but are harmless, and did not tune afterwards.

**6. Which method is better, rolling or seasonal?**
They fail at different things. Rolling mistakes a normal morning for an attack. Seasonal does not know holidays. Seasonal finds more, 82 against 75%, with more false alarms.

**7. What would you improve first?**
A calendar of holidays and planned busy days. Holidays alone cause about 30% of the seasonal false alarms. I would test it on new weeks, not on those that showed me the problem.

**8. Why p95 and not the average?**
In my test 10% of the time the database was stalled. The average rose to 0.15 seconds and p95 to 1.45. The average would never have crossed the limit.

**9. What does your monitoring cost?**
About 5% of one processor core and 685 MB, at light traffic. Login speed did not change measurably.

**10. How did you measure that fairly?**
I switched it on and off in turn, in changing order. Otherwise a slow change, such as Java warming up, would look like an effect of monitoring.

## Teach-back questions for you
1. A detector sends 20 alarms. 12 are real. There were 16 incidents, and it found 12. Work out precision and recall.
2. Ten logins: nine take 0.1 s, one takes 3 s. What is the mean? What does it tell the person who waited 3 s?
3. We found the holiday problem in the 200 weeks. Why must we not tune with the same 200 weeks and then report the better number?
4. At night the anomaly job finds 0% of "visitors lost". Is that a bug? Explain with the hostel.
5. We measured on-off, off-on, on-off. What could go wrong with five times "on" first and then five times "off"?
