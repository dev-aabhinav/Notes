# M2 summary: claim extraction

Date: 2026-12-13. Repo commits `bbe158d` … `ed3bc32` (CI green).

## What was built and why

Verification works on *claims*, not answers. M2 turns an AI answer into a list of claims. Each claim is pinned to the exact sentence it came from and carries the citation numbers that sentence used.

```mermaid
flowchart LR
    A[answer] --> U["sentence_units<br/>(split + citations)"]
    U --> F{factory}
    F -->|default| R[rule-based]
    F -->|key + demo off| L[LLM extractor]
    L -. fail .-> R
    R --> C["claims with spans"]
    L --> C
    C --> E["extraction eval<br/>vs 18-answer gold set"]
```

| Piece | What it does |
|---|---|
| Shared word helpers (`text.py`) | Stopwords, content words and the claim-like filter now live in one place for all stages; the manifests rebuilt byte-identical. |
| LLM layer (`llm/`) | `LLMClient` protocol with one method, `complete_json`; Anthropic client with structured JSON output; dated price table; every failure is one `LLMError` that carries the cost already spent. |
| Citations (`claims/citations.py`) | Finds `[1]` and `[2, 3]` markers, strips them, and re-attaches orphaned markers to the previous sentence. |
| Rule-based extractor | One claim per claim-like sentence. Free, instant, the fallback and the baseline. |
| LLM extractor | Numbered sentences → JSON `{sentence, claim}` items. The span comes from *our* sentence, never from model offsets. Invalid items are dropped and counted; any failure falls back to rules. |
| Factory | The LLM is used only with an API key *and* demo mode off: money is never spent by default. |
| Gold set (`eval/extraction/`) | 18 RAGTruth answers (6 per task, 2 dev / 4 test), disjoint from `ragtruth_dev`, with written guidelines; `--check` guards the sample. |
| Extraction metrics | Covers rule (same sentence, ≥75% of words, ≥50% of distinctive words); recall, precision, atomicity, check-worthiness; bootstrap over answers; oracle ceiling test. |
| Docs | ADR 0023, an ADR 0008 update, an EVALUATION.md section with a diagram, an ARCHITECTURE.md section with a diagram, and README results. |

There are 104 tests (up from 71). ruff, strict mypy and CI are green.

## Measured results (from `eval/results/2026-12-13_extraction_*`)

| Split | Extractor | Claim recall | Claim precision | Gold claims per matched prediction | Check-worthy P / R |
|---|---|---|---|---|---|
| dev (6 answers) | rule_based | 0.466 [0.312, 0.735] | 0.511 [0.333, 0.784] | 2.000 [1.464, 2.786] | 0.957 / 1.000 |
| test (12 answers) | rule_based | 0.689 [0.557, 0.796] | 0.667 [0.569, 0.767] | 2.259 [1.965, 2.619] | 0.897 / 1.000 |
| any | llm | not measured yet | not measured yet | not measured yet | not measured yet |

The LLM extractor is built and tested with a fake client, but **no paid call has been made**. That needs your approval of the provider (ADR 0013) and an API key.

## Key decisions and trade-offs
- **Indices, not offsets.** LLMs miscount characters. A sentence number can at worst point at the wrong sentence, and we range-check it.
- **Fallback, not failure.** A check always completes. The result records `fallback_reason`, and `extractor` names what really ran.
- **Bill first.** Cost is computed before any validity check. An unknown model refuses to run instead of costing $0.
- **Word-overlap matching for evaluation.** It is cheap, deterministic and explainable. The distinctive-word rule was added after a unit test showed shared subject words made atomicity unmeasurable. This is documented in ADR 0023, including that the first draft had been run once on dev.
- **The gold definition equals the prompt's definition.** We measure how well an extractor follows *our* rules, not a universal notion of a claim.
- **Small and single-annotator.** Honest, indicative numbers with wide intervals. A second annotator is future work.

## How to run
```bash
uv run pytest tests/test_claims.py tests/test_extraction_eval.py tests/test_llm.py
uv run python eval/sample_extraction.py --check
uv run python eval/run_extraction_eval.py --extractor rule_based --split dev
uv run python eval/results_table.py --kind extraction
# Only after you approve spending and set GROUNDCHECK_LLM_API_KEY + GROUNDCHECK_DEMO_MODE=false:
uv run python eval/run_extraction_eval.py --extractor llm --split dev --max-cost-usd 0.05
```

