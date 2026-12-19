# GroundCheck learning notes

Notes for https://github.com/dev-aabhinav/groundcheck. For me only: never copy them into the public project repo.

> Warning: as of 2026-12-13 this Notes repository is **public** on GitHub (it showed `private: false`).
> Make it private (Settings → General → Danger Zone → Change visibility) if these notes should stay private.

## Reading order
1. `GLOSSARY.md`: skim once, return whenever a word is unclear.
2. `milestones/M0-summary.md`: what was built in setup and every stack decision.
3. In the groundcheck repo: `docs/adr/README.md` (all ADRs), then `docs/ARCHITECTURE.md`.
4. `walkthrough/` (mirrors the groundcheck repo's paths). M0 order:
   1. `pyproject.toml.md` (also covers `uv.lock` and `.python-version`)
   2. `groundcheck/__init__.py.md` (also `py.typed`)
   3. `groundcheck/schemas.py.md` (most Python/Pydantic concepts are introduced here)
   4. `groundcheck/config.py.md`
   5. `api/main.py.md`
   6. `tests/README.md` (pytest concepts, links to each test file's notes)
   7. `.gitignore.md` (also `.dockerignore`, `.env.example`, `LICENSE`)
   8. `deploy/api.Dockerfile.md`, `docker-compose.yml.md`
   9. `.github/workflows/ci.yml.md`

5. `milestones/M1-summary.md`, then the M1 walkthroughs in this order:
   1. `walkthrough/groundcheck/text.py.md`
   2. `walkthrough/groundcheck/evaluation/types.py.md`
   3. `walkthrough/groundcheck/evaluation/metrics.py.md` (precision, recall, F1, calibration from first principles)
   4. `walkthrough/groundcheck/evaluation/bootstrap.py.md` (confidence intervals)
   5. `walkthrough/groundcheck/evaluation/sources.py.md`, `splits.py.md`
   6. `walkthrough/groundcheck/evaluation/datasets/__init__.py.md`, `fever.py.md` (leakage), `ragtruth.py.md`
   7. `walkthrough/groundcheck/verifiers/base.py.md`, `word_overlap.py.md`, `majority.py.md`
   8. `walkthrough/groundcheck/evaluation/runner.py.md`
   9. `walkthrough/eval/scripts.md`
   10. "M1 changes" in `walkthrough/pyproject.toml.md` and `walkthrough/tests/README.md`
   11. In the groundcheck repo: `docs/EVALUATION.md`, ADRs 0021 and 0022

6. `milestones/M2-summary.md`, then the M2 walkthroughs in this order:
   1. "M2 changes" in `walkthrough/groundcheck/text.py.md` and `walkthrough/groundcheck/config.py.md`
   2. `walkthrough/groundcheck/llm/__init__.py.md`, `base.py.md`, `pricing.py.md`, `anthropic_client.py.md`
   3. `walkthrough/groundcheck/claims/__init__.py.md`, `citations.py.md`, `base.py.md`, `rule_based.py.md`, `llm_extractor.py.md`, `factory.py.md`
   4. `walkthrough/eval/extraction.md` (**includes a review task for you**)
   5. `walkthrough/groundcheck/evaluation/extraction.py.md` (the covers rule, with a worked example)
   6. "M2 scripts" in `walkthrough/eval/scripts.md`, "M2 change" in `walkthrough/groundcheck/evaluation/runner.py.md`, "M2 test files" in `walkthrough/tests/README.md`
   7. In the groundcheck repo: `docs/EVALUATION.md` ("Claim extraction (M2)"), ADR 0008 (update), ADR 0023, `eval/extraction/GUIDELINES.md`

7. `milestones/M3-summary.md`, then the M3 walkthroughs in this order:
   1. "M3 changes" in `walkthrough/pyproject.toml.md`, `walkthrough/groundcheck/config.py.md` and `walkthrough/groundcheck/evaluation/sources.py.md`
   2. `walkthrough/groundcheck/retrieval/__init__.py.md`, `chunking.py.md`, `base.py.md`
   3. `walkthrough/groundcheck/retrieval/bm25.py.md`, `models.py.md`, `dense.py.md`, `hybrid.py.md`, `rerank.py.md`, `factory.py.md`
   4. `walkthrough/groundcheck/evaluation/datasets/fever_retrieval.py.md`, `walkthrough/groundcheck/evaluation/retrieval.py.md`
   5. "M3 scripts" in `walkthrough/eval/scripts.md`, "M3 test files" in `walkthrough/tests/README.md`, "Retrieval (M3)" in `GLOSSARY.md`
   6. In the groundcheck repo: `docs/EVALUATION.md` ("Retrieval (M3)"), ADRs 0024, 0025, 0026

8. `milestones/M4-summary.md`, then the M4 walkthroughs in this order:
   1. "M4 changes" in `walkthrough/groundcheck/retrieval/models.py.md` and `walkthrough/groundcheck/verifiers/base.py.md`
   2. `walkthrough/groundcheck/verifiers/evidence.py.md`, then `nli.py.md`
   3. `walkthrough/groundcheck/llm/budget.py.md`, `walkthrough/groundcheck/verifiers/llm_judge.py.md`, `cascade.py.md`, `factory.py.md`
   4. "M4 scripts" in `walkthrough/eval/scripts.md`, "M4 test files" in `walkthrough/tests/README.md`, "Verification (M4)" in `GLOSSARY.md`
   5. In the groundcheck repo: `docs/EVALUATION.md` ("What the NLI verifier shows"), ADR 0027, the ADR 0012 update, `eval/results/2026-12-15_tuning_nli_dev/summary.md`
9. `milestones/M5-summary.md`, then the M5 walkthroughs in this order:
   1. "M5 change" in `walkthrough/groundcheck/evaluation/sources.py.md`, then `walkthrough/groundcheck/evaluation/datasets/attribution_bench.py.md`
   2. `walkthrough/groundcheck/citation_check.py.md`, `walkthrough/groundcheck/evaluation/citation.py.md`
   3. `walkthrough/groundcheck/credibility/__init__.py.md`, `domains.py.md`, `signals.py.md`, `scorer.py.md`, then `walkthrough/groundcheck/evaluation/credibility.py.md`
   4. "M5 scripts" in `walkthrough/eval/scripts.md`, "M5 test files" in `walkthrough/tests/README.md`, "Citations and credibility (M5)" in `GLOSSARY.md`
   5. In the groundcheck repo: `docs/CREDIBILITY.md`, `docs/EVALUATION.md` ("Citation check (M5)", "Source credibility (M5)"), ADRs 0028 and 0029, `eval/credibility/README.md`

10. `milestones/M6-summary.md`, then the M6 walkthroughs in this order:
   1. "M6 change" in `walkthrough/groundcheck/claims/citations.py.md` and `claims/base.py.md` (the bug the pipeline tests found)
   2. `walkthrough/groundcheck/report.py.md`, then `pipeline.py.md`
   3. `walkthrough/groundcheck/verifiers/cache.py.md`, `walkthrough/groundcheck/fetch.py.md`
   4. `walkthrough/api/schemas.py.md`, `backends.py.md`, `main.py.md`; "M6 changes" in `walkthrough/groundcheck/config.py.md` and `walkthrough/pyproject.toml.md`
   5. `walkthrough/bench/api_latency.py.md`, "M6 test files" in `walkthrough/tests/README.md`, "API and serving (M6)" in `GLOSSARY.md`
   6. In the groundcheck repo: `docs/API.md`, `docs/SYSTEM_DESIGN.md`, `docs/RUNBOOK.md`, ADRs 0030, 0031, 0032, `bench/results/2026-12-16_api_latency/summary.md`

11. `milestones/M7-summary.md`, then the M7 walkthroughs in this order:
   1. "M7 scripts" in `walkthrough/eval/scripts.md` (dashboard and gallery builders, OpenAPI export), then `walkthrough/web/openapi.json.md` and `walkthrough/web/package.json.md`
   2. `walkthrough/web/src/lib/api.ts.md`, `segments.ts.md`, `format.ts.md`, `data.ts.md`
   3. `walkthrough/web/src/components/ReportView.tsx.md`, then `HighlightedAnswer`, `EvidencePanel`, `SourceCard`, `FixList`, `LabelChip`
   4. `walkthrough/web/src/components/CheckForm.tsx.md`, `SavedCheckView.tsx.md`
   5. `walkthrough/web/src/app/layout.tsx.md`, `page.tsx.md`, `examples/page.tsx.md`, `evaluation/page.tsx.md`, `checks/[id]/page.tsx.md`; the charts `IntervalChart.tsx.md`, `CalibrationChart.tsx.md`
   6. "M7 test files" in `walkthrough/tests/README.md`, "Frontend (M7)" in `GLOSSARY.md`
   7. In the groundcheck repo: ADR 0033, `docs/ARCHITECTURE.md` ("Web app (M7)"), `web/README.md`, `eval/gallery/README.md`

12. `milestones/M8-summary.md`, then the M8 walkthroughs in this order:
   1. "M8 scripts" in `walkthrough/eval/scripts.md` (`error_analysis.py`, `tune_evidence.py`, the `compare_runs.py` change)
   2. "M8 change" in `walkthrough/groundcheck/verifiers/nli.py.md` (hybrid mode), then `verifiers/evidence.py.md` (`skip_wordless`), `text.py.md` (`has_words`) and `verifiers/factory.py.md`
   3. "M8 test files" in `walkthrough/tests/README.md`, "Error analysis and evidence reading (M8)" in `GLOSSARY.md`
   4. In the groundcheck repo: ADR 0034, `docs/EVALUATION.md` ("Error analysis and a targeted change (M8)"), `eval/results/2026-12-16_error_analysis_ragtruth_dev/summary.md`, `eval/results/2026-12-16_tuning_evidence_dev_rerun/summary.md`, `eval/results/2026-12-16_comparison_test_hybrid_vs_default/summary.md`

13. `milestones/M9-summary.md`, then the M9 walkthroughs in this order:
   1. "M9 changes" in `walkthrough/deploy/api.Dockerfile.md`, then `walkthrough/api/prefetch_models.py.md`
   2. `walkthrough/bench/container_footprint.py.md`
   3. "M9 scripts" in `walkthrough/eval/scripts.md` (`smoke_check.py`), then "M9 changes" in `walkthrough/.github/workflows/ci.yml.md`
   4. "M9 change" in `walkthrough/web/src/lib/api.ts.md`, `components/CheckForm.tsx.md`, `components/SavedCheckView.tsx.md`, `app/examples/[id]/page.tsx.md`
   5. "M9 test files" in `walkthrough/tests/README.md`, "Deployment (M9)" in `GLOSSARY.md`
   6. In the groundcheck repo: ADR 0035, `DEPLOYMENT.md`, `docs/RUNBOOK.md` ("The public website"), `bench/results/2026-12-19_container_footprint/summary.md`

## Files
- `milestones/MX-summary.md`: one per milestone, with interview questions and teach-back questions.
- `walkthrough/`: block-by-block explanations of every source file.
- `GLOSSARY.md`: terms.
- `INTERVIEW_PREP.md`: written in M10 from measured results.
