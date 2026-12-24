# `eval/collect_incidents.py`

Causes a fault, waits until the running service has opened and investigated an incident, and saves it as a file. So the search can be tested with real evidence, again and again, without waiting for new faults.

- **`seconds_until_quiet` and `SETTLE`**: first wait until no alert is active, then another minute. *Otherwise* the next alert would belong to the old incident.
- **`resolve_all`** closes the old incidents for the same reason. It writes directly to the database, because the service has no such function yet (M7).
- **`with active(fault)`** undoes the fault in any case.
- The faults are only about two minutes apart, so the fifteen minutes of evidence contain traces of the one before. For testing the search this is a harder case. For the final evaluation (M8) it would be wrong.
