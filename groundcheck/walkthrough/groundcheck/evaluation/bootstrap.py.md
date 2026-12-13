# `groundcheck/evaluation/bootstrap.py`: error bars for every number

## What this file is for
**Analogy.** We tested the fact-checker on 2,000 old drafts and it scored 0.33. If we had pulled a *different* 2,000 drafts from the archive, it might have scored 0.31 or 0.35. How much could the score move just from which drafts we happened to pick? The bootstrap answers that without needing more drafts: it re-shuffles the drafts we already have, many times, and watches how much the score moves.

**Technical.** `bootstrap(metrics, groups, ...)` returns, for every metric, the value on the real data and a 95% **confidence interval** (CI) computed by the percentile bootstrap, resampling whole *groups* of related examples.

## Concepts from first principles

### Why a single number is not enough
An evaluation set is a *sample* from a much larger world of possible claims. The score on it is an estimate of the "true" score. Without an interval you cannot tell whether verifier A at 0.71 really beats verifier B at 0.69, or whether that gap is just luck of the sample.

### Confidence interval
A range built so that, if we repeated the whole procedure on many fresh samples, about 95% of the ranges would contain the true value. Practical reading: "the true macro-F1 is plausibly anywhere in [0.316, 0.350]". If two verifiers' intervals overlap heavily, do not claim one is better. (Strictly, comparing two systems is best done by bootstrapping their *difference* on the same resamples; we can add that when comparing verifiers in M4.)

### The bootstrap
1. Draw n examples from our n examples **with replacement** (some appear twice, some not at all). This is one "alternative test set".
2. Compute the metric on it.
3. Repeat 1,000 times → 1,000 metric values.
4. The middle 95% of those values (2.5th to 97.5th percentile) is the interval.

Why this works: the data we have is our best picture of the population, so sampling from it imitates sampling from the population.

### Group (cluster) bootstrap
A RAGTruth answer contributes ~7 sentences, and they are **not independent**: a model that rambles hallucinates in several sentences of the same answer. Resampling single sentences would pretend we have 2,976 independent pieces of evidence when we really have about 450 answers, so the interval would come out **too narrow** (overconfident). Instead we resample whole answers and keep all their sentences together. For FEVER each claim is its own group, which reduces to the ordinary bootstrap.

### Fixed seed
`np.random.default_rng(seed)` makes the "random" draws identical on every run, so the same predictions always produce the same interval: results are reproducible and diffs in git mean something.

## Block by block
- `group_indices(groups)`: builds a dict from group name to the list of positions with that name, in first-seen order, and converts each list to a NumPy array. `positions.setdefault(group, []).append(i)` means "get the list for this key, creating an empty one if missing, then append".
- `class Interval(NamedTuple)`: a tiny immutable record with named fields `value`, `low`, `high` (like a C++ struct with `const` members). It also unpacks like a tuple.
- `bootstrap(...)`:
  - `point = metrics(np.concatenate(clusters))`: the metric on the real data (all groups once).
  - Each resample: `rng.integers(0, len(clusters), size=len(clusters))` picks group numbers with replacement; `np.concatenate([clusters[c] for c in chosen])` collects all example positions of the chosen groups (positions can repeat, which is exactly what "with replacement" means).
  - **All metrics are computed on the same resamples** (the callback returns a dict). That is faster and keeps intervals consistent with each other.
  - `np.percentile(samples, [2.5, 97.5])` gives the bounds.
  - Empty input raises `ValueError` instead of returning nonsense.

## Tests (`tests/test_bootstrap.py`)
| Test | Proves |
|---|---|
| `test_group_indices_keep_first_seen_order` | Grouping logic. |
| `test_interval_contains_point_and_is_reproducible` | Same seed → identical result; low ≤ value ≤ high. |
| `test_constant_metric_has_zero_width_interval` | A metric that never varies has no uncertainty. |
| `test_resamples_keep_groups_whole` | Two examples in one group are always drawn together (the callback asserts it on every resample). |
| `test_empty_input_is_rejected` | Edge case. |

## What would break if we…
- …resampled examples instead of groups: RAGTruth intervals would be too narrow, and I would over-claim differences between verifiers.
- …dropped the seed: every run of the same predictions would print slightly different intervals, and committed results would churn.
