# `eval/retrieval.py`

Measures how good the search is, step by step.

**Why step by step?** "Hybrid search with re-ranking" sounds good in every project. The question is whether each part earns its place. This script asks each question four ways: by meaning only, by words only, both merged, and merged with re-ranking. Leaving parts out to see what they contribute is called an **ablation**.

**The numbers**
- **right document first**: how often the best result is right.
- **in the first 3**: how often a right document is among the three that the diagnosis will see. This counts most, because the LLM reads all three.
- **MRR** (mean reciprocal rank): 1 point for first place, 1/2 for second, 1/3 for third, then the average.

**`rank`** counts documents, not chunks. If the same wrong runbook appears with three sections, it takes one place.

**Questions without an answer** are not counted. They are only saved in the raw results.

**The saved file** contains the model versions, the settings, the machine and the first five results for each question, so every number can be checked.

**`--leave-out`** searches without certain sections, to test whether they help or harm.
