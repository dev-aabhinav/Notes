# `prometheus/tests/anomaly_alerts_test.yml`

## What this file is for
Checks how findings become alerts. What counts as a finding is tested in Python. The notation `1x10 25x20` is explained in `availability_test.yml.md`.

## The five tests
1. **An attack:** quiet, alert, quiet again. It also checks the full text. The summary must say "at 25", the observed count. *If the two sides of `and` were swapped,* it would say "at 1", and this test would fail.
2. **Seasonal overrules rolling:** for `failed_logins` rolling says yes and seasonal says no, so no alert. For `admin_actions` there is no seasonal opinion, so rolling decides.
3. **A drop without a known cause** must fire.
4. **A drop caused by an outage** must stay quiet. The interesting moment is 12:45: `RecentOutage` has just ended, but the last bad bucket is still the newest. Without the 5-minute look back in the rule, a false alert would come here.
5. **The job itself:** alive but scoring nothing (`AnomalyJobLagging`), then gone (`AnomalyJobDown`). `TargetDown` must not report the same thing a second time.
