# Walkthrough: `bench/loadtest.sh` (M8)
Starts a fresh Release server (seeds the shared tables), creates a session, then runs the load test through the
real API `runs` times per workload, 31 s apart (the server's cooldown is 30 s), printing each run's totals.
`trap ... EXIT` stops the server and removes its data however the script ends. The Python one-liner formats with
`str.format(**d)`: an f-string with escaped quotes inside the expression is a syntax error before Python 3.12 (the
first version failed that way). Result: `bench/results/loadtest_2026-12-09.md`.
