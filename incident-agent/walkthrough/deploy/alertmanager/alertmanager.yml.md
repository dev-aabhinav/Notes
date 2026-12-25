# `deploy/alertmanager/alertmanager.yml`

Prometheus decides **whether** something is wrong. Alertmanager decides **who hears about it and how often**. It is the ward clerk who does not page the doctor five times for one patient.

- **`group_by: [system]`**: alerts with the same `system` label arrive as one message. A stopped database causes both errors and slow logins, and that should be one incident.
- **`group_wait: 10s`**: after the first alert, wait for related ones. *If 0,* the agent would start with half the picture. *If very long,* every diagnosis would start late.
- **`group_interval: 1m`**: when a new alert joins the group, wait at least this long before sending an update.
- **`repeat_interval: 4h`**: remind people if it is still firing.
- **`receivers`**: `incident-agent` has a name and no address yet. The webhook comes in M3. Until then, alerts are only visible on the page at port 9093.

## Added in M3: `webhook_configs`
- **`send_resolved: true`**: also report when an alert is over.
- **`credentials_file`**: the secret comes from a file, because this configuration is public.
- If the agent does not answer, Alertmanager tries again.
