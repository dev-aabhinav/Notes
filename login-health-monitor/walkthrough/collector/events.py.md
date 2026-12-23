# `collector/events.py`

## What this file is for
Pure functions: event in, record out. No network and no database, so tests are quick and simple. **Hostel:** the clerk's rules for copying a gate entry onto the tally sheet.

## Block by block

**`@dataclass(frozen=True) class Event`**: a small record type. `frozen` means it cannot be changed after creation, which prevents accidental edits.

**`keyed_hash`**: HMAC-SHA256.
- Same input and key give the same output, so we can count per IP without knowing the IP.
- There are only about 4.3 billion IPv4 addresses, so a plain hash could be reversed by trying them all. The key prevents that.
- 16 hex characters are 64 bits. Two of our few hundred addresses sharing a value is practically impossible.

**`from_millis`**: Keycloak sends milliseconds since 1970. We attach UTC at once. *Without a time zone*, the same event could land in a different bucket on another machine.

**`parse_user_event`**
- Keycloak marks failures with a suffix: `LOGIN_ERROR`. We split it into type `LOGIN` and `success=False`, which makes a success rate easy to compute.
- **Unknown accounts:** there is no `userId`, only the typed name. People sometimes type their password into the name box, so we store a hash.
- `raw.get("details", {})`: some events really have no details. `raw["details"]` crashed in my first probe.

**`parse_admin_event`**: admin events have another shape. The user is the admin who acted, not the person edited.

**`id="user:" + ...`**: a prefix, so the two streams can never clash in one ID table.

**`bucket_start`**: divide by 300 seconds, drop the remainder, multiply back. 12:04:59 becomes 12:00, and 12:05:00 stays 12:05.

**`count_events`**: `Counter` counts identical tuples.

**`next_window`**
- Start: last position minus the overlap.
- End: now, or one hour further on, whichever comes first. After a long outage this keeps each step small.
- *If the longest step were shorter than the overlap*, every step would end before it began to make progress, and catching up would never finish.
