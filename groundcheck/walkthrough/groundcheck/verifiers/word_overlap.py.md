# `groundcheck/verifiers/word_overlap.py`: the word-counting baseline

## What this file is for
**Analogy.** The most junior checker, who does not read for meaning: they just tick off how many of the statement's important words also appear on the archive page. Lots of ticks → "backed up"; few → "can't tell". They can never say "contradicted".

**Technical.** Overlap = (claim content words found anywhere in the evidence) / (claim content words). If overlap ≥ threshold → supported (confidence = overlap); else → not enough info (confidence = 1 − overlap).

## Why build something this weak?
A **baseline** is the floor every real method must beat. Without one, "the NLI model gets 0.70" means nothing: maybe word counting gets 0.68. It also exposes what the benchmark rewards: if a trivial method scored highly, the benchmark would be too easy.

## Block by block
- `STOPWORDS`: very common words ("the", "is", "of"…) that appear everywhere and carry no evidence. Note that "not" and "no" are stopwords here, which is exactly why "Paris is not in France" matches "Paris is in France" (tested in `test_baseline_cannot_see_contradictions`).
- `content_words(text)`: tokens minus stopwords, as a set (each word counted once).
- `__init__`: validates `threshold` ∈ [0, 1].
- `overlap(claim, evidence)`: pools the words of all evidence texts with `set().union(*per_text)` (the `*` unpacks the list of sets into separate arguments) and also finds the single evidence text covering the most claim words, used as the quote. Empty claim words or no evidence → 0.
- `verify`: applies the threshold. Confidence choices are crude on purpose; the calibration numbers show how crude.

## How the threshold was chosen (no test leakage)
`eval/tune_word_overlap.py` tried 0.05…0.95 on the **dev** splits only and picked 0.45 (best mean macro-F1 over FEVER dev and RAGTruth dev: 0.352). The test split was run once afterwards.

## Measured (test, from `eval/results/`)
FEVER macro-F1 0.332 [0.316, 0.350]; RAGTruth macro-F1 0.333 [0.318, 0.348]; contradicted F1 0.000 on both, by construction.

## Tests
Stopwords ignored; supported with best-evidence quote; NEI when overlap low; blind to negation; only-stopword claims and empty evidence; threshold validation; conforms to `Verifier` and reports its params.
