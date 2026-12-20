# `bench/cmd/loadseed/main_test.go`

## What this file is for (plain English first)
Checks the **"rehearsal theatre only" lock** on the seeder: it must accept
databases named `...loadtest...` and refuse anything else, including a
real database on a host that happens to be called `loadtest.example.com`.

## Concepts introduced here
- **Table-driven test** with a map from input to expected result.
- **Testing the dangerous edge**: the case that matters most is the
  near-miss (host name contains "loadtest", database does not).

## Block by block
One loop over six DSNs; `(err == nil) != ok` flags any mismatch.

## What would break if removed
Nothing immediately; a later edit to the guard (say, checking the whole
URL) could let fixture rows into a real database without any test failing.
