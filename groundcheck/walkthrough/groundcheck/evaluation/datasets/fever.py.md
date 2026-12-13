# `groundcheck/evaluation/datasets/fever.py`: FEVER claims and their evidence

## What this file is for
**Analogy.** A box of past drafts from a Wikipedia fact-checking desk. Each statement is already marked "backed up", "contradicted" or "not enough to say", with the exact archive sentences the checkers used. We pick a fixed practice pile (dev) and a fixed sealed pile (test) from it.

**Technical.** Two jobs: `build_manifest` chooses which FEVER rows form a split (done once; the result is committed as `eval/splits/fever_{dev,test}.jsonl`), and `load` turns a manifest plus the raw file into `EvalExample` objects for the harness.

## Background: FEVER
FEVER (Fact Extraction and VERification, 2018): crowd workers took Wikipedia sentences, wrote claims (some true, some altered to be false, some unverifiable), and labelled them SUPPORTS / REFUTES / NOT ENOUGH INFO with evidence sentences. Original FEVER has no evidence for NOT ENOUGH INFO claims, so we use the *gold-evidence* version, which attaches sentences retrieved by an existing FEVER system to those claims. Now every claim has evidence, and for NEI claims the evidence is related but does not settle it, which is precisely the "doesn't mention it" case.

## Concepts

### Train/test leakage
**Analogy:** if a fact-checker trained by memorising last year's answer key is then tested on the same drafts, its score says nothing about new drafts.
**Technically:** leakage is any route by which information about the test data influences the model or the method. Two routes matter here:
1. Model training: off-the-shelf NLI models we test in M4 may have been trained on FEVER *train*. If a test claim also appears in train, the model may have memorised it. We remove every dev/test claim whose normalised text appears in FEVER train (1 from dev's pool, 10 from test's).
2. Our own choices: tuning a threshold or picking a model by looking at test scores is also leakage. That is handled by process (dev for all choices, test once).

### Stratified sampling
Sampling so each label keeps its share of the pool. Without it, a random 1,000 could by chance be 37% supported in dev and 30% in test, making dev and test scores less comparable.

### Penn Treebank tokenisation
FEVER text looks like `Jackie -LRB- 2016 film -RRB- , directed by X .`: brackets are spelled `-LRB-`/`-RRB-` and punctuation is separated by spaces. That is an old NLP convention (from the Penn Treebank corpus). Models we test were trained on normal text, so we convert back.

## Block by block
- `LABEL_MAP`: FEVER's labels → ours. A dict, so an unknown label fails with `KeyError` instead of being silently mislabelled.
- `SOURCE_FILE`: dev comes from copenlu's `valid` file, test from `test`. `train` is only read for the leakage check.
- `detokenize(text)`: replaces the bracket/quote tokens, collapses runs of spaces (`" ".join(text.split())`), then two regexes remove the space *before* closing punctuation and contractions (`" ,"` → `","`, `" n't"` → `"n't"`) and *after* opening brackets. Example in the test: `"It is n't Bob 's"` → `"It isn't Bob's"`.
- `page_title(page_id)`: page ids use underscores and glued brackets (`Jackie_-LRB-2016_film-RRB-`); we add spaces around the bracket tokens and detokenize → `Jackie (2016 film)`.
- `evidence_texts(row)`: each evidence item is `[page_id, sentence_number, sentence]`; we produce `"Title: sentence"`. **Why the title:** FEVER evidence often says "He was born…" or "It was discovered in 1935…". Without the title, a verifier cannot know who "he" is. The error example "Uranium-235: It was discovered in 1935 by Arthur Jeffrey Dempster." shows why.
- `_normalise_claim`: lowercase and collapse whitespace, so `"Leaked   CLAIM."` matches `"leaked claim."` in the leakage check.
- `build_manifest(split, n, seed, raw_dir)`:
  1. read the split's rows and the set of normalised train claims;
  2. drop leaked rows;
  3. **deduplicate**: copenlu repeats a claim once per alternative evidence set (up to 3 rows per claim). Keeping duplicates would count one claim several times and make it look like we have more independent data than we do. We keep the first row per `original_id`;
  4. stratified sample (`proportional_counts` + `sample_per_stratum`);
  5. return manifest rows `{id, original_id, label}` and build statistics (written to `*.meta.json`).
- `load(manifest, raw_dir)`: reads the manifest, finds each row in the raw file by id, re-derives the label and **raises if it disagrees with the manifest**, strips the claim's trailing whitespace, and builds `EvalExample` with `group = original_id`.

## Edge cases and tests (`tests/test_datasets.py`)
Tests never download the real data. `fake_raw` writes tiny JSONL files into pytest's `tmp_path` and uses `monkeypatch.setattr(fever, "raw_path", ...)` to make the module read them (skipping checksum checks, which only make sense for real files).
| Case | Test |
|---|---|
| Detokenising, contractions, titles | `test_detokenize_and_page_title`, `test_evidence_texts_prepend_the_page_title` |
| Leak removed, duplicate removed, labels mapped, whitespace stripped, group set | `test_fever_build_drops_leaks_and_duplicates_then_loads` |
| Manifest label disagreeing with raw data | `test_fever_load_detects_a_wrong_manifest_label` |

## What would break if we removed…
- the leakage filter: M4 scores for FEVER-trained models could be inflated by memorised claims;
- deduplication: some claims would count two or three times, and intervals would be too narrow;
- the label cross-check in `load`: a changed mapping would silently change the benchmark.
