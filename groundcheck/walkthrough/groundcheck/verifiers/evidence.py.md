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
