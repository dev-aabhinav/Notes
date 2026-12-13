# `groundcheck/retrieval/chunking.py`: sources → passages

## What this file is for
**Analogy.** Before searching, the researcher cuts each archive page into sentence strips and writes the page title on the back of each one. "He was born in 1942." means nothing on its own; "Al Jardine: He was born in 1942." does.

**Technical.** `chunk_source` splits a source with the M1 sentence splitter into non-overlapping windows of `window` sentences (default 1). Each `Passage` keeps its exact `span` in the source. `index_text` is the string the rankers actually see: `"<title>: <passage>"`.

## Block by block
- `DEFAULT_WINDOW = 1`: one sentence per passage. Reasons:
  - the NLI verifier (M4) works best on short premises;
  - most FEVER claims are settled by one sentence;
  - claims that need two sentences can still get both via top-k > 1.

  Wider windows were not measured; that is noted in ADR 0024 as a limitation.
- `chunk_source`:
  - `range(0, len(sentences), window)` steps through the sentences in groups;
  - `group[0].model_copy(update={"end": group[-1].end})` builds the window's span from the first sentence's start to the last sentence's end (frozen models are copied, never mutated);
  - ids are `"<source id>#<n>"`.
- **Non-overlapping** windows keep the passage count proportional to the text length, so embedding and re-ranking costs stay predictable.
- `index_text` adds the title only for *searching*. The passage text and span stay untouched, so highlights still point at the real sentence.

## Tests
- Exact spans: `p.span.slice(text) == p.text`.
- Ids.
- A two-sentence window.
- `window=0` is rejected.
- `index_text` with and without a title.
