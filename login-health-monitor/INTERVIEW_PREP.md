# Interview prep

Grows with each milestone. **Only claim what is built.** After M1 that means: Keycloak, realistic synthetic traffic, an event collector that counts exactly, live metrics, three dashboards, one tested alert rule, and CI that runs the whole stack. Alert routing and anomaly detection do not exist yet.

## The why
Login systems tend to fail quietly. A slow database, an attack at night or a creeping error rate may go unnoticed until users complain. I wanted to detect these automatically, measure how fast, and find out when a fixed threshold is enough and when it is not.

## 30 seconds
"I'm building a monitoring layer for a login system based on Keycloak. It has two paths. Fixed thresholds on live metrics catch clear failures fast. Anomaly detection on event data catches things that are only strange for that hour, like 40 failed logins at 3 a.m. Then I inject real faults and measure how long each path takes to notice."

## 2 minutes
Add these points:
1. **Why two data sources.** Keycloak's metric counts failures but has no user or IP. The events API has both. I found this by testing it, not by assuming.
2. **Why not put users in metric labels.** Each user would create new time series, which Prometheus handles badly.
3. **Why two baselines.** A rolling window is surprised every morning; a seasonal one needs weeks of history. I compare them on labelled data.
4. **Honesty.** Traffic is synthetic, and every number comes from a saved run.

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

## Resume bullets
Not written yet. Measured so far (M6): 55 s median for a Keycloak crash, 364 → 178 s for a slow database, 8 of 8 against 0 of 8 for the slow attack. M7 adds, on **simulated** weeks: recall 51% with fixed limits, 84% with anomaly detection added, at 54% precision; and 0.047 cores and 685 MB for the monitoring.

## Still to write
The 10-minute version, the demo script and the full set of 50 questions. For now, use the 10 in `milestones/M0-summary.md`.
