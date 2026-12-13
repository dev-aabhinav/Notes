# GroundCheck glossary

Each entry: plain English (with the fact-checking-desk analogy where it helps), then the technical meaning. Grows every milestone.

## Problem and product
- **Grounding:** whether an answer's statements are backed by its sources. *Desk:* every underlined statement has a page in the archive that says it.
- **Claim:** one atomic, checkable statement from an answer. *Desk:* one red-pen underline. Atomic = one fact, so it can be checked on its own.
- **Span:** a `[start, end)` character range pointing at text, half-open like Python slices.
- **Source / passage:** a source is a whole document; a passage is a chunk of it small enough to compare with one claim. *Desk:* the archive file vs. the page pulled from it.
- **Verdict / label:** the result of checking one claim: supported, contradicted or not enough info, with a confidence and a quote.
- **Citation precision / recall (M5):** of the sources an answer cites, how many really support their claims / of the supported claims, how many cite a correct source.
- **Source credibility (M5):** an explainable signal about what *kind* of source something is (official, academic, forum, satire). Not a verdict on whether a publisher is right.
- **Demo mode:** the app serves prepared examples and never calls a paid API. Default on.

## Engineering
- **ADR (Architecture Decision Record):** a short file recording one decision, the alternatives and why they were rejected.
- **Monorepo:** one repository containing several related projects (library, API, web).
- **Pydantic model:** a Python class whose fields are validated from type hints on creation; converts to and from JSON.
- **Immutable / frozen:** cannot be changed after creation (like a `const` object); also makes it hashable.
- **Hashable:** has a stable hash value, so it can be a dict key or set member (needed for caches).
- **Environment variable:** a key–value string the OS gives a process; used for config and secrets.
- **Singleton:** exactly one shared instance per process (we use `lru_cache` on `get_settings`).
- **Lock file (`uv.lock`):** exact versions and hashes of every installed package, for reproducible installs.
- **Virtual environment (`.venv`):** a project-private folder of installed packages, so projects do not conflict.
- **Lint / format / type check:** find likely bugs and style issues (ruff) / rewrite layout consistently (ruff format) / prove types line up without running code (mypy).
- **Fixture (pytest):** reusable setup/teardown injected into tests by argument name.
- **HTTP endpoint:** a method + path the API answers, e.g. `GET /health`.
- **ASGI / uvicorn:** the Python async web-server interface / the server that runs our FastAPI app.
- **OpenAPI:** a machine-readable description of an HTTP API; FastAPI generates it and shows it at `/docs`.
- **Liveness vs readiness check:** "the process is up" vs "the process and its dependencies can serve traffic".
- **Docker image / container:** a filesystem snapshot with everything needed to run the app / a running instance of it.
- **Layer cache (Docker):** unchanged build steps are reused, so order steps from least to most frequently changed.
- **Multi-stage build:** build in one stage, copy only the result into a clean final stage.
- **Docker Compose:** runs several containers together on a private network from one YAML file.
- **CI (continuous integration):** automatic checks on every push. **CD:** automatic deployment after checks pass (M9).

## Evaluation (built in M1; see walkthrough/groundcheck/evaluation/)
- **Gold label:** the human-assigned correct answer for an example.
- **Dev / test split:** dev is the practice pile, used for every choice (thresholds, models, error analysis); test is the sealed pile, run once per final method.
- **Manifest:** a committed file listing exactly which examples form a split (ids, spans, labels), so the benchmark is frozen and reproducible.
- **Checksum (SHA-256):** a fingerprint of a file's bytes; equal fingerprints mean identical files.
- **Pinned revision:** a URL fixed to a git commit hash instead of a branch, so it always serves the same file.
- **Stratified sampling:** sampling so each label (or task) keeps a chosen share.
- **Seed:** the starting value of a random generator; same seed, same "random" choices.
- **Confusion matrix:** counts of (gold, predicted) pairs; the diagonal is correct predictions.
- **Precision / recall / F1:** of what we predicted as X, the share that is X / of the real X's, the share we found / their harmonic mean.
- **Macro-F1:** the plain average of per-label F1, so rare labels count as much as common ones. Our headline metric.
- **Flag precision / recall:** precision and recall with "not supported" (contradicted or not enough info) as the positive class; the product view.
- **Base rate:** how common each label is. With a high base rate of "supported", accuracy mostly measures the base rate.
- **Baseline:** a deliberately simple method that sets the floor (majority class, word overlap).
- **Calibration / reliability diagram / ECE:** whether confidence matches accuracy / a plot of accuracy against confidence per bin / the size-weighted average gap between them.
- **Bootstrap:** estimating uncertainty by recomputing a metric on many resamples (with replacement) of the evaluation set.
- **Group (cluster) bootstrap:** resampling whole groups of related examples (all sentences of one answer) to avoid overconfident intervals.
- **Confidence interval (95%):** a range built so that, over repeated samples, 95% of such ranges contain the true value.
- **Leakage:** test information influencing the model or the method (training on test items, tuning on test scores). Makes scores look better than they will be on new data.
- **FEVER:** Wikipedia claim-verification dataset with SUPPORTS / REFUTES / NOT ENOUGH INFO labels and evidence sentences.
- **RAGTruth:** real LLM answers written from given context, with human-marked hallucination spans (Conflict, Baseless Info).
- **Hallucination:** content in an AI answer that its sources do not support.
- **RAG (retrieval-augmented generation):** an LLM answering from documents retrieved for it.
- **Penn Treebank tokenisation:** an old NLP text format (`-LRB-` for "(", spaces before punctuation) used in FEVER.
- **Protocol (Python typing):** an interface satisfied by any class with the right members, checked by mypy, no inheritance needed.
- **Closure:** an inner function that uses variables from the function that created it.

## ML (introduced in the ADRs; explained in depth when built)
- **BM25 (M3):** keyword ranking. Scores a passage higher when it contains the query's *rare* words, with diminishing returns for repeats and a penalty for very long passages. *Desk:* the researcher scanning the index for the exact names and numbers.
- **Embedding (M3):** a list of numbers (a vector) representing a text's meaning; similar meanings → nearby vectors. *Desk:* the researcher who knows "adhesive" and "glue" are about the same thing.
- **Bi-encoder vs cross-encoder (M3):** a bi-encoder embeds claim and passage separately (fast, comparable by dot product); a cross-encoder reads them together (slower, more accurate). Used as retrieve-then-rerank.
- **NLI (natural language inference, M4):** given a premise and a hypothesis, decide entailment / contradiction / neutral. *Desk:* the fact-checker reading the page.
- **ONNX / quantization (M4):** a portable model format with a fast runtime / storing weights as 8-bit integers instead of 32-bit floats to run faster on CPU, at a small accuracy cost we measure.
- **LLM judge (M4):** a large language model asked, with a strict prompt and JSON schema, to label a claim. *Desk:* the senior editor.
- **Cascade (M4):** run the cheap verifier first, escalate only uncertain cases to the expensive one.
