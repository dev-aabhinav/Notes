# `app/incidents.py`

The reception desk. It decides whether an ambulance brings a new patient or one who is already here.

## `receive`
For each alert:

1. **Known?** (`update_known`) Then only note the end time.
2. **Already over, and never seen?** Ignore it.
3. **Is there an active incident for this system?** (`find_open`) Join it.
4. Otherwise open a new one.

**`async with conn.transaction()`**: all or nothing. *Without it,* a crash in the middle could leave an incident without its alert.

**`pg_advisory_xact_lock(2)`**: the most important line here. Two messages arrive at the same moment. Both look for an open incident, both find none, both open one. This is a **race condition**. The lock lets one finish first. A test sends eight messages at once.

## `find_open`
"Same system, not resolved, and either changed in the last ten minutes or still has an active alert."

- **Only the ten minutes:** an outage of two hours would be split.
- **Only the active alerts:** an outage that clears for a minute and returns would become two.
- **`%s`**: the values are sent separately from the SQL. *If we put them into the text ourselves,* an alert label could contain SQL. That is **SQL injection**.
- **`make_interval(mins => %s)`**: builds "10 minutes" from a number.

## `attach`
The severity can only go up. An incident with one critical alert stays critical, even if a warning arrives later.

## `save_evidence`
In one transaction: the evidence, the mark `investigated_at` and the timeline entry. Either everything is there or nothing, so "half investigated" cannot exist.

## `get_incident`
**`ORDER BY length(ref), ref`**: as text, "E10" comes before "E2". Sorting by length first puts it right.
