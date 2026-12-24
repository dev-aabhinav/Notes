# `rag/search.py`

**RAG** means *retrieval-augmented generation*: first look something up, then let the LLM write with it. This file is the R. The most important file of M4.

```mermaid
flowchart LR
    Q["Question"] --> M["By meaning: 20"]
    Q --> W["By words: 20"]
    M --> F["Merge by place"]
    W --> F
    F --> R["Re-rank the best 10"]
    R --> D["Best 3 documents, in full"]
```

## `by_meaning`: vector search
`embedding <=> question` is the **cosine distance**: 0 means the same direction, so the same meaning. PostgreSQL compares the question with all chunks and sorts.

**Why no index?** An index such as **HNSW** connects neighbours like a road map and skips most of the comparisons. It is fast with millions of rows, but it can miss the best one. We have fewer than a hundred rows: comparing them all takes milliseconds and is always right.

## `by_words`: full-text search
PostgreSQL turns text into word stems ("connections" becomes "connect") and drops fillers such as "the". A name like `invalid_client_credentials` is exactly what this search is good at.

**`replace('&', '|')`**: `plainto_tsquery` joins all words with AND. Our question has a hundred words, and no runbook contains all of them. With OR, `ts_rank` sorts by how many match. *Without this line*, the search would find nothing for real incidents, and no error would tell you.

**Is that safe?** Yes. The text goes in as a parameter (`%s`) and is already cleaned by `plainto_tsquery` when we replace the sign.

## `fuse`: reciprocal rank fusion
The two scores cannot be added: one is a distance, the other a word count. So only the **place** counts. A text gets 1/(60+place) points from each list. Being second in both lists beats being first in one.

**60** comes from the original paper. A small number would make first place count far more than second.

`sorted(..., key=lambda ref: (-points[ref], ref))`: with equal points, the name decides. *Without it*, the order could change between runs.

## `rerank`
The cross-encoder reads the question with each of the ten texts and gives new scores.

**Does it help?** With short questions, yes. With real incidents, no (`docs/RAG.md`). It is here because the plan contained it, and because only a measurement could tell.

**What the score is not:** a probability. It is good for sorting. You cannot say "above 0 means that the runbook fits". `docs/RAG.md` shows this with measured numbers.

## `search`
Puts it together. It *searches* chunks and *returns* documents. A chunk is good for finding, because it is about one thing. But the reader needs the whole runbook: "restart the database" without "how to confirm" is dangerous.

`best.setdefault(...)` keeps the first hit of each document, which is its best one, because the list is sorted.
