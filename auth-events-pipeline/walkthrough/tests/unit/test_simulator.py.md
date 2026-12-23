# `tests/unit/test_simulator.py`

## What this file is for
Unit tests for the simulator's identities, plans and runner: 21 tests (one is
parametrized over the 5 modes), no Keycloak needed. The per-test explanations
are in the walkthroughs of `identity.py`, `scenarios.py` and `runner.py` (each
has an "Edge cases and tests" table). This page covers the techniques.

## Techniques used
- **Testing properties, not exact outputs.** For random plans the tests check
  *shapes*: sorted, within the duration, one attacker IP, counts within a wide
  band. Exact snapshots would break on any harmless change to the planner.
- **Statistical bounds that cannot flake.** A Poisson count with mean 1200 has
  standard deviation √1200 ≈ 35. The band 1000-1400 is more than 6 standard
  deviations wide on each side, and the seed is fixed anyway, so it's
  deterministic *and* would still hold for other seeds.
- **Checking IPs properly**: `ipaddress.ip_address(ip) in ip_network(...)` instead
  of string prefixes, which can be fooled (`"192.0.2.1"` vs `"192.0.21.1"`).
- **A fake implementing the `Protocol`.** `FakeApi` records calls and simulates
  rules (right password, disabled users, existing users). It's small enough to
  be obviously correct, which a fake must be.
- **Subclassing a fake to inject a failure** (`Broken.refresh` raises) to prove
  error handling.
- **Frozen time**: `sleep=lambda s: None, clock=lambda: 0.0` runs any plan
  instantly; `sleep=slept.append` records requested waits to assert on them.
- **`workers=1`** in runner tests so actions run in a predictable order and
  call-order assertions are reliable.
- **`@pytest.mark.parametrize("mode", MODES)`**: reuses the CLI's own list, so a
  new mode is tested automatically.

## M7 (added 2026-12-23)
`test_spray_tries_one_wrong_password_on_many_accounts_from_one_ip`, with
seed 5, 15 accounts and 120 s, checks:
- 15 visits;
- 15 distinct usernames (every account once);
- one IP, which is one of the `ATTACKER_IPS`;
- every visit fails with exactly one wrong password;
- all of them start inside the duration.
