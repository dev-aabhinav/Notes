# Interview prep

**Three rules**
1. Only claim what is built and measured. The one open point is a week of real normal traffic.
2. Say "**simulated** weeks" whenever you quote precision or recall. Say "synthetic users" when you speak about traffic.
3. If you do not know, say so, and say how you would find out.

**Contents:** the why, 30 seconds, 2 minutes, 10 minutes, demo script, numbers to know, 50 questions, debugging stories, resume bullets.

## The why
Login systems tend to fail quietly. A slow database, an attack at night or a creeping error rate may go unnoticed until users complain. I wanted to detect these automatically, measure how fast, and find out when a fixed threshold is enough and when it is not.

## 30 seconds
"I built a monitoring layer for a login system based on Keycloak. Fixed thresholds on live metrics catch clear failures: when I kill Keycloak, the alert arrives after about 55 seconds. Anomaly detection on login events catches what is only strange for that hour, like a slow password attack at night. My fixed limits missed that attack in 8 of 8 tries, and the anomaly job found it 8 of 8 times. I caused every fault on purpose and measured the time."

## 2 minutes
1. **Problem.** Forty failed logins at 6 p.m. may be normal. At 3 a.m. they are not. One fixed limit cannot know that.
2. **Fast path.** Prometheus reads metrics every 15 seconds. Rules fire on errors, slow logins and outages. Alertmanager groups them and hides symptoms when the cause is already known.
3. **Slow path.** A collector counts login events in 5-minute buckets. A Python job compares each bucket with the same time in the last four weeks.
4. **Proof.** A small tool breaks nine things on purpose and times the alert, eight times each. That showed me one alert was slow because of a single setting. Slow-database detection went from 364 to 178 seconds.
5. **Trade-off.** On 200 simulated weeks, adding anomaly detection raised the share of incidents found from 51% to 84%. But only 54% of the alarms were right, instead of 95%. So most anomaly alerts are warnings and wake nobody.

## 10 minutes
Draw the architecture diagram of the README while you talk.

| Minutes | Topic | Say |
|---|---|---|
| 0-1 | The problem | The 3 a.m. example. Two kinds of detection fail in different ways. |
| 1-3 | The parts | Simulator → Keycloak → two paths. Prometheus for live numbers without users. The collector and PostgreSQL for counts per account and address hash. |
| 3-4 | Why two stores | A user name as a metric label makes one series per user. That can grow without limit, so this detail goes to a table. |
| 4-5 | Exact counting | Polls overlap by 2 minutes, event IDs remove duplicates, and IDs, counts and position are saved in one transaction. Killing the collector does not change the totals. |
| 5-6 | Alerts | `for:`, minimum volumes, grouping, inhibition. One database outage gives one message, not five. |
| 6-7 | Anomaly job | Rolling and seasonal. Median and MAD, because an old attack should not change "normal". Three conditions before it says anything. |
| 7-9 | Measuring | Nine faults, eight runs. Where the seconds go. 364 → 178 s. Then precision and recall on simulated weeks, with holidays built in on purpose. |
| 9-10 | Limits | Holidays, no outside watchdog, one machine, synthetic traffic, no real week yet. What I would do next. |

## The 2-minute demo
**The attack needs 4 to 9 minutes to be found, so start it before you talk.** Without a prepared computer, show the recording in the README.

**At least 25 minutes before, on a fresh stack**
1. Make it night: put the output of this into `.env` as `SIM_TIMEZONE`.
```bash
./scripts/zone_at.sh 3
```
2. Start everything.
```bash
docker compose up -d --build --wait
```
3. Invent a past to compare with.
```bash
docker compose run --rm anomaly python -m anomaly.backfill
```

**10 minutes before**
```bash
python3 -m chaos run brute-force --hold 20
```

**The talk**

