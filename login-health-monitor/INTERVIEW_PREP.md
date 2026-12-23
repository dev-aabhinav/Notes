# Interview prep

Grows with each milestone. **Only claim what is built.** After M0 that means the design, a tested alert rule and CI.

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

## Resume bullets
None yet. They will be built only from measured results (M6 and M7).

## Still to write
The 10-minute version, the demo script and the full set of 50 questions. For now, use the 10 in `milestones/M0-summary.md`.
