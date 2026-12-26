# `eval/collect_incidents.py`

Causes a fault, waits until the running service has opened and investigated an incident, and saves it as a file. So the search can be tested with real evidence, again and again, without waiting for new faults.

**Two folders.** While improving the search question, I looked at the incidents in `development/`. So a good result there proves little: I had seen the exam. Those in `test/` were recorded afterwards, with the code already fixed.

- **`seconds_until_quiet` and `SETTLE`**: first wait until no alert is active, then another minute. *Otherwise* the next alert would belong to the old incident.
- **`resolve_all`** closes the old incidents for the same reason. It writes directly to the database, because these incidents have no real cause to write down and must not become past cases.
- **`with active(fault)`** undoes the fault in any case.
- The faults are only about two minutes apart, so the fifteen minutes of evidence contain traces of the one before. For testing the search this is a harder case. For judging diagnoses (M8) it would be wrong, so `eval/record.py` has a longer gap.