| Time | Show | Say |
|---|---|---|
| 0:00 | Dashboard *Login health* | "It is about 3 a.m. for this system. All users are invented. Somebody is guessing the password of one account, twice a minute." |
| 0:25 | Failed logins per minute | "My fixed limit is 10 a minute. We are far below, so it stays quiet. That is correct: by day this would be normal." |
| 0:50 | Dashboard *Anomalies*, chart of failed logins | "The flat line at zero is what is usual at this hour. The blue line is what we count. The red dots are flagged." |
| 1:15 | Panel *Anomalies found* | "It explains itself: so many observed, so many expected, and which account. The account is an ID, and addresses are only stored as a hash." |
| 1:35 | http://localhost:8085/alerts | "And here it arrived. In eight measured runs this took 389 seconds at the median. The fixed rules missed it every time." |
| 1:50 | - | "The price is false alarms. I measured those too." |

**If something fails:** say what you expected to see, and open the recording. That is better than debugging in silence.

**A second demo that takes one minute:** `python3 -m chaos run keycloak-crash`. It prints the detection time.

## Numbers to know

| Fact | Number |
|---|---|
| Keycloak killed → alert | median 55 s, worst 62 s, 8 runs |
| Database killed → alert | median 54 s, worst 59 s, 8 runs |
| Slow database → alert | median 178 s, worst 190 s; 364 s before tuning |
| Slow attack, 2 guesses a minute | fixed limits 0 of 8; anomaly job 8 of 8, median 389 s, worst 535 s |
| **Simulated** weeks, fixed limits only | 95% precision, 51% recall |
| **Simulated** weeks, with anomaly job | 54% precision, 84% recall |
| p95 against mean while some logins were slow | mean at most 0.15 s, p95 up to 1.45 s |
| Cost of the monitoring, light traffic | 0.047 processor cores, 685 MB |
| False alerts in 7 real days | **not measured yet** |

## 50 questions

Cover the answer, say yours aloud, then compare. The 10 questions in each `milestones/` file go deeper.

### Fixed thresholds and anomaly detection

**1. When is a fixed threshold enough?**
When the bad state is bad at any hour: server down, errors over 5%, no connections left. It is fast, simple and easy to explain.

**2. When is it not enough?**
When "too much" depends on the time. A limit that is quiet at 6 p.m. is blind at 3 a.m.

**3. Why not simply use different limits for day and night?**
That closes part of the gap, but someone has to maintain the table for every hour and weekday. The seasonal method learns it from the past.

**4. How does your anomaly job decide?**
Three conditions together: the score is at least 5, the count is at least three times the expected one, and there are enough events. One alone gives too many false alarms.

**5. Why not machine learning?**
Each detector watches one number, so statistics are enough and I can explain every alert: "9 observed, 0 expected". Isolation Forest would make sense for many features at once.

**6. How would an attacker avoid you?**
Go slower than three times normal, spread over many accounts and addresses, or attack every week at the same time until it looks normal.

### Statistics

**7. What is a z-score?**
Distance from normal in units of usual variation: (observed - expected) / spread.

**8. Why median and MAD?**
One old attack pulls a mean and a standard deviation up for weeks. The median and the MAD hardly move. The MAD is the median distance from the median.

**9. Why multiply MAD by 1.4826?**
For bell-shaped data that makes it comparable with a standard deviation. So a score of 5 means about the same with both methods.

**10. What if the usual variation is 0?**
At night all past counts can be equal. Then any change would score endlessly. I never use less than the square root of the expected count, and never less than 1.

**11. What is seasonality?**
A pattern that repeats, here every day and every week. I compare with the same weekday and time in the past four weeks, 30 minutes either side.

**12. What happens on a public holiday?**
The seasonal method expects a normal Monday and reports missing logins. It caused about 31% of its false alarms in my simulated weeks. A holiday calendar is what I would build next.

### Precision and recall

**13. Explain precision and recall.**
Precision: how many of my alarms were real? Recall: how many real incidents did I find? Shouting all the time gives perfect recall and terrible precision.

**14. Which one matters more for alerts?**
It depends on what the alert does. If it wakes someone, precision, because false alarms teach people to ignore it. If someone reads it during the day, recall may matter more.

**15. Your precision is 54%. Is that not bad?**
It would be for waking people. Most of these are warnings. And I tested with holidays and busy days on purpose. On clean data it looked almost perfect, which told me nothing.

**16. How do you know the simulation is realistic?**
I do not know that it matches real companies. I do know that it gives about the same detection times as my live system, and a test checks that.

