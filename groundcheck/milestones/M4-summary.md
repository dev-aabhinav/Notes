# M4 summary: verifiers

Date: 2026-12-15. Repo commits `760a5f8` … `093ad25`. Tuning recorded at `8a0a4af` (the commit that fixed the rule) and all 12 runs at `5801959`, each with a clean tree.

## What was built and why

M4 is the heart of GroundCheck: for each claim, read the selected evidence and decide *supported*, *contradicted* or *not enough info*. In the newsroom: the **fact-checker** (NLI) handles every underline; the **senior editor** (LLM judge) is called for doubtful cases only, and only if the petty-cash box allows it.

```mermaid
flowchart LR
    C[claim] --> S["EvidenceSelector<br/>top 5 sentences"]
    E[evidence] --> S
    S --> N["NLI: DeBERTa-v3 xsmall int8<br/>passages joined, 1 call"]
    N --> D{"P(entail) ≥ 0.05 → supported<br/>P(contra) ≥ 0.95 → contradicted<br/>else not enough info"}
    D --> V[verdict, confidence, quote]
    N -. "opt-in: key + approval<br/>confidence < 0.85" .-> J["LLM judge<br/>(budget-capped)"]
    J -.-> V
```

| Piece | What it does |
|---|---|
| NLI models (`retrieval/models.py`) | Six pinned official ONNX exports (xsmall/small/base × fp32/int8), trained on SNLI + MNLI only; `NLIModel.probabilities`; graph inputs fed by name. |
| Evidence selection (`verifiers/evidence.py`) | Sentence passages, top 5 by the M3 default ranker, kept in document order with their source index. |
| NLI verifier (`verifiers/nli.py`) | concat or max reading; scores separated from the pure `decide()` rule. |
| LLM judge (`verifiers/llm_judge.py`) | Strict prompt ("only the passages"), JSON schema, passage number not quote, verbal confidence mapped to 0.9/0.7/0.5, visible failures. |
| Cascade (`verifiers/cascade.py`) | NLI first; judge below a confidence threshold; NLI kept if the judge fails. |
| Budget cap (`llm/budget.py`) | Refuses calls once the cap is spent; refusal is an `LLMError`, so every caller already falls back. |
| Factory (`verifiers/factory.py`) | Names → verifiers with tuned constants; a test ties them to `eval/configs/`. |
| Tuning (`eval/tune_nli.py`) | 12 configurations × 361 threshold pairs on dev, by a rule committed before running; cached scores; smoke mode. |
| Eval | `run_eval.py` builds through the factory; paid runs need `--max-cost-usd` and are discarded if the cap is hit. |
| Docs | ADR 0027, ADR 0012 update, ARCHITECTURE and EVALUATION sections, README results. |

Tests: 146 pass, 3 opt-in model tests skipped by default (they pass with `GROUNDCHECK_TEST_MODELS=1`). ruff and strict mypy pass.

## Measured results

Dev tuning (from `eval/results/2026-12-15_tuning_nli_dev`), int8, concat:

| Size | FEVER dev | RAGTruth dev | Mean | Model ms/claim | int8 loss vs fp32 |
|---|---|---|---|---|---|
| xsmall | 0.744 | 0.317 | 0.531 | 29 | 0.005 |
| small | 0.696 | 0.337 | 0.516 | 35 | 0.002 |
| base | 0.724 | 0.353 | 0.539 | 68 | 0.007 |

Test (from `eval/results/2026-12-15_*_test_nli-*`), macro-F1 with 95% CIs:

| Verifier | FEVER | RAGTruth | RAGTruth flag P / R | RAGTruth ECE | Latency/claim (FEVER / RAGTruth) |
|---|---|---|---|---|---|
| word overlap | 0.332 [0.316, 0.350] | 0.333 [0.318, 0.348] | 0.156 / 0.514 | 0.111 | 0.01 / 0.08 ms |
| **nli-xsmall (default)** | **0.746 [0.725, 0.764]** | **0.321 [0.299, 0.347]** | 0.144 / 0.798 | 0.527 | 23 / 184 ms |
| nli-small | 0.684 [0.664, 0.706] | 0.313 [0.296, 0.333] | 0.145 / 0.755 | 0.479 | 24 / 192 ms |
| nli-base | 0.697 [0.676, 0.717] | 0.335 [0.317, 0.352] | 0.155 / 0.603 | 0.339 | 49 / 237 ms |
| LLM judge, cascade | not measured yet | not measured yet | – | – | – |

Cascade on dev: escalating below confidence 0.85 sends 23.4% of claims to the judge; NLI is 0.714 accurate on those and 0.607 on the rest, so this trigger does **not** target NLI's errors.

## Key decisions and trade-offs
- **Official ONNX exports instead of exporting ourselves:** no PyTorch, pinned files; parity checked against the model card's examples and fp32 vs int8 on every dev claim.
- **Leakage first:** models trained on FEVER were excluded, because they would make the FEVER test meaningless.
- **Selection rule committed before running.** Tolerances (0.01) and the 25% escalation cap were fixed up front; the result (xsmall) follows mechanically.
- **Concat over max:** better on every model; the quote becomes "most relevant passage", labelled honestly.
- **Cascade off by default:** costs money, needs approval, and its trigger is not shown to help yet.
- **Reporting the weak result.** On real AI answers NLI does not beat word overlap. That is written in the README, EVALUATION and ADR 0027.

