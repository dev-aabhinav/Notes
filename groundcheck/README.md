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

## Files
- `milestones/MX-summary.md`: one per milestone, with interview questions and teach-back questions.
- `walkthrough/`: block-by-block explanations of every source file.
- `GLOSSARY.md`: terms.
- `INTERVIEW_PREP.md`: written in M10 from measured results.