**17. Why did you not tune until the numbers were better?**
Then the test data becomes training data and the number means nothing. I would tune on new weeks and judge on others.

**18. What is a false negative here?**
An incident without an alarm. At night I find almost none of the "nobody can reach the site" incidents, because silence is normal then.

### Metrics and percentiles

**19. Counter, gauge, histogram?**
A counter only goes up, like logins so far. A gauge goes both ways, like open connections. A histogram counts how many requests fell into each time range.

**20. What does `rate()` do?**
It turns a counter into "how many per second, averaged over a window". It also handles a restart, when the counter falls to 0.

**21. Average or percentile?**
In my test the database stalled for 2 seconds in every 20. The average rose to 0.15 s, p95 to 1.45 s. The average would never have reached my 0.5 s limit.

**22. How exact is a p95 from a histogram?**
It is an estimate. Prometheus knows only the time range and assumes an even spread inside it. I placed a range border at 0.5 s, so "above my limit or not" is exact.

**23. Can you average the p95 of two servers?**
No. Add the histogram counts of both, then compute one percentile.

**24. What is a recording rule?**
A query whose result is saved as a new metric. Dashboards get faster, and dashboards and alerts share one definition.

### Prometheus and its limits

**25. Pull or push?**
Prometheus pulls. If a target does not answer, that itself is information. With push, silence can mean "broken" or "nothing to say". Pull suits very short jobs badly.

**26. What is cardinality?**
The number of different time series. Every new label value makes another one. I keep users and addresses out of labels, and show the number of series on a dashboard.

**27. Why read every 15 seconds?**
It is a trade between speed and data. For a crash it adds up to 15 seconds. The `for:` time and grouping cost more, so reading faster would not help much.

**28. What if Prometheus dies?**
Nobody is told. The usual answer is a dead man's switch: an alert that always fires to an outside service, which complains when it stops. I have not built it and I document it as a gap.

**29. How would this work with ten Keycloak servers?**
Prometheus would find and read each one. I would add histogram counts together before computing percentiles, and alert on "some down" differently from "all down". I have only tested one.

### Alerts and alert fatigue

**30. What is alert fatigue?**
A bell that rings too often. People stop listening, also when it is real.

**31. How do you prevent it?**
Waiting times, minimum volumes, grouping, hiding symptoms behind causes, long repeat times, and two severities. Then I count false alarms instead of guessing.

**32. Grouping or inhibition?**
Grouping puts related alerts into one message. Inhibition holds a symptom back, because its cause is already firing.

**33. Do you alert on causes or symptoms?**
Both. Symptoms, because nobody can list every cause: when I cut the network link, the database was healthy and only `HighErrorRate` told me. Causes, because they say where to look.

**34. What went wrong after an outage?**
Averages look back 5 minutes, so symptoms outlived the cause that hid them, and two false alerts arrived after the repair. A helper alert now holds them back for 8 more minutes.

**35. How do you test alerts?**
Rules with invented samples in promtool, inhibition with a temporary Alertmanager, and the whole path by breaking the running system. Each one found something the others could not.

### SLOs

**36. What are SLI, SLO and SLA?**
An SLI is the measured number, such as the share of logins under 0.5 s. An SLO is my own target for it. An SLA is a contract with customers and has consequences.

**37. What is an error budget?**
What the target allows to go wrong. 99.9% over 30 days leaves about 43 minutes. While some is left you may take risks; when it is used up, you work on stability.

**38. Do you have SLOs?**
No. I have fixed limits. With synthetic traffic a target would be invented. For a real service I would start with "99.9% of login forms are answered without an error" and one for speed.

**39. How would SLOs change your alerts?**
I would alert on how fast the budget is being used: quickly for a big failure, slowly for a small lasting one. That is called burn-rate alerting. I know it but have not built it.

### Detection time

**40. How fast do you notice a crash, and why not faster?**
55 seconds at the median. About 8 until the next reading, 6 until the rule check, 31 of waiting and 10 for grouping. Most of it is waiting on purpose, against blips.

