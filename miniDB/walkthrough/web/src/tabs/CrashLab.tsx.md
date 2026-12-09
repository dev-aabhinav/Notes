# Walkthrough: `web/src/tabs/CrashLab.tsx` (M8, ADR 0033)
"Crash it" starts a run (`POST /api/crashlab/run`); while it runs the status is polled every 300 ms. Four steps
light up (start, transfers then kill -9, recover in a new process, verify). The verdict shows the total, then the
numbers: transfers committed before the kill, how long the worker ran, recovery time, transactions rolled back,
undo steps, torn tail; then the run's full log. Errors such as "cooling down" (409) appear as messages.
