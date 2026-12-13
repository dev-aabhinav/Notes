# `groundcheck/claims/rule_based.py`: the baseline extractor

## What this file is for
**Analogy.** The junior underliner draws one line under every full sentence that looks like a statement and skips the "Sure!"s. They never split a sentence and never replace "It" with the restaurant's name.

**Technical.** One claim per sentence unit that passes `is_claim_like` (at least 4 words and not a heading ending in ":", from `text.py`).

## Why keep something this simple?
1. **Fallback.** It is free, instant and cannot fail, so a check always gets claims even with no API key, in demo mode or during an outage.
2. **Baseline.** The LLM extractor must beat it on the gold set to justify its cost.

## Block by block
- `name = "rule_based"`, `version = "1"`: recorded in every run. Bump the version if behaviour changes, so old and new results are never confused.
- In `extract`, the generator `(u for u in sentence_units(answer) if is_claim_like(u.text))` filters, and `enumerate` numbers the *kept* units. The ids are therefore `c0`, `c1`, … with no gaps.
- Each `Claim` reuses the unit's span and citation ids.

## Measured (from `eval/results/2026-12-13_extraction_test_rule_based/run.json`)
| Metric (test, 12 answers) | Value [95% CI] |
|---|---|
| Claim recall | 0.689 [0.557, 0.796] |
| Claim precision | 0.667 [0.569, 0.767] |
| Gold claims per matched prediction | 2.259 [1.965, 2.619] |
| Check-worthy precision / recall | 0.897 [0.830, 0.961] / 1.000 |

Read it as follows:
- It always finds the right sentences (check-worthy recall 1.0).
- Each sentence bundles about 2 facts (atomicity 2.26).
- A third of gold claims are missed, mostly because the sentence says "It" or "The restaurant" and the gold claim names the subject.
