# `tools/keycloak.py`

"Did anyone change the medication?" Keycloak writes an **admin event** for every change an administrator makes.

- **`grant_type: client_credentials`**: a login without a person. The agent uses its own account, `incident-agent`.
- **Its only right is `view-events`.** With the administrator's password, a mistake in our code could change users.
- **`SAFE_FIELDS`**: an event contains the whole changed object, with the user's email address. We copy three fields. This is an **allow list**. *With a block list* ("everything except email"), every new field in a later Keycloak version would get through.
- **Why only the new value?** Keycloak does not store the old one. The evidence says "requiredActions is now UPDATE_PASSWORD", not what it was before.
- **`summarise`**: fifty users with the same change become one line, `50x, 08:03:12 to 08:03:13: ...`. "Fifty at once" is the important part.
- **`defaultdict(list)`**: a dictionary that creates an empty list for a new key.
- **Filtering by time in Python**: Keycloak's own filter works with dates, and we need minutes.

If Keycloak is down, this check fails. That is a weakness of asking the patient for their own file.
