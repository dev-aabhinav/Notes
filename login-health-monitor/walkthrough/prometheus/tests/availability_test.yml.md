# `prometheus/tests/availability_test.yml`

## What this file is for
Unit tests for the alert. promtool replays invented samples through the real rule. **Hostel:** testing the bell with a pretend emergency.

## Line by line

**`rule_files: ../rules/availability.yml`**: the real rule file, not a copy, so the test can never drift from it.

**`evaluation_interval: 15s`**: same as production.

**Test 1, `values: "1 1 0x10"`**
- One value per 15 seconds. `0x10` means 0, then repeated 10 more times.

| Time | 0s | 15s | 30s | 45s | 60s | 75s | 90s |
|---|---|---|---|---|---|---|---|
| `up` | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| State | inactive | inactive | pending | pending | pending | pending | **firing** |

- At 75s the target has been down for 45s, so we expect no alert: `exp_alerts: []`.
- At 90s it has been down for exactly 60s, so we expect one, with these exact labels and text.
- Checking **both sides of the boundary** is what makes the test useful. Testing only "it fires eventually" would still pass with `for: 10s`.

**Test 2, `"1 0 0 1x10"`**: down for two samples, then back. It must never fire. This proves that `for:` filters out blips.

## Proof that the test works
I changed `for: 1m` to `for: 30s` and ran the checks: the test failed, because the alert fired at 75s when none was expected. A test that has never failed has not proved much.

## What it does not prove
That Keycloak really exposes the metric, or that 1 minute is the right value. Fault injection (M5 and M6) covers those.
