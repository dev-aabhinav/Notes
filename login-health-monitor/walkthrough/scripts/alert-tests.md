# `scripts/inhibition_test.sh` and `scripts/alert_test.sh`

## `inhibition_test.sh`: seconds, no stack needed
Starts a temporary Alertmanager with our real config, adds made-up alerts and asks which would still be sent.
- **`amtool`** is Alertmanager's own command-line tool, included in its image.
- **`trap ... EXIT`**: remove the temporary server even when a check fails.
- **The last case matters**: Keycloak, the collector and a target fail together, and all three must be reported. Inhibition that hides too much is worse than none.
- **Proof that it can fail:** I removed one name from the config and the test reported it.

## `alert_test.sh`: minutes, needs the running stack
Kills Keycloak, waits for `KeycloakDown`, starts Keycloak, waits for "resolved", and fails if anything else arrived.
- **`kill`, not `stop`**: a crash gives no time to say goodbye.
- **`started`**: counts old alerts first, so only new ones are checked.
- **`trap`**: Keycloak is started again even if the test fails.
- **It does not prove inhibition.** Keycloak is down for under a minute, too short for symptoms to fire. My first comment in the script claimed it did; I corrected it and wrote the other test.
- In CI it has its own job with normal traffic. The other job sends so many logins that `ManyFailedLogins` would fire, and rightly so.