**41. How did you measure it?**
I write down the time just before I cause the fault, and use the receiver's own arrival time. Eight runs per fault, at different points of the 5-minute cycle. A missed alert counts as infinite, not as left out.

**42. What did you change after measuring?**
`SlowLogins` waited 5 minutes on a value that is already a 5-minute average. I cut it to 2, and 364 seconds became 178. An unchanged detector served as a control.

**43. What does speed cost?**
Less filtering. I checked quiet hours for false alarms, and the values never crossed a limit twice in a row. The real test is a full week, which I have not run yet.

**44. Why is the anomaly job slower?**
It judges whole 5-minute buckets. An attack that begins just after a bucket opens waits for its end. Smaller buckets would be faster, but at night they hold 0 or 1 events.

### Building it

**45. How do you count every event exactly once?**
Each poll overlaps the last by 2 minutes, so late events are seen. Event IDs remove duplicates. IDs, counts and position are saved in one transaction. After killing the collector, its totals still matched Keycloak's own database.

**46. Why poll the API instead of writing a Keycloak plugin?**
A plugin runs inside the login server, so its bugs become login problems, and it is Java that must follow every upgrade. Polling costs up to 30 seconds.

**47. Where do you protect personal data?**
All users are invented. Even so, addresses are stored only as a keyed hash. Without a key, somebody could hash all 4.3 billion IPv4 addresses and look mine up.

**48. How did you break the database link?**
Toxiproxy sits between Keycloak and the database. One API call adds a delay or cuts the link. The undo step is in a `finally`, so a fault never stays behind.

**49. What does your monitoring cost?**
0.047 processor cores and 685 MB at light traffic. I switched it on and off in changing order, so slow changes would not look like an effect.

**50. What would you do differently, or next?**
First the week of normal traffic. Then a holiday calendar, an outside watchdog, and alerts that reach a phone. And I would write down at the start how I will measure, because my first stopwatch was wrong.

## Debugging stories (all true)
**The 401 with the right role.** The collector had the correct permission but the Admin API refused it. I decoded the token, compared it with one that worked, and saw a missing scope, `kc-admin-api`. Keycloak's notes explained that admin tokens must now be issued specifically for the Admin API. I added the scope to two clients instead of disabling the check.

**The health check that lied.** Services started too early even though Docker said Keycloak was healthy. My check searched the reply for "UP", and one sub-check was UP while the whole was not. I now check the HTTP status. Lesson: a health check must test the thing you depend on.

**The wrong assumption.** I treated only 401 as "wrong password", but the token endpoint returns 400 with `invalid_grant`. Typos were logged as faults. I asked the real server and fixed it, with a test.

**The monitor that monitored nothing (M2).** cAdvisor ran and reported "healthy" but listed no containers. Its log showed that it could not reach containerd, which current Docker uses to store images. My first fix found the containers but under raw IDs, because the wrong handler had claimed them. Removing one flag gave real names. Lesson: "healthy" does not mean "useful".

**The reassuring "no data" (M2).** A broken panel showed "no data" in green. I made missing data grey, and wrote a check that runs every dashboard query in CI and fails on an empty result.

**The alert that could never fire (M3).** My slow-login alert had correct syntax, and Prometheus's config check accepted it. But it joined two series with different labels, so it could never match. A unit test with made-up slow logins showed it. Lesson: a silent alert is either good news or a broken alert, and only a test can tell you which.

**The test that proved less than it said (M3).** My live test killed Keycloak and saw exactly one alert. I first took that as proof that inhibition works. In fact the outage was too short for other alerts to fire. I corrected the comment, stopped the database for four minutes, and saw four alerts fire and one arrive.

**The false alarms after the repair (M3).** The same test looked perfect until I read the receiver's log to the end. When the database came back, two more alerts arrived. The symptoms look back over five minutes, so they outlived the cause that was silencing them. I added a helper alert that stays on for eight minutes after an outage and tells nobody and repeated the outage: this time only the database alert arrived. Lesson: test the recovery, not only the failure.

**The normal Monday that looked like an attack (M4).** I wrote a test saying that a normal simulated week raises no anomaly, and it failed. The rolling z-score compared 8 a.m. with the quiet hours before it. I could have raised the limit until the test passed. Instead I checked more simulated weeks, saw that only this method failed and only in the morning, and let the seasonal baseline decide. Lesson: a failing test may be telling you about your method, not your code.

