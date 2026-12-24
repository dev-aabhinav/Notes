# `deploy/loki/loki.yml`

Loki stores logs. It indexes only the **labels** (`service`, `level`), not the words in each line. That makes it small and cheap. Searching for text reads the matching lines one by one, which is fine for 15 minutes of logs.

- **`auth_enabled: false`**: no login. Safe only because the port is bound to `127.0.0.1`.
- **`replication_factor: 1`** and **`kvstore: inmemory`**: Loki is built to run as many copies that share their state. We have one, so nothing needs sharing.
- **`schema_config`**: the storage format. `from` is the date from which it applies. To change formats later, you *add* an entry with a new date. *If you edited this one,* old logs could become unreadable.
- **`compactor` with `retention_enabled: true`**: deletes old logs. *If removed,* `retention_period` would do nothing and the disk would fill slowly.
- **`discover_service_name: []`**: stops Loki from adding its own `service_name` label with the same content as ours.
- **`reporting_enabled: false`**: sends no usage statistics.

## LogQL in one minute
```
{service="keycloak", level="ERROR"} |= "timeout"
```
The part in braces picks streams by label, and is fast. `|=` keeps lines that contain the text, and reads every line. `|~` does the same with a pattern.
