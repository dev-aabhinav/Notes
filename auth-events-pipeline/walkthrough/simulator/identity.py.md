# `simulator/identity.py`

## What this file is for
Makes fake residents: name, username, email, a home IP and a mobile IP. It
guarantees nothing refers to a real person or a real machine.

**Analogy.** Printing pretend ID cards for a fire drill: invented names, an
address on a street that doesn't exist, so nobody can mistake the drill for
real records.

## Why each "fake" is really fake
- **Names**: random pairs from two short lists of common given names and
  surnames. A common first name + common surname + random number is not anyone
  in particular.
- **Email domain `hostel.example`**: `.example` is reserved by **RFC 2606** for
  documentation; it can never be registered, so no mail can reach anyone.
- **IP addresses**: only from the three blocks **RFC 5737** reserves for
  documentation (`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`,
  "TEST-NET-1/2/3"). They're never assigned to real hosts. This matters
  because IPs are personal data under privacy law (GDPR).

## Block by block
- **Constants.** `FIRST_NAMES`, `LAST_NAMES` with `# fmt: skip` so the formatter
  keeps them compact. `HOME_PREFIXES` (TEST-NET-2/3), `MOBILE_PREFIX`
  (TEST-NET-1). `ATTACKER_IPS = 203.0.113.250-254`, kept out of the home range
  (homes use hosts 1-249) so attack traffic is recognisable when checking
  results. `STAFF_OFFICE_IP` for admin actions.
- **`Resident` dataclass (frozen).** `email` is a `@property` computed from the
  username, so it can never disagree with it.
- **`make_residents(count, seed, taken)`**:
  - `rng = random.Random(seed)`: a **private random generator**. Using the
    global `random` module would make results depend on whatever else called
    `random` before. Same seed → same residents, every time, on every machine.
    That's what makes tests and benchmarks repeatable.
  - `used = set(taken or ())`: names already in use; `taken` lets the admin
    scenario create *new* people without clashing with existing ones.
  - The `while` loop draws until it has `count` unique usernames; a repeat is
    skipped with `continue`.
  - `.lower()`: Keycloak stores usernames in lower case; generating them lower
    case avoids "created `Aarav.Das4`, can't find `Aarav.Das4`" surprises.

## Edge cases and tests (`tests/unit/test_simulator.py`)
| Case | Test |
|---|---|
| Same seed → identical list; different seed → different | `test_residents_are_deterministic_and_unique` |
| Every IP is in a documentation range; email domain; no home IP is an attacker IP | `test_residents_use_only_reserved_ips_and_email_domain` (uses Python's `ipaddress` module to check membership properly) |
| `taken` names never reused | `test_taken_usernames_are_never_reused` |

## Known limit
With 24 × 16 names × 99 numbers there are ~38,000 usernames. Asking for far more
would make the loop slow and eventually endless. The simulator uses 60.
