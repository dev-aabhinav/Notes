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

## ML and evaluation (introduced in the ADRs; explained in depth when built)
- **BM25 (M3):** keyword ranking. Scores a passage higher when it contains the query's *rare* words, with diminishing returns for repeats and a penalty for very long passages. *Desk:* the researcher scanning the index for the exact names and numbers.
- **Embedding (M3):** a list of numbers (a vector) representing a text's meaning; similar meanings → nearby vectors. *Desk:* the researcher who knows "adhesive" and "glue" are about the same thing.
- **Bi-encoder vs cross-encoder (M3):** a bi-encoder embeds claim and passage separately (fast, comparable by dot product); a cross-encoder reads them together (slower, more accurate). Used as retrieve-then-rerank.
- **NLI (natural language inference, M4):** given a premise and a hypothesis, decide entailment / contradiction / neutral. *Desk:* the fact-checker reading the page.
- **ONNX / quantization (M4):** a portable model format with a fast runtime / storing weights as 8-bit integers instead of 32-bit floats to run faster on CPU, at a small accuracy cost we measure.
- **LLM judge (M4):** a large language model asked, with a strict prompt and JSON schema, to label a claim. *Desk:* the senior editor.
- **Cascade (M4):** run the cheap verifier first, escalate only uncertain cases to the expensive one.
- **Precision / recall / F1 (M1):** of what we flagged, how much was right / of what we should have flagged, how much we caught / their harmonic mean.
- **Calibration (M1):** whether stated confidence matches actual accuracy (0.8 confidence → right about 80% of the time).
- **Confidence interval (M1):** a range that likely contains the true value of a metric, reflecting that our test set is a sample.
- **Train/test leakage (M1):** when information from the test set influences development (e.g. tuning on it), making scores look better than they will be on new data.
