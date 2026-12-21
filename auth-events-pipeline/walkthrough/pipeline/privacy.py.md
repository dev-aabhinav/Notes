# `pipeline/privacy.py`

## What this file is for
Replaces two kinds of personal data with **keyed hashes** before anything
reaches the analytics tables: IP addresses, and usernames someone typed that
matched no account (ADR 0020).

**Analogy.** The register shouldn't hold visitors' home addresses. Instead
the office writes a code next to each visit. The same address always gets the
same code, so the warden can still see "this address came 40 times tonight",
but only the office, which holds the codebook (the secret key), could ever
link a code back to an address.

## Concepts (first time they appear)
- **Hash function (SHA-256)**: turns any input into a fixed-size fingerprint;
  the same input always gives the same output, and you can't run it backwards.
- **Why a plain hash isn't enough for IPs**: there are only ~4.3 billion IPv4
  addresses. An attacker can hash every one of them and build a lookup table
  in minutes ("brute-force the input space"). Hashing small input spaces
  (IPs, phone numbers, dates of birth) protects nothing.
- **HMAC (keyed hash)**: `HMAC(key, message)` mixes a secret key into the hash.
  Without the key, the lookup-table attack is impossible; with the same key,
  the output is still deterministic, so grouping and counting still work.
- **Pseudonymisation vs anonymisation**: our hashes are *pseudonymous* (the key
  holder can test a guess), not anonymous. Under GDPR they are still personal
  data; the key must be guarded like a password.
- **Canonical form**: one standard spelling for values that can be written
  several ways (`2001:DB8::1` = `2001:db8:0:0:0:0:0:1`). Hash the canonical form
  or one address will get several hashes.
- **Domain separation**: mixing a "purpose" label into the message so the same
  text hashed for two purposes gives unrelated outputs.
- **`casefold()`**: an aggressive lower-casing meant for caseless comparison
  (handles cases `lower()` misses, like German ß).

## Block by block
- **Module docstring**: names the two identifiers and explains why HMAC, not
  SHA-256. Also why typed usernames matter: people sometimes type their
  *password* into the username box, and that ends up in a `user_not_found`
  event.
- **`HASH_HEX_CHARS = 32`**: keep 16 of the 32 bytes. 128 bits is far beyond
  any collision risk at this scale, and rows and indexes get smaller.
- **`normalise_ip(value)`**: not a string or blank → `None`.
  `ipaddress.ip_address()` validates and parses both IPv4 and IPv6; invalid
  text raises `ValueError` → `None`. IPv4-mapped IPv6 (`::ffff:192.0.2.1`, what
  a dual-stack server may report) becomes plain IPv4. `str(address)` is the
  canonical form. Validation reuses this same function (`invalid_ip` rule), so
  "valid" and "hashable" can never disagree.
- **`keyed_hash(key, purpose, value)`**: message = `purpose + "\x00" + value`.
  The NUL byte separates them unambiguously (no purpose or value contains it).
  `hmac.new(key, message, sha256).hexdigest()[:32]`.
- **`hash_ip`**: canonicalise then hash with purpose `"ip"`; invalid → `None`.
- **`hash_username`**: trim + casefold, then hash with purpose `"username"`.
  Keycloak treats usernames case-insensitively, so `Rohan` and `rohan` must
  count as the same guess in brute-force detection.

## Edge cases and tests (`tests/unit/test_privacy.py`)
| Case | Test |
|---|---|
| Deterministic | `test_same_input_and_key_give_the_same_hash` |
| Fixed length, hex | `test_hash_is_hex_of_fixed_length` |
| Different key → different hash | `test_a_different_key_gives_a_different_hash` |
| Raw IP not visible | `test_the_raw_ip_does_not_appear_in_the_hash` |
| IPv6 spellings, IPv4-mapped, spaces | `test_equivalent_ip_spellings_hash_the_same` (3 cases) |
| None, "", "not-an-ip", "999.1.1.1", 42 | `test_invalid_or_missing_ips_give_none` |
| Case/space-insensitive usernames | `test_usernames_are_case_insensitive_and_trimmed` |
| Purpose separation | `test_purpose_separates_ip_and_username_hashes` |

## What would break if we removed...
- **The key** (plain SHA-256): every IP hash reversible with a precomputed table.
- **Canonicalisation**: one IPv6 attacker written two ways looks like two
  attackers, halving their count in brute-force detection.
- **The purpose label**: a username that happens to look like an IP would hash
  to the same value as that IP: a tiny but needless link between columns.
- **Key rotation caveat**: changing `IP_HASH_KEY` gives every IP a new hash
  from that day on; trends across the rotation break (ADR 0020 consequences).
