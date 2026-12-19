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

## Claim extraction and LLM calls (built in M2; see walkthrough/groundcheck/claims/ and llm/)
- **Claim:** a statement a source could support or contradict. *Desk:* one red-pen underline.
- **Atomic claim:** a claim holding exactly one fact. "Opened in 1990 in Paris" is two atomic claims.
- **Self-contained (decontextualised) claim:** understandable without the surrounding text; pronouns are replaced by what they refer to ("It" → "The Blue Cafe").
- **Check-worthy sentence:** a sentence holding at least one claim; greetings and meta-comments are not.
- **Sentence unit:** a sentence of the answer with its span, its text without citation markers, and the ids it cites.
- **Citation marker:** a bracketed number like `[1]` that points at a source.
- **Span / offsets:** half-open `[start, end)` character positions in the answer, used for highlighting.
- **Structured output:** asking the API for JSON that matches a JSON Schema, so the reply has a guaranteed *shape* (its meaning still needs checking).
- **JSON Schema:** a JSON document describing the allowed shape of other JSON (types, required keys, no extra keys).
- **Token:** the unit LLMs read and are billed in, roughly ¾ of an English word.
- **Effort:** an API setting for how much the model reasons before answering; more effort means more output tokens and more cost.
- **stop_reason:** why the model stopped: normal end, `max_tokens` (cut off) or `refusal`.
- **Fallback:** using the rule-based extractor when the LLM call fails, and recording why.
- **Fake (test double):** a small hand-written class standing in for a real dependency (here the LLM client), so tests are fast, free and deterministic.
- **Gold set / annotation guidelines:** hand-written correct answers, and the written rules used to produce them.
- **Single annotator / inter-annotator agreement:** one person labelled the data / how often two independent labellers agree; we have no agreement figure yet.
- **Claim recall / claim precision:** the share of gold claims stated by some prediction / the share of predictions that state some gold claim.
- **Atomicity (gold claims per matched prediction):** how many facts a matching prediction bundles; 1 is ideal.
- **Distinctive words:** words of a gold claim that no other gold claim of the same sentence uses; they decide which sibling a prediction states.
- **Stemming:** cutting word endings so word forms match ("sanded" → "sand").
- **Micro-average:** sum the counts over all answers, then divide (long answers weigh more); a macro-average would average per-answer scores.
- **Oracle / ceiling check:** feeding the gold answers in as predictions, to see the best score the metric can give.

## Retrieval (built in M3; see walkthrough/groundcheck/retrieval/)
- **Passage / chunk:** a piece of a source small enough to compare with one claim; here, one sentence, with its exact span.
- **Ranker:** anything that orders documents by relevance to a query.
- **BM25:** a keyword ranking formula; rare words count more, repeated words saturate (k1), and long documents are damped (b).
- **IDF (inverse document frequency):** how rare a word is across the documents; rare words are more informative.
- **Embedding / bi-encoder:** a model that turns one text into a vector; texts with similar meanings get nearby vectors.
- **Cosine similarity:** the angle-based similarity of two vectors; for unit vectors it is just the dot product.
- **Pooling (CLS / mean):** how per-token vectors become one text vector: take the first token's vector, or average the real tokens.
- **Tokenizer / sub-word token:** splits text into vocabulary pieces the model knows ("un", "##believ", "##able").
- **Attention mask / padding / truncation:** marks real tokens vs filler; filler makes a batch rectangular; truncation cuts inputs that are too long.
- **Cross-encoder:** a model that reads query and passage together and outputs one relevance score; accurate but runs once per pair.
- **Two-stage retrieval / re-ranking:** a cheap ranker picks candidates, an expensive one re-orders only those.
- **Hybrid search / RRF (Reciprocal Rank Fusion):** combine rankers by adding 1 / (60 + rank) from each; uses ranks, so the scores never need rescaling.
- **ONNX / ONNX Runtime:** a portable file format for trained models, and a fast engine that runs it (here on CPU, without PyTorch).
- **Model revision pinning:** downloading model files at a fixed git commit, so they can never change silently.
- **hit@k:** share of queries with at least one gold passage in the top k.
- **Evidence recall@k:** share of a query's gold sentences found in the top k, averaged over queries.
- **MRR (mean reciprocal rank):** average of 1 / rank of the first relevant result.
- **Distractor:** an irrelevant document added to make the search realistic.
- **Paired bootstrap:** resample the same examples for two systems and look at the interval of their *difference*.
- **p50 / p95 latency:** the median, and the time 95% of requests finish within.

