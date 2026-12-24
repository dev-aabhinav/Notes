# `deploy/alloy/config.alloy`

Alloy collects logs. The file describes a pipeline: each block has an output that the next one uses.

1. **`discovery.docker`** asks Docker for the running containers.
2. **`discovery.relabel`** filters and labels them.
   - The first rule joins two Docker labels with `;`, giving `incident-agent;keycloak`, and keeps only the two watched services. *If removed,* the simulator's and Toxiproxy's logs would reach Loki and reveal the fault (ADR 0019).
   - The second copies the Compose service name to `service`. `__meta_...` labels exist only during this step and are then dropped, so what you want to keep must be copied.
3. **`loki.source.docker`** reads the logs of those containers.
4. **`loki.process`** finds the log level. Each `stage.match` handles one format:
   - **`stage.drop`** comes first and throws away lines older than five minutes (added in M4). After a container restart, Alloy reads the whole old log again. *Without this*, a restarted database set off "log flood", because the lines of a flood 25 minutes earlier were counted a second time. A live test found this by chance, right after a fault run.
   - Keycloak writes JSON, so `stage.json` reads the field `level`.
   - PostgreSQL writes text such as `2026-01-01 10:00:00 UTC [42] ERROR:  ...`, so a pattern finds the word after the process number. Backslashes are doubled because the pattern is inside a string.
   - `stage.labels` turns the found value into a label.
   - `stage.metrics` (added in M2) counts every line. Prometheus reads the counter for the alert `LogVolumeHigh`.
5. **`loki.write`** sends everything to Loki.

## Why user names must not become labels
Loki stores each combination of labels as its own **stream**. Two services with six levels make about twelve streams. With a user name as a label there would be hundreds, and with IP addresses during an attack, thousands. This is called **high cardinality**, and it makes Loki slow. The name is still in the log line and can be searched.