**The threshold I underestimated (M4).** I had written that my fixed limits miss a night attack of five guesses a minute. The end-to-end test showed a fixed alert arriving 11 seconds before the anomaly alert, because at night a few failures ruin the success rate. I corrected the documents and looked for the attack size where the anomaly detector really adds something. Lesson: test the claim, not only the feature.

**The stopwatch that was wrong (M5).** My tool causes a fault and times the alert. Its first version waited until Prometheus showed no alerts before starting the next fault. In the log I saw "resolved" messages from the last fault arriving in the middle of the next one. Alertmanager still held the old group, and a change to an existing group may wait two minutes instead of ten seconds. My numbers would have been wrong without any error. I now also wait for every "resolved". Lesson: check the measuring tool before you believe the measurement.

**The alert that fired and told nobody (M5).** I cut the link to the database and saw my connection-pool alert firing in Prometheus, but it never reached the receiver. The number of waiting requests rose and fell in waves, because they gave up together. The alert lasted one evaluation, less than Alertmanager's 30 seconds of waiting. Lesson: "fires in Prometheus" and "reaches a person" are two different tests.

**The 300 seconds that did nothing (M6).** My slow-login alert took 364 seconds. I split the time into steps and found that 301 were one setting, `for: 5m`, on a metric that was already averaged over 5 minutes. I cut it to 2 minutes and measured 178 seconds. I also checked an unchanged detector as a control and the normal hours for false alarms. Lesson: measure the parts, not only the whole.

**The zero that did not mean never (M6).** My check for false alarms reported "0 seconds over the limit", and I wrote "not at a single check". Then I reread my script: one isolated check would also have shown as 0. I corrected the text to what the data proves, "never two checks in a row". The conclusion stayed the same, because the alerts need a full minute. Lesson: know what your tool prints in the edge case before you quote it.

**The detector that looked perfect (M7).** An earlier check on clean simulated weeks showed no false alarm for my seasonal method. I did not trust it, because the weeks followed exactly the pattern the method expects. So I added holidays, busy days and mornings with many typing mistakes, and fixed them before looking at any result. Precision was 54%. I published that and not the perfect one. Lesson: a test that cannot fail proves nothing.

**The number that looked too good (M7).** My fixed limits seemed to catch every small attack, although their limit was above the size of those attacks. I suspected a bug in my test and traced single cases. It was real: a second rule, the success rate, catches them when few normal people log in. Lesson: check good surprises as carefully as bad ones.

**The build that failed on a Saturday (M8).** After a change to documents only, my end-to-end check failed: one panel had no data. I could have pressed "run again". Instead I read the log. The panel shows refused requests, and those happen only when a mobile user mistypes. My simulator has 60% less traffic at weekends, so in 90 seconds nobody did. The check now causes one refused request itself, one that creates no login event. Lesson: a test that sometimes fails has a reason, and a rerun hides it.

## Resume bullets
Every number comes from a saved run in `bench/results/monitoring/`. Use three or four.

- **Built a monitoring and anomaly-detection system for a Keycloak login service** with Prometheus, Alertmanager, Grafana, PostgreSQL, Python and Docker Compose; dashboards and 16 alert rules are kept as code and tested end to end in CI.
- **Measured detection time by injecting 9 kinds of faults, 8 runs each:** a service crash is reported in 55 s (median), and tuning cut slow-database detection from 364 s to 178 s.
- **Developed a seasonal anomaly detector (median/MAD)** that found a slow password-guessing attack in 8 of 8 test runs (median 389 s), while fixed thresholds missed all 8.
- **Evaluated the detectors on 200 simulated weeks with 1,400 labelled incidents:** adding anomaly detection raised recall from 51% to 84%, with precision falling from 95% to 54%, so most anomaly alerts are warnings.

**Do not shorten these away:** "simulated" in the last bullet, and the fall in precision. An interviewer who asks about it should hear it from you first.

**Not allowed yet:** anything about false alarms in a real week, or about real users or production.