## ML (introduced in the ADRs; explained in depth when built)
- **BM25 (M3):** keyword ranking. Scores a passage higher when it contains the query's *rare* words, with diminishing returns for repeats and a penalty for very long passages. *Desk:* the researcher scanning the index for the exact names and numbers.
- **Embedding (M3):** a list of numbers (a vector) representing a text's meaning; similar meanings → nearby vectors. *Desk:* the researcher who knows "adhesive" and "glue" are about the same thing.
- **Bi-encoder vs cross-encoder (M3):** a bi-encoder embeds claim and passage separately (fast, comparable by dot product); a cross-encoder reads them together (slower, more accurate). Used as retrieve-then-rerank.
- **NLI (natural language inference, M4):** given a premise and a hypothesis, decide entailment / contradiction / neutral. *Desk:* the fact-checker reading the page.
- **ONNX / quantization (M4):** a portable model format with a fast runtime / storing weights as 8-bit integers instead of 32-bit floats to run faster on CPU, at a small accuracy cost we measure.
- **LLM judge (M4):** a large language model asked, with a strict prompt and JSON schema, to label a claim. *Desk:* the senior editor.
- **Cascade (M4):** run the cheap verifier first, escalate only uncertain cases to the expensive one.

## Verification (built in M4; see walkthrough/groundcheck/verifiers/)
| Term | Meaning | Desk analogy |
|---|---|---|
| NLI (natural language inference) | Classifying a (premise, hypothesis) pair as entailment, contradiction or neutral | The fact-checker's three stamps |
| Premise / hypothesis | The evidence text / the claim being checked; the model reads premise first | Clipping / underlined sentence |
| Entailment | The premise makes the hypothesis true | "Backs it up" |
| DeBERTa-v3 | The transformer family of our NLI models (Microsoft); xsmall/small/base differ in layers and width | The fact-checker's training level |
| Logit / softmax | Raw model scores / turning them into probabilities that sum to 1 | Raw tally / percentages |
| Quantization (dynamic, int8) | Storing weights as 8-bit integers instead of 32-bit floats; activations converted on the fly. Smaller and usually faster, slightly less precise | A compressed copy of the fact-checker's notes |
| Threshold tuning | Choosing the probability cut-offs on dev to maximise a metric | How sure the checker must be before stamping |
| Grid search | Trying every combination of settings on a grid | Trying every pair of cut-offs |
| Concat vs max mode | Read the top passages together in one go, or one at a time keeping the strongest signal | Read the clippings as one story, or one by one |
| LLM judge | A large language model asked for a verdict, a passage number and a reason | The senior editor |
| Verbalised confidence | Confidence stated in words by an LLM (high/medium/low); not calibrated until measured | "I'm fairly sure" |
| Cascade | Cheap model first; expensive model only when the cheap one is unsure | Fact-checker first, editor for doubtful cases |
| Escalation rate | Share of claims the cascade sends to the second stage | How often the editor is called |
| Budget cap | A hard limit on money spent; once reached, paid calls are refused | Petty-cash box |
| Fallback | Using a cheaper answer when the preferred stage fails, and saying so | The checker's verdict stands, slip notes why |

