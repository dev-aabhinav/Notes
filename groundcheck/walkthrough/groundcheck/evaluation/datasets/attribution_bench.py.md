# `groundcheck/evaluation/datasets/attribution_bench.py`: the footnote benchmark

## What this file is for
**Analogy.** A box of old drafts where reviewers already marked each footnote "backs the sentence" or "does not".

**Technical.** Loads AttributionBench (osunlp, Apache-2.0), pinned by revision `62569e6` and SHA-256 in `evaluation/sources.py`. Each row: question, claim, references (the cited text, a list), label "attributable" / "not attributable", source dataset.

| Split | Rows | Source datasets | Use |
|---|---|---|---|
| dev | 1,198 | ExpertQA, Stanford-GenSearch, AttributedQA, LFQA | tuning (support threshold) |
| test | 1,610 | same four | once |
| test_ood | 1,686 | HAGRID, BEGIN, AttrScore-GenSearch | once, out-of-distribution check |

Every subset is balanced 50/50, which is why accuracy is meaningful and why the "human citation precision" is 0.5 by construction.

## Mapping
attributable → `supported`; not attributable → `not_enough_info`. The benchmark does not separate "contradicts" from "silent", so neither do we here.

## Design notes
- `group = src_dataset::question`: claims from the same answer share sources, so the bootstrap resamples them together (otherwise intervals are too narrow).
- Blank references are dropped.
- No manifest is built (unlike FEVER/RAGTruth): the published splits are used as they are, so anyone can reproduce them. Dev and test share no questions or claims (checked when choosing the dataset).

## Why this dataset
It measures exactly the M5 step, "does the text the answer cites support this claim", on real generative-search and long-form QA answers, with human labels, under a permissive licence. It does not test claim extraction or retrieval.
