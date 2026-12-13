# `groundcheck/evaluation/splits.py`: deterministic sampling and manifest files

## What this file is for
**Analogy.** Choosing which old drafts go into the practice pile and the sealed pile, by a written, repeatable procedure, and writing the list of chosen draft numbers into a ledger that is kept forever.

**Technical.** `proportional_counts` (how many to take per stratum), `sample_per_stratum` (seeded random choice per stratum) and JSON/JSONL helpers used for manifests and results.

## Concepts
- **Manifest:** a list of exactly which examples are in a split. We commit manifests, not data. Anyone with the pinned raw files reproduces the identical evaluation set.
- **JSONL:** one JSON object per line. Easy to append, stream and diff line by line in git.
- **Seeded randomness:** `random.Random(seed)` is a private random generator; the same seed gives the same sequence on every machine. Using a private generator (not the global `random`) means no other code can disturb it.
- **Largest-remainder rounding:** splitting 10 items 60/40 is easy, but splitting 2 items across 3 equal strata gives 0.67 each. Taking the integer parts (0, 0, 0) and handing the leftovers to the largest fractional parts guarantees the counts sum exactly to n.

## Block by block
- `TypeVar("T")` makes `sample_per_stratum` *generic*: it works on any item type and mypy knows the output has the same type as the input (like a C++ template `template<class T>`).
- `proportional_counts`: computes exact shares, floors them, then gives +1 to the strata with the largest remainders (ties broken by name, so it is deterministic). Raises if asked for more than exist.
- `sample_per_stratum(items, stratum, item_id, counts, seed)`:
  - **sorts items by id before sampling**: the result depends only on the data and the seed, never on file order (tested by feeding the list reversed);
  - groups by stratum, then `rng.sample(pool, k)` (without replacement) per stratum in sorted stratum order;
  - returns the sample sorted by id, so manifests are stable and diff cleanly.
- `write_jsonl`: `sort_keys=True` and `ensure_ascii=False` give identical bytes for identical content and keep non-English characters readable.
- `write_json`: same idea, pretty-printed (used for `run.json`, `*.meta.json`, configs).

## Tests (`tests/test_splits.py`)
Counts sum to n; oversampling raises; same seed → same sample regardless of input order; different seeds → different samples; asking a stratum for too many raises; JSONL round trip with a non-ASCII character and sorted keys.
