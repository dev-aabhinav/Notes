# `simulator/scenarios.py`

## What this file is for
Builds **plans**: lists of timed actions ("at 12.4 s, Meera logs in to the mess
app from her home IP, with one typo first, refreshes twice, logs out"). It
does not contact Keycloak; `runner.py` executes plans.

**Analogy.** The drill coordinator writes the script for the fire drill
("09:02 resident 14 walks to the gate and forgets her pass..."), then hands it
to the volunteers. Writing the script and acting it out are separate jobs, so
the script can be checked on paper first.

**Why split plan and execution?** Planning is a **pure function** of the seed:
no network, no clock. That makes it deterministic and unit-testable in
milliseconds. The messy part (HTTP, timing, threads) is isolated in the runner.

## Concepts
- **Poisson process.** The standard model for independent arrivals (people at a
  gate, requests to a server). The gaps between arrivals follow an
  **exponential distribution** with mean `60 / per_minute` seconds.
  `rng.expovariate(rate_per_second)` draws one gap. Result: random-looking
  traffic that averages the requested rate but has natural bursts and lulls,
  unlike a fixed "one every 3 seconds" ticker.
- **`Literal[...]` type**: `AdminKind` can only be one of six strings; mypy flags
  a typo like `"disable_usr"`.
- **Union type alias**: `Action = Visit | AdminAction`.

## Block by block
- **Constants**: the three end-user clients, the three optional roles, the three
  staff usernames (matching the realm file).
- **`Visit`**: one person's session. `wrong_passwords` failed attempts first;
  `succeeds` says whether the real password follows; then `refreshes` and
  maybe `logs_out`.
- **`AdminAction`**: staff member, kind, target resident, optional role.
- **`_poisson_times`**: returns arrival times in `[0, duration)`. Rounded to
  milliseconds so plans print cleanly. Rate ≤ 0 → no arrivals (used by `quiet`
  for admin).
- **`_random_visit`**: picks a person, home IP 80% / mobile 20%, a client, a
  refresh count (weighted 0-3), logout 50%. Then the outcome:
  - 1%: unknown username (`person.username + "x"`) → `LOGIN_ERROR`
    `user_not_found`, with **no userId** in the event. Exercises the
    "valid user reference" validation rule in M3.
  - 2%: gives up after 2-3 wrong passwords.
  - 8%: 1-2 typos, then success.
  - otherwise: clean login.
  These percentages are **design choices** to exercise every path, not
  real-world statistics (said explicitly in ADR 0016).
- **`_random_admin`**: random staff member and kind (weighted); `create_user`
  uses a guaranteed-new person; role kinds get a role.
- **`plan_normal`**: Poisson visits + Poisson admin changes (default 0.3/min),
  newcomers made with `taken=` existing usernames, all sorted by time.
- **`plan_spike`**: normal at 10× the rate.
- **`plan_quiet`**: 1 visit/min, no admin.
- **`plan_brute_force`**: one target, one attacker IP, `attempts` wrong passwords
  spread over `duration_s` (each at its slot start plus jitter), optionally a
  final success: "an attacker got in", the most important thing to detect.
- **`plan_admin`**: `count` admin changes, `gap_s` apart.

## Edge cases and tests
| Case | Test |
|---|---|
| Same seed, same plan | `test_same_seed_gives_the_same_plan` |
| Sorted, inside duration, contains typos, give-ups and admin | `test_normal_plan_is_sorted_within_duration_and_has_a_mix` (the count bound 1000-1400 is more than 6 standard deviations wide around the mean 1200, so it can't flake) |
| Spike > 5× normal | `test_spike_is_several_times_busier_than_normal` |
| Quiet: few visits, no admin | `test_quiet_night_has_few_visits_and_no_admin` |
| Brute force: 1 account, 1 attacker IP, all failures, within 60 s | `test_brute_force_targets_one_account_from_one_attacker_ip` |
| Brute force ending in success | `test_brute_force_can_end_with_a_success` |
| Admin plan never re-creates existing users; role kinds have roles | `test_admin_plan_creates_only_new_usernames_and_sets_roles` |
| Every CLI mode builds a non-empty plan | `test_every_cli_mode_builds_a_plan` |