## How to run
```bash
uv run pytest tests/test_verifiers.py tests/test_verifier_factory.py
GROUNDCHECK_TEST_MODELS=1 uv run pytest tests/test_verifiers.py -k real   # downloads the six NLI files
uv run python eval/tune_nli.py --smoke 12        # quick trial, nothing saved
uv run python eval/tune_nli.py                    # full dev tuning (~25 min on 4 CPUs)
uv run python eval/run_eval.py --dataset ragtruth --split dev --verifier nli
uv run python eval/results_table.py --split test
# Only after approving spending and setting GROUNDCHECK_LLM_API_KEY + GROUNDCHECK_DEMO_MODE=false:
uv run python eval/run_eval.py --dataset ragtruth --split dev --verifier cascade --max-cost-usd 0.50
```

## Open items for you
1. **Approve or reject the LLM provider (ADR 0013).** Without it the judge and the cascade stay unmeasured. A cascade run on RAGTruth dev (roughly a quarter of 991 sentences escalated) would cost well under $0.50 by arithmetic at the proposed model's list price; that is an estimate, not a measurement, and prices must be re-checked first.
2. Carried over: review the extraction gold labels; make groundcheck public and Notes private; confirm the commit email.
3. Disk on the cloud machine: models now ~2.3 GB (six NLI files kept for the opt-in test), plus the 1.9 GB Wikipedia dump.

## 10 interview questions with model answers

1. **What is NLI and why use it for grounding?**
   Natural language inference classifies a (premise, hypothesis) pair as entailment, contradiction or neutral. That is exactly "do the sources back this claim, contradict it, or not mention it", so it maps one-to-one onto my three labels, and a small model runs free on a CPU.

2. **How did you pick the model without overfitting to test?**
   Everything was chosen on dev: 12 configurations, 361 threshold pairs each, with a selection rule committed to git before any run. Test was run once per final variant afterwards. The dev runs through the normal evaluation script reproduced the tuning numbers exactly, which also checks the plumbing.

3. **What did quantization cost?**
   At most 0.009 mean macro-F1 across six size-and-mode pairs, for files a third of the size. I measured it on every dev claim rather than assuming.

4. **Why did the smallest model win?**
   By the rule: base was best on dev mean (0.539) but xsmall was within 0.01 (0.531) at less than half the model time. On test xsmall was actually better on FEVER and the RAGTruth intervals overlap, so the bigger model did not buy a clear gain.

5. **Why join the passages instead of scoring each one?**
   Answer sentences often combine facts from two source sentences. Scoring passages one at a time cannot combine them, and it lost to concatenation on every model by 3–5 points. The cost is that I cannot say which single passage proved it, so the quote is labelled "most relevant passage".

6. **Your verifier doesn't beat word overlap on RAGTruth. Isn't that a failure?**
   It is a real limitation, and I report it. On FEVER it more than doubles macro-F1 and finds contradictions word counting cannot. On real AI answers the model, trained on short sentence pairs, gives correct summary sentences low entailment, so it raises many false alarms. Knowing that is what drives the next step: error analysis by task, and a better escalation signal.

7. **Why were the thresholds at the edge of the grid, and is that a problem?**
   The support threshold went to 0.05 because correct RAGTruth sentences rarely get high entailment. The grid was fixed in advance, and the edge is itself the finding: the probabilities are miscalibrated on this data (ECE 0.53). Extending the grid would tune harder on 122 minority-class dev sentences.

8. **How does the cascade work, and why is it off?**
   NLI decides when confident; below 0.85 it asks the LLM judge; if the judge fails or the budget is spent, the NLI verdict stands with a recorded reason. It is off by default because it costs money, needs the owner's approval, and on dev NLI's confidence does not identify its mistakes: escalated claims are more often right than kept ones.

9. **How do you stop the LLM judge from inventing evidence?**
   The prompt forbids outside knowledge, the output is schema-constrained JSON, the model names a passage number and I take the quote from my own text, the number is range-checked, and any invalid answer becomes a visible fallback rather than a silent guess.

10. **How do you control LLM cost?**
    A budget wrapper refuses calls once the cap is spent, and its refusal is an ordinary LLM error, so every caller already falls back. Failed calls are billed too. In evaluation, if the cap is hit mid-run the run is deleted, because later claims would have been judged by the fallback.

## 5 teach-back questions (answer in your own words)
1. Explain to a non-engineer why the fact-checker reads five clippings rather than the whole archive, and what goes wrong if the right clipping is not among them.
2. Why are the thresholds 0.05 and 0.95 instead of "pick the most likely label"? What does that say about the model on real AI answers?
3. What does "int8 quantization" do, and how did we check it did not hurt?
4. Why does the cascade's escalation rule not help yet? What signal might work better?
5. Why does a test compare numbers in the code to numbers in `eval/configs/nli.json`?
