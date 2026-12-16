# `groundcheck/verifiers/evidence.py`: picking the clippings a verifier reads

## What this file is for
**Analogy.** The researcher hands the fact-checker a few clippings, not the whole archive. This file cuts the evidence into sentences, asks the M3 retrieval stage which five matter most for this claim, and labels each clipping with the folder it came from.

**Technical.** `EvidenceSelector.select(claim, evidence)` turns a list of evidence strings into at most `top_k` (5) `Selected` passages: chunk each string into sentence passages (`chunk_sources`), rank them with the default ranker (`bm25-rerank`, ADR 0026) if there are more than five, and return them **in document order** with their retrieval rank kept as a field.

```mermaid
flowchart LR
    E["evidence strings<br/>(FEVER: 1-5 sentences<br/>RAGTruth: one long context)"] --> C["chunk into sentences<br/>Source id = string index"]
    C --> N{"more than 5<br/>passages?"}
    N -- no --> K["keep all<br/>(no ranking cost)"]
    N -- yes --> R["bm25-rerank<br/>top 5 for the claim"]
    K --> S["Selected(evidence_index, position, rank, text)<br/>sorted by position"]
    R --> S
```

## Why it exists
- NLI models read at most 512 tokens. A RAGTruth context is up to ~8,000 characters, so feeding it whole would silently cut most of it off.
- The verdict must point back to *which* evidence string backs it (`evidence_index`), so the UI can highlight it. Using the string index as the `Source.id` makes that mapping free: `int(p.source_id)`.

## Block by block
- `Selected` is a frozen, slotted dataclass. `slots=True` means no per-object `__dict__` (less memory, and typos in attribute names fail). That is why the tuning script serialises it with `dataclasses.asdict`, not `s.__dict__` (a real bug caught by the smoke run).
- `select`: if there are ≤ `top_k` passages, it keeps all of them and skips ranking (FEVER claims almost never need the re-ranker, so no 120 ms cost). Otherwise it calls `retrieve()` from M3 and maps each hit's passage id back to its position.
- Ranks are recorded but output is sorted by position: when passages are glued together ("concat" mode), they read in their original order, which keeps sentences like "It opened in 1990." next to what "It" refers to.

## What would break without it
- Long contexts would be truncated to their first ~400 words: every claim about the end of an article would look "not enough info".
- Verdicts could not cite a passage.

## Tests (`tests/test_verifiers.py`)
Short evidence kept whole and in order with ranks; long evidence reduced to the top 2 by BM25 and returned in document order; no evidence gives nothing.


## M8 change: `skip_wordless`

**Desk analogy.** The researcher cuts a JSON print-out into "sentences" and sometimes hands over five slips that say only `{` and `},`. With `skip_wordless=True`, slips without at least two real words are thrown out before choosing the five.

**Block by block.**
- `candidates` is a list of `(position, passage)` for every chunk.
  - Positions are counted *before* filtering, so the kept passages keep their place in the source when they are put back in order.
  - `index` maps passage ids back to those original positions.
- `worded or candidates`: if *every* passage is punctuation, nothing is dropped. The verifier then says "not enough info" from what is really there, rather than from nothing.
- `params()` now includes `skip_wordless`. The verdict cache key is built from these params, so verdicts made with and without the option never mix.

**Result.** Off by default. On dev it did not help clearly (+0.011 RAGTruth macro-F1, interval [−0.017, +0.039]), and FEVER dev fell 0.017. A likely reason: dropping `{` lets more JSON key/value lines in, and the NLI model reads those no better.

**Tests:**
- punctuation passages are dropped and positions are kept;
- everything is kept when nothing has words;
- `has_words` itself is tested in `tests/test_text.py`.