## Citations and credibility (built in M5; see walkthrough/groundcheck/citation_check.py.md and walkthrough/groundcheck/credibility/)
| Term | Meaning | Desk analogy |
|---|---|---|
| Citation / attribution | The answer pointing at a specific source for a sentence | A footnote |
| Attributable | The cited text supports the claim (AttributionBench's label) | The footnoted page backs the sentence |
| Citation precision | Citations whose source supports the claim ÷ all citations | Share of footnotes that are right |
| Citation recall | Supported claims with a supporting citation ÷ claims some source supports | Share of backed sentences footnoted correctly |
| Wrong source | Cited source does not support, but another source does | Footnote points at the wrong page |
| Out-of-distribution (OOD) test | A test set from different source datasets than training/tuning | Checking the desk on a different newspaper's drafts |
| Site type | The kind of publisher (official, academic, news, forum, blog, satire…) | Archive notes on the corkboard |
| Registrable domain | The part of a host a person or organisation registers ("bbc.co.uk" in "news.bbc.co.uk") | The publisher's front door |
| Public suffix | A suffix under which anyone can register (".com", ".co.uk") | The street, not the house |
| Label-aligned suffix match | "a.b.com" matches "b.com" only at a dot boundary | "Bob's Bakery" is not "Bakery" |
| Coverage | Share of items where the rules say something other than "other" | How often the archivist has a note at all |
| Precision when asserting | When the rules name a type, how often a person agrees | How often the archivist's notes are right |
| Circularity | The same person writes the rules and the labels that test them | Marking your own exam |
| Vendoring | Copying a third-party file into the repo, with its licence | Keeping a photocopy of the reference list, with its credit line |
| LGPL | A licence that lets the file be used inside other projects but keeps the file itself under the LGPL | — |

## API and serving (built in M6; see walkthrough/api/ and walkthrough/groundcheck/pipeline.py.md)
| Term | Meaning | Desk analogy |
|---|---|---|
| Groundedness | Claims some source supports ÷ claims | Share of the draft the archive backs |
| Aggregation | Turning per-source verdicts into one claim label (support wins, then contradiction, then NEI) | Editor reads all the fact-checker's slips for one sentence |
| Liveness vs readiness | "Process is up" vs "can do useful work, with what" | Lights on vs desk staffed |
| SSRF | Tricking a server into fetching internal addresses for you | Sending the runner into the back office |
| robots.txt | A site's rules for automated clients (RFC 9309) | House rules on the archive door |
| User-Agent | The name a client sends with each request | The runner's badge |
| DNS rebinding | A name that resolves to a public address at check time and an internal one at fetch time | A badge check fooled by a changed door number |
| Fixed-window rate limit | Count requests per key per clock minute | A tally at the door, wiped every minute |
| Sliding window / token bucket | Smoother limits without the 2× burst at window edges | — |
| Fail open / fail closed | On error, allow / deny | Broken turnstile left open; broken cash box locked |
| Semaphore | A counter allowing N holders at once | Two chairs at the desk |
| 503 + Retry-After | "Busy, come back in N seconds" | "Take a seat, we'll call you" |
| 429 | "Too many requests" | Turned away at the door |
| 422 | Request body failed validation | Form filled in wrongly |
| Cache key / TTL | What a cached value is filed under / how long it lives | Card index label / when the card is thrown away |
| LRU | Evict the least recently used entry when full | Oldest untouched card goes first |
| Decorator pattern | A wrapper with the same interface that adds behaviour | A cover sheet clipped to the slip |
| Atomic increment (INCR, INCRBYFLOAT) | Read-add-write in one step no one can interleave | One pen for the tally |
| Pipeline (Redis) | Several commands in one round trip | Handing over a list instead of asking one at a time |
| JSONB | Postgres binary JSON column, queryable | Filing the whole memo in the folder |
| Connection pool | A few reused database connections | Keeping the cabinet drawer open |
| Parameterised query | SQL with placeholders; data never becomes code | Writing the name in the box, not on the instructions |
| Retention | How long data is kept before deletion | Shredding memos after 30 days |
| CORS | Browser rule on which other sites' pages may call an API | Which offices may phone the desk |
| p50 / p95 | Median / 95th-percentile latency | Typical wait / bad-day wait |
| Cold / warm cache | First request (nothing cached) / repeat | First read vs looking up the card |
| Double-checked locking | Check, lock, check again, so a one-time setup runs once | Two clerks don't both fetch the same book |

## Frontend (built in M7; see walkthrough/web/)
| Term | Meaning | Desk analogy |
|---|---|---|
| Next.js App Router | Routes from folders under `app/`; `page.tsx` is a page, `layout.tsx` wraps pages | The newspaper's page layout grid |
| Server component | Runs on the server only and sends HTML, no JS for itself (the default) | A printed page |
| Client component (`"use client"`) | Also runs in the browser; can hold state and handle clicks | An interactive desk terminal |
| Hydration | React attaching event handlers to server-made HTML in the browser | Plugging in the terminal |
| SSG / `generateStaticParams` | Rendering pages to HTML at build time | Printing the binder in advance |
| Dynamic route `[id]` | One page file for many URLs | One form template, many filled copies |
| `useState` / `useEffect` | Remembered values / side effects with cleanup | Notes on the desk / a timer you must switch off |
| Lifting state up | Shared state lives in the closest common parent | The editor holds the pointer, not each clerk |
| Discriminated union | A type whose `status` field decides which other fields exist | A form whose sections depend on a tick box |
| AbortController | Cancels an in-flight fetch | Calling the runner back |
| OpenAPI | Machine-readable description of an HTTP API | The published form template |
| Code generation (openapi-typescript) | Types written by a tool from the schema, never by hand | Photocopying the template instead of redrawing it |
| Tailwind utility classes | Small single-purpose classes (`p-4`, `text-sm`) composed in markup | Pre-cut letter blocks |
| Responsive breakpoints (`sm:`, `md:`, `lg:`) | Styles that apply from a screen width up | Tabloid vs broadsheet layout |
| `prefers-color-scheme` / `dark:` | Follow the OS light or dark setting | Night edition |
| ARIA (`role`, `aria-pressed`, `aria-label`, `aria-live`) | Attributes that tell assistive tech what an element is and does | Braille labels on the desk |
| Landmarks / skip link | `nav`, `main`, `footer`, plus a link to jump to content | Section tabs in the binder |
| `NEXT_PUBLIC_` variable | Compiled into the browser bundle, so never secret | Printed on the front page |
| `rel="noopener noreferrer nofollow"` | Safe outbound links to user-supplied URLs | Not lending the opened page our keys |
| jsdom / Testing Library | A fake DOM for tests / queries by role and label like a user | A rehearsal desk |
| Reliability diagram / ECE | Stated confidence vs share correct; average gap to the diagonal | Does "80% sure" mean right 8 in 10? |
| Dot-and-whisker chart | A score with its confidence interval | A score with its error bar |
| Drift | Two copies of the same fact getting out of step | The wall chart no longer matching the files |


## Error analysis and evidence reading (M8; see walkthrough/eval/scripts.md "M8 scripts")
- **Dilution:** a passage that supports the claim on its own is hidden when it is joined with other passages into one premise.
- **Hybrid reading:** entailment from the better of the joined premise and the best single passage; contradiction from the joined premise only.
- **Wordless passage:** a chunk with fewer than two real words, such as `{` or `},` from a JSON source.
- **Pre-registered rule:** the decision rule written and committed before any candidate is scored, so the result cannot shape the rule.
- **Gate:** one condition of that rule (quality, no regression, latency) that a candidate must pass.
- **Paired bootstrap of macro-F1:** resample groups, compute both systems' macro-F1 on the same resample, keep the difference. The 95% interval of that difference decides "real gain or tie".
- **Negative result:** the rule picked nothing. It is reported as such; the rule is not changed afterwards.


## Deployment (M9; see DEPLOYMENT.md and walkthrough/deploy/api.Dockerfile.md)
- **Baked-in models:** model files downloaded during `docker build` and stored in the image, so containers never download at start.
- **`HF_HUB_OFFLINE`:** makes the Hugging Face library use only its local cache.
- **`$PORT`:** the port a hosting platform tells the app to listen on.
- **Liveness vs readiness:** `/health` means the process is up; `/ready` means the models are loaded and shows which backends are in use.
- **Container footprint:** image size, start time and memory, measured to choose a plan size.
- **RssAnon:** a process's own (anonymous) resident memory, excluding file cache. Used to check that the 680 MiB is real.
- **Smoke test:** a small, fast check that the main path still works and still reproduces saved results. It is not a full evaluation.
- **CI/CD gate:** deployment `needs` every check to pass.
- **Secrets gate:** the job skips itself, with a message, when the secret is missing.
- **No-API mode:** a production build without `NEXT_PUBLIC_API_URL`. The site serves pre-computed results and says checking is off.
- **Vercel Hobby:** Vercel's free plan for personal, non-commercial projects.
- **Promote to Production:** Vercel's instant rollback to an earlier deployment.
