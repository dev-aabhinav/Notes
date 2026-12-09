# Walkthrough: `server/src/visitors.cpp` (M7)

## `TakeToken` (line 12): the token bucket
A bucket holds up to `burst` (20) tokens and refills at `rate` (10 per second). Each request takes one;
an empty bucket means 429.
```
tokens = min(burst, tokens + seconds_since_last * rate)
if tokens < 1: refuse
tokens -= 1
```
Refilling is computed lazily on each call, so no timer is needed. A new visitor starts with a full bucket
(`tokens_ = -1` means "not initialised yet", line 15). The effect: short bursts of up to 20 requests pass
(the dashboard loads several views at once), but the long-run average is capped at 10 per second.

## `RandomHex` (line 39)
`std::random_device` reads the operating system's cryptographic random source (`/dev/urandom` via
`getrandom` on Linux). `static thread_local`: one device per thread, created once, never shared, so no
locking. Each byte is printed as two hex digits.
**Why not `std::mt19937`?** It is a fast *pseudo*-random generator: after seeing 624 outputs anyone can
predict the rest. Fine for simulations, wrong for tokens.

## Constructor (line 53)
1. Drop every `v_` table: they belong to visitors of a previous run, whose tokens no longer exist.
2. Start the sweeper thread unless `sweep_interval` is 0 (tests call `Sweep()` themselves).
   The loop `while (!stop_cv_.wait_for(lock, interval, [this] { return stop_; }))` sleeps for the interval
   but wakes at once when the destructor sets `stop_`. The lock is released while sweeping (line 62), so
   the destructor never waits a whole sweep to set the flag. Exceptions are caught and printed: an
   uncaught exception in a thread terminates the whole server.

## Destructor (line 75)
Set `stop_` under the mutex, notify, join. Setting the flag *under the mutex* matters: otherwise the
sweeper could check `stop_` (false), then the destructor sets it and notifies, then the sweeper starts
waiting, and it would sleep a full interval (a "lost wake-up").

## `Create` (line 85)
1. Sliding window per address: drop timestamps older than the window, refuse at 10.
2. Refuse beyond 200 visitors.
3. Draw a prefix (line 104), **again if it is in use** (`PrefixInUse`, line 121: a live visitor has it, or a
   table name starts with it, e.g. an expired visitor's tables not yet dropped). Added while writing these
   notes: 32 bits make a clash unlikely (about 5 in a million with 200 visitors), but a clash would put two
   visitors in one namespace, which must be impossible, not just unlikely.
4. Build the visitor's `Session` with its `SessionPolicy` (read-only shared tables, limits, timeout).
5. Draw the 128-bit token and register it.

## `Find` (line 132)
Lookup under the mutex; returns a `shared_ptr` (a copy, so the caller holds a reference).

## `Sweep` (line 158)
Under the manager's mutex, only *collect*:
- visitors idle past `idle_timeout`: removed from the map at once (nobody can `Find` them any more);
- visitors idle past `txn_idle_timeout`: candidates for rollback;
- addresses whose last session creation is older than the window are erased (line 178). Without this
  (as first written) the map kept one entry per address ever seen: a slow memory leak on a public server.

Then, **outside** the manager's mutex (line 184 on):
- idle transactions: `try_to_lock` the visitor's mutex. If a request is running right now, the visitor is
  not idle: skip.
- expired visitors: *wait* for the visitor's mutex (a request that found the visitor just before it was
  removed finishes first), destroy the session (its destructor aborts an open transaction), drop the tables.

**Why outside the manager's mutex?** Dropping a table waits for an X lock and writes to the log. Holding the
manager's mutex during that would block every other visitor's `Find`, i.e. the whole API.

## C++ features first used here
- **`std::unique_lock` with `std::try_to_lock`**: tries to lock; `owns_lock()` says whether it worked.
  Unlike `lock_guard`, a `unique_lock` may or may not own the mutex, and unlocks only if it does.
- **`static thread_local` local variable**: one per thread, initialised on that thread's first call.

## Edge cases
- A request races with expiry: `Find` succeeded, then the sweeper removed the visitor. The request still
  holds the `shared_ptr` and the mutex; the sweeper waits for it, then drops the tables. The *next* request
  with that token gets 401.
- The server restarts: all tokens are invalid (401), all `v_` tables are dropped at startup.
- Many sessions from one address behind a NAT (a school network): they share the 10-per-minute limit.

## Tests
`IdleVisitorsAreSweptAndTheirTablesDropped` (expiry drops tables, per-address limit, 50 visitors get 50
distinct prefixes) and `RateLimiterForgetsOldAddresses` (20 addresses tracked, 0 after the window). The
second was checked by mutation: without the erase on line 178 it fails.