## Open items for you
1. **Review the gold labels.** I (Claude) drafted them as a single annotator; see `walkthrough/eval/extraction.md`.
2. **Approve or reject the LLM provider** (ADR 0013, Claude Haiku 5.5 at $0.10 / $0.50 per million tokens as of 2026-11-03; re-check before use), and decide whether to provide an API key. Estimated cost of an LLM extraction run on all 18 answers: well under $0.05 by arithmetic. That estimate is not a measurement.
3. Carried over: make the groundcheck repo public and this Notes repo private; confirm the commit email.

## 10 interview questions with model answers

1. **Why extract claims at all instead of verifying whole sentences?**
   A sentence can hold several facts, and one false fact hides behind true ones. Atomic claims let the verifier judge each fact. My rule-based baseline bundles about 2.3 gold claims per sentence on the test set (measured), which is exactly the problem.

2. **Why not let the LLM return character offsets for highlighting?**
   Models see tokens, not characters, so offsets drift. The model returns a sentence index and I take the span from my own splitter. The worst case is the wrong sentence, and I range-check that.

3. **What happens when the LLM fails?**
   Every failure becomes one `LLMError`: network, refusal, truncation, bad JSON. The extractor falls back to the rule-based one, records the reason, and keeps the cost already spent. A check never fails because the LLM did.

4. **Structured outputs guarantee the JSON shape. Why validate again?**
   The schema guarantees shape, not meaning. "sentence": 9 is a valid integer for a 5-sentence answer. I validate with Pydantic and range-check indices, and count the dropped items as a quality signal.

5. **How do you control LLM cost?**
   - Cost is computed from the token usage on every response, including failed ones.
   - Prices live in one dated table, and unknown models are refused.
   - The default is the free extractor; the LLM needs a key *and* demo mode off.
   - Effort is set to low.
   - The eval script has a budget cap and saves nothing if the cap is hit.

6. **How did you evaluate extraction without a public dataset?**
   I hand-labelled 18 RAG answers with written guidelines: 6 per task, a frozen dev/test split, disjoint from my verifier dev data. A `--check` mode guards the sample. I report recall, precision, atomicity and check-worthiness with bootstrap intervals over answers.

7. **Explain your matching rule.**
   A prediction covers a gold claim if all three hold:
   - it comes from the same sentence;
   - it has at least 75% of the gold claim's content words;
   - it has at least half of the gold claim's distinctive words, meaning those its sibling claims do not use.

   The last rule stops "opened in 1990" from matching "opened in Paris" on shared subject words alone.

8. **What are the weaknesses of your evaluation?**
   - It is small: 6 dev and 12 test answers.
   - It has a single annotator and no agreement figure.
   - The gold definition equals my prompt's definition.
   - Word overlap can reject valid paraphrases.
   - The first version of the rule was run once on dev before I fixed it.

   All of this is in ADR 0023.

9. **Dev recall is 0.47 but test recall is 0.69. Which is right?**
   Neither alone. With 6 and 12 answers, one dev answer full of "It …" sentences lost 18 of its 21 gold claims and pulled dev down. The intervals overlap, which is why I always report them.

10. **Why a Protocol for the LLM client instead of an abstract base class?**
    Structural typing: any class with the right method is a client, including a five-line fake in tests, and mypy still checks it. It keeps vendor SDKs out of the pipeline, so changing provider means writing one class.

## 5 teach-back questions for you (answer in chat)

1. In your own words, why does `sentence_units` re-attach a lone "[2][3]" to the sentence before it, and what would break in M5 if it didn't?
2. The prediction "It has a 4-star rating." is compared with the gold claim "Wingman Rodeo - Montecito Street has a 4-star rating." Walk through the three covers rules and say whether it matches.
3. Why does `LLMError` carry a cost, and give one concrete situation where the API bills you but you get no usable answer.
4. The rule-based extractor scores check-worthy recall 1.000 but precision 0.897 on test. Explain what each number means and name the kind of sentence that causes the precision loss.
5. Why must the LLM extractor be run on the *dev* split first, and what would be wrong with changing the prompt after looking at test results?
