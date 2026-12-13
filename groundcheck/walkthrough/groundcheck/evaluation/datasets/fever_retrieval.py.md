# `groundcheck/evaluation/datasets/fever_retrieval.py`: the retrieval benchmark

## What this file is for
**Analogy.** To test the researcher, the editor-in-chief takes old statements whose deciding archive sentence is known. For each one she builds a small pile: the right archive pages plus four random unrelated pages, cut into sentence strips. The test is simple: does the deciding sentence come out near the top?

**Technical.** One example = one simulated request:
- **query**: a FEVER claim from our frozen `fever_{dev,test}` manifests. Only supported or contradicted claims are used, because only those have gold evidence.
- **sources**: every Wikipedia page holding a gold sentence, plus `N_DISTRACTORS = 4` pages drawn at random (seed 13) from the gold pages of *other* claims in the same split.
- **gold**: character spans of the gold sentences in their pages.

| Split | Queries | Distinct pages | Queries needing 2+ sentences | Mean page length |
|---|---|---|---|---|
| dev | 666 | 461 | 82 | 1,293 chars |
| test | 1,332 | 695 | 151 | 1,465 chars |

No query was dropped. On average a request has about 42 one-sentence passages (measured in the dev runs).

## Why this design
- **Matches the product.** GroundCheck searches the few sources the user pasted (tens to hundreds of passages), not all of Wikipedia. Searching 5.4M pages would measure a different problem.
- **Reuses the frozen M1 claims**, so no new sampling was needed, and dev/test stay separate.
- **Hard part = within-page.** The gold page's other sentences are on-topic distractors (same subject, same names). The four random pages are mostly easy.

## The data story (honest, including a wrong turn)
1. FEVER evidence says "(page, line number)". The first plan was the Hub's `fever/fever` parquet conversion of the Wikipedia dump, which keeps line numbers.
2. Building with it dropped 252 of 666 dev queries for "missing pages". Investigation: that conversion is **truncated** at about 3.7M of 5.4M pages, alphabetically, ending around "Pedro…". Using it would have silently biased the benchmark toward titles A–P. It was abandoned.
3. The BEIR copy of the same dump has all 5.4M pages but no line numbers. Instead, each gold sentence is found **by its text**: both page and evidence are detokenised with the same function, and the gold span is where the evidence occurs. All 771 dev and 1,518 test gold sentences were found.
4. Page ids differ: FEVER writes `Aloha_-LRB-film-RRB-`, BEIR writes `Aloha_(film)`, hence `corpus_id()`.

Lesson for interviews: **check that every example survives a data step, and investigate drops**. They are often a bug or a bias, not noise.

## Block by block
- `GoldSentence` / `RetrievalExample`: frozen Pydantic models; `group` = the FEVER original id, for the bootstrap.
- `corpus_id(page)`: maps FEVER's bracket tokens to BEIR's characters.
- `gold_evidence(row)`: distinct (page, detokenised sentence) pairs.
- `extract_pages(ids, raw_dir)`: reads the 1.9 GB parquet with `pyarrow`, keeping only the wanted ids (`pc.is_in`). `pyarrow` is imported inside the function: it is an eval-only dependency, so the library can be imported without it.
- `page_source`: builds a `Source` with the detokenised text and BEIR's title.
- `build_manifest(...)`:
  - keeps queries whose pages and gold texts are found, and counts drops by reason (here 0 and 0);
  - stores gold as `[page, start, end]` offsets (`str.index` = first occurrence);
  - draws distractors with one seeded `random.Random`, iterating queries sorted by id, so the result is reproducible;
  - excludes the query's own gold pages from its distractors.
- `load(...)`: joins the manifest, the small pages file and the raw FEVER claims into examples.

## Files produced by `eval/prepare_retrieval.py`
- `eval/splits/fever_retrieval_{split}.jsonl` (committed) holds ids, gold offsets and page lists.
- `.meta.json` (committed) holds stats and the SHA-256 of the pages file.
- `data/derived/fever_retrieval_{split}_pages.jsonl` (git-ignored, about 1 MB) holds the page texts. The eval script refuses to run if its checksum differs from the meta file.

## Known biases
- FEVER claims were written by people *looking at* the evidence sentence, so they share many words with it. This favours BM25 compared with real AI answers, which paraphrase more.
- Wikipedia intro sentences only.
- English only.
- Random distractor pages are easier than the related pages a real answer would cite.
