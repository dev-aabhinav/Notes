# `keycloak/demo-realm.json`

## What this file is for
Everything Keycloak should know at first start. **Hostel:** the building's rule book: who has which key, and what gets written in the register.

## Concepts
- **Realm:** a separate world of users and settings.
- **Client:** an application that uses Keycloak.
- **Public client:** runs on a user's device and cannot keep a secret. **Confidential client:** runs on a server and has one.
- **Service account:** lets a program log in as itself, with no human user.

## Block by block

**`sslRequired: "none"`**: demo only. By default Keycloak demands HTTPS for public IP addresses. Our fake users have public-looking addresses, so logins failed with "HTTPS required".

**`bruteForceProtected: false`**: Keycloak can lock accounts after repeated failures. It is off so attacks stay visible in M5. In production, turn it on.

**`enabledEventTypes`**: which events are stored.
- `REFRESH_TOKEN` is **not** in the default list. Leaving it out would silently give us zero token refreshes.
- Service-account logins are left out on purpose. Otherwise the collector's own logins would appear in the data it measures.

**`eventsExpiration: 1209600`**: 14 days in seconds. The collector can recover from any outage shorter than this.

**`web-app`**: browser login only, with PKCE required (`S256`). **`mobile-app`**: may send a password directly.

**`collector` and `simulator`**: each has one permission.
- `clientRoles` gives the role to the service account. `clientScopeMappings` allows the role into its token. Because `fullScopeAllowed` is false, **both** are needed.
- If the collector's secret leaks, the thief can read events but not change users.

**`defaultClientScopes: [..., "kc-admin-api"]`**: found the hard way. The token had the right role, yet the Admin API answered 401. Recent Keycloak versions also check that a token was *issued for* the Admin API, and this scope marks it so. The check can be switched off, but Keycloak strongly discourages that.

**`"${COLLECTOR_CLIENT_SECRET}"`**: filled in from the environment at import, so no secret is in git.
