# api/prefetch_models.py (M9)

## What this file is for
It downloads the models that the default API configuration needs, and runs one tiny check through them. The Docker build calls it, so production containers start with everything on disk.

**Desk analogy:** stocking the fact-checker's desk before the office opens.

## Block by block
- `make_verifier("nli", settings)` builds exactly what the API builds: the default NLI model and the default retriever, `bm25-rerank`. So the prefetched set can never drift from what the API loads. There is no second list of model names to keep in sync.
- The evidence has six sentences, more than `top_k = 5`. That forces retrieval to rank, so the cross-encoder re-ranker is loaded and run too. With five or fewer sentences `EvidenceSelector` skips ranking, and the re-ranker would not be prefetched.
- `verifier.verify(...)` really runs both models. A truncated download or a wrong ONNX file fails here, at build time.
- It prints the label, so the build log shows it worked ("supported").

## What would break without it
- Every new container would download about 180 MB from Hugging Face on its first request. That is slow, it fails on hosts with no outbound network, and it depends on a third party being up.
- `HF_HUB_OFFLINE=1` in the image would then make the first request fail outright.

## Tests
- CI's "Build and health-check API image" job runs it inside `docker build`.
- That job then starts the image with `--network none` and runs a real `/check`, which proves the models are really inside.
