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
In one transaction: the evidence and the timeline entry. Old evidence is deleted first, because an investigation can be repeated after a crash. *Without that*, the second attempt would fail on evidence E1 that already exists.

## `save_documents` (M4) and `save_diagnosis` (M5)
`save_documents` stores what the search found and which question found it. `save_diagnosis` stores the result. `finish` (M7) sets the mark `investigated_at`, only at the very end.

## `decide` and `resolve` (M7)
The conditions are inside the `UPDATE ... WHERE`: still open, already investigated. *If we asked first and changed afterwards*, two people could close the same incident at the same moment. `rowcount` says whether anything was changed. If not, the API answers 409, "this does not fit the current state". If the service crashes between the steps, the mark is missing and the whole investigation runs again.

## `get_incident`
**`ORDER BY length(ref), ref`**: as text, "E10" comes before "E2". Sorting by length first puts it right.
