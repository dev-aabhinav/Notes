# `scripts/build_realm.py` and `deploy/keycloak/demo-realm.json`

A **realm** is a separate space in Keycloak with its own users, applications and settings. Keycloak imports this file on the first start.

The JSON file is **generated**. Fifty users written by hand would drift away from the list the simulator uses. Both come from `simulator/people.py`, and a test fails if the file is out of date.

- **`"secret": "${DEMO_CLIENT_SECRET}"`**: Keycloak fills this in from an environment variable during import, so the public repo contains no password. In the Python file it is an ordinary string and not an f-string, so Python leaves it alone.
- **`eventsEnabled`**: record logins and failed logins with user and IP.
- **`adminEventsEnabled` and `adminEventsDetailsEnabled`**: record who changed which setting, and the new content. The "bad admin change" fault can only be diagnosed through these.
- **`bruteForceProtected: False`**: Keycloak could lock an attacked account by itself. It is off so that the attack stays visible. In production it should be on.
- **`sslRequired: "none"`**: allows plain HTTP. For the demo only.
- **`directAccessGrantsEnabled: True`**: allows login with one request (ADR 0022).
- **`fullScopeAllowed: False`**: with the old default, Keycloak wrote a warning on **every login**. The first run had 94 of those warnings and almost nothing else. An agent reading capped logs would have seen only noise.
- **`json.dumps(..., indent=2)`**: readable, so a change shows clearly in git.

## Added in M3: the agent's own account
- **`serviceAccountsEnabled: True`**: the client `incident-agent` can log in as itself, without a person.
- **`clientRoles: {"realm-management": ["view-events"]}`**: the only right it has.
- **`clientScopeMappings`**: a right must be granted **and** allowed into the token, because `fullScopeAllowed` is off.
- **`defaultClientScopes`** with `kc-admin-api`: marks the token as meant for the admin API. *Without it,* Keycloak answers 401, although the right is there.
