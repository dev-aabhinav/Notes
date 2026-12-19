# `deploy/keycloak/demo-realm.json`

## What this file is for
The complete configuration of the `demo` realm, imported when Keycloak starts
for the first time: event settings, roles, client applications, the pipeline's
service account and three fake staff members. Configuration as code: anyone
starting the stack gets the same realm, no clicking.

**Analogy.** The hostel's rule book handed to the guard on day one: which
entries to write in the logbook, how long to keep pages, which doors exist,
and which staff hold which keys.

## Keycloak concepts
- **Realm**: an isolated tenant: its own users, clients, roles, settings.
  `master` is Keycloak's admin realm; we never put residents there.
- **Client**: an application that asks Keycloak to log users in or for tokens.
  - **Public client**: can't keep a secret (a mobile app, a kiosk); identifies
    itself by `clientId` only.
  - **Confidential client**: has a secret; used by servers.
- **Grant (flow)**: how a client gets a token.
  - **Authorization code** (`standardFlowEnabled`): the browser redirect flow
    real web apps use.
  - **Password grant / ROPC** (`directAccessGrantsEnabled`): the app sends the
    username and password straight to the token endpoint. Discouraged for real
    apps; used here by the simulator (ADR 0016).
  - **Client credentials** (`serviceAccountsEnabled`): a confidential client
    authenticates as *itself* (no user). This is what the pipeline uses.
- **Role**: a named permission. **Realm roles** belong to the realm
  (`night-pass`); **client roles** belong to a client. `realm-management` is
  the built-in client whose roles control the Admin API (`view-events`,
  `view-users`, `manage-users`, ...).
- **Composite role**: a role that includes other roles.
- **Client scope**: a bundle of claims/audiences added to tokens.

## Block by block

### Realm basics
- `"sslRequired": "none"`: Keycloak normally demands HTTPS for requests from
  non-private IP addresses. Because we fake public-looking IPs with
  `X-Forwarded-For` (they're documentation ranges, which Keycloak treats as
  external), it would refuse every simulator login with "HTTPS required".
  Local demo only.
- `"registrationAllowed": false`: users are created only by the simulator/admins.
- `"bruteForceProtected": false`: Keycloak's own lockout is off on purpose:
  we want the brute-force pattern to reach the data, where the pipeline detects
  it (M7). In production you'd turn it on.
- `accessTokenLifespan: 300` (5 minutes), `ssoSessionIdleTimeout: 1800`.

### Event settings (the core of this project)
- `"eventsEnabled": true`: store **user events** in the database (otherwise they
  only go to the log).
- `"eventsExpiration": 604800`: delete stored user events after 7 days
  (seconds). This is a hard limit for backfills: older events no longer exist in
  Keycloak.
- `"eventsListeners": ["jboss-logging"]`: also write each event to Keycloak's
  log (the `WARN type="LOGIN_ERROR"` lines you see in `docker compose logs`).
- `"enabledEventTypes"`: which types are stored. An explicit list makes it
  obvious what we collect: login, refresh, logout, code-to-token and client login,
  each with its `_ERROR` twin.
- `"adminEventsEnabled": true` and `"adminEventsDetailsEnabled": true`: store
  admin events, **with representation** (the JSON of the changed object).
- `"attributes": {"adminEventsExpiration": "604800"}`: admin event expiry is a
  realm attribute (string), not a top-level field. Verified by reading the realm
  back through the API.

### Roles
`resident` plus three optional roles the admin scenario grants and revokes.
`default-roles-demo` is a composite including `resident`, and `defaultRole`
points at it, so every new user automatically becomes a resident.

### Clients
- `hostel-portal`, `mess-app`, `library-kiosk`: public clients with the
  password grant enabled, so the simulator can log users in through them.
  Different clients show up as `clientId` in events: "which app had the
  failures?"
- `pipeline-extractor`: confidential, `serviceAccountsEnabled`, no user-facing
  flows.
  - `"secret": "${PIPELINE_CLIENT_SECRET}"`: a **placeholder** Keycloak replaces
    from its environment during import. The real secret lives only in `.env`.
  - `"defaultClientScopes": [..., "kc-admin-api"]`: **added after a real 401.**
    Since the fix for CVE-2026-19688, the Admin API accepts only tokens that
    carry the `kc-admin-api` scope (it adds the Admin API as an audience). With
    the right roles but without this scope, every Admin API call returned
    `401 Unauthorized`. Built-in `admin-cli` already has it, which is why the
    simulator's staff calls worked and confused the diagnosis at first.

### Users
- `service-account-pipeline-extractor`: the user Keycloak creates behind a
  service-account client. Listing it here lets us give it client roles:
  `realm-management` → `view-events`, `view-users`. **Least privilege**: it can
  read events and users, nothing else.
- `warden-a`, `warden-b`, `night-supervisor`: fake staff with `manage-users`,
  `view-users`, `query-users`, `view-realm`. Their password comes from the
  `${SIM_STAFF_PASSWORD}` placeholder. They have email/first/last name because
  Keycloak's user profile requires them; without them a login fails with
  "Account is not fully set up".

## What would break if we removed...
- **`eventsEnabled`**: nothing stored; the API returns empty lists.
- **`adminEventsDetailsEnabled`**: admin events without `representation`; we
  couldn't tell what changed.
- **`kc-admin-api` scope**: the pipeline's every API call returns 401.
- **`sslRequired: none`**: all simulator logins fail ("HTTPS required").
- **The placeholders** (writing secrets inline): secrets in a public git repo.
