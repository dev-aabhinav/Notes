# `groundcheck/evaluation/datasets/ragtruth.py`: real AI answers with marked hallucinations

## What this file is for
**Analogy.** FEVER is a neat training exercise. RAGTruth is the real thing: actual drafts written by AI "reporters" (six different LLMs) from the documents they were handed, with human editors highlighting every phrase the documents don't back up. We cut each draft into sentences and give each sentence a verdict from the highlights.

**Technical.** Builds and loads sentence-level examples from RAGTruth's `response.jsonl` (answers and annotated spans) and `source_info.jsonl` (the context each answer was written from).

## Background
RAG = retrieval-augmented generation: an LLM answers using documents retrieved for it. RAGTruth (2024) has ~18k RAG responses on three tasks: **QA** (answer a question from web passages, MS MARCO), **Summary** (summarise a news article), **Data2txt** (write a description of a business from structured Yelp data). Annotators marked hallucinated spans with character offsets and a type:
- *Evident/Subtle Conflict*: the response says something the context contradicts → our **contradicted**;
- *Evident/Subtle Baseless Info*: the response adds something the context does not contain → our **not enough info**.

## Concepts
- **Span overlap (half-open ranges):** `[a, b)` and `[c, d)` overlap exactly when `a < d and c < b`. Ranges that only touch (`b == c`) do not overlap. Same convention as `Span` in M0.
- **Label precedence:** if a sentence has both kinds of span, *contradicted* wins: "the source says otherwise" is the more serious finding.
- **`implicit_true`:** annotators sometimes note "this is true in the real world, but not in the context". We still label it *not enough info*, because GroundCheck's question is "is it supported by the sources?", never "is it true?". This is a deliberate, documented choice.
- **Correlated examples:** sentences of the same answer are related, so `group = response_id` for the bootstrap.

## Block by block
- `UPSTREAM_SPLIT`: our dev comes from RAGTruth's *train* split (we never train on it, so it is free to use for development) and our test from its *test* split. They have no source documents in common (checked: overlap 0).
- `MIN_WORDS = 4` and `is_claim_like`: drops "Sure!" and headings ending in ":" which are not claims. The count of dropped fragments is recorded (279 in test).
- `sentence_label(sentence, hallucinations)`: collects the `label_type` of every overlapping span, then applies the precedence rule.
- `context_text(source)`: the evidence the verifier sees.
  - QA: only the passages; the question is *not* evidence (a claim that just echoes the question is not supported by it).
  - Summary: the article string.
  - Data2txt: the business data dict, pretty-printed as JSON with `ensure_ascii=False` so "Café" stays readable.
- `build_manifest(split, responses_per_task, seed, raw_dir)`:
  1. keep responses from the right upstream split with `quality == "good"` (refusals and truncated outputs excluded);
  2. sample the same number of responses per task (stratified by task), so the three tasks are equally represented;
  3. split each response into sentences with `groundcheck.text.split_sentences`, drop fragments, label each sentence;
  4. record statistics, including a sanity check that every hallucination span's `text` equals `response[start:end]` (0 mismatches, so the offsets are trustworthy).
  Manifest rows store `response_id`, `start`, `end` and `label`. **Storing spans freezes the sentence boundaries**: if the splitter changes in M2, the benchmark does not.
- `load`: rebuilds each claim by slicing the response with the stored span, re-derives and cross-checks the label, attaches the context as the single evidence string, and sets `subset` to the task type so results can be broken down per task.

## What M1 measurement revealed about this data
- 91% of test sentences are supported, so accuracy is misleading (see metrics walkthrough).
- Meta-sentences like "Therefore, I am unable to provide more detailed guidance…" are labelled supported by our mapping. That is label noise to remember in error analysis.

## Tests (`tests/test_datasets.py`)
| Case | Test |
|---|---|
| No span → supported; Baseless → NEI; Conflict beats Baseless; touching spans ignored | `test_sentence_label_precedence_and_boundaries` |
| Fragments and headings dropped | `test_is_claim_like` |
| Context for QA/Summary/Data2txt, question excluded | `test_context_text_for_each_task` |
| Bad-quality and wrong-split responses excluded; full build → load round trip | `test_ragtruth_build_and_load` |
