# `groundcheck/retrieval/models.py`: running transformer models without PyTorch

## What this file is for
**Analogy.** Two specialist assistants the researcher can call on:
- the **indexer** turns any sentence into a point on a "meaning map", so sentences about the same thing land close together;
- the **reader** reads a statement and one strip *side by side* and says how relevant the strip is.

The reader is more accurate but slower, because it has to read every pair.

**Technical.**
- An **encoder** (bi-encoder) maps a text to a 384-number vector.
- A **cross-encoder** maps a (query, passage) pair to one relevance logit.

Both are small BERT-style transformers (6 layers, 22M parameters), run with **ONNX Runtime** from official ONNX exports pinned to a git commit on Hugging Face.

## Why ONNX Runtime instead of `sentence-transformers` (ADR 0025)
- `sentence-transformers` needs PyTorch. A default PyTorch install on Linux pulls CUDA libraries of several GB, which are useless on a CPU-only laptop and bloat the Docker image.
- The model repos already publish `onnx/model.onnx`, an exported computation graph. `onnxruntime` (about 20 MB) runs it on CPU, often faster than PyTorch for small batches.
- M4's NLI model will use the same runtime anyway (ADR 0012).
- **Cost of this choice:** we re-implement two things sentence-transformers did for us. Pooling (below) and query prefixes must match each model card exactly, or the vectors are subtly wrong. The tests and the sanity check guard this.

## Concepts
- **Tokenizer:** splits text into sub-word pieces and maps them to ids ("unbelievable" → "un", "##believ", "##able"). `tokenizer.json` holds the vocabulary and rules; the `tokenizers` library (Rust, fast) applies them. Lowercasing for bge is part of its `tokenizer.json`.
- **Inputs:**
  - `input_ids` are the token ids;
  - `attention_mask` is 1 for real tokens and 0 for padding;
  - `token_type_ids` are 0 for the first text and 1 for the second, which tells a cross-encoder where the query ends and the passage begins.
- **Truncation and padding:** inputs longer than `max_length` tokens are cut. In a batch, shorter inputs are padded to the longest one, and the mask tells the model to ignore the padding.
- **Pooling:** the model outputs one vector *per token*. One vector per text comes from:
  - `cls`: take the first token's vector (bge was trained this way);
  - `mean`: average the real tokens' vectors, ignoring padding (MiniLM was trained this way).

  Using the wrong one silently degrades results. That is why the pooling mode is copied from each model's `1_Pooling/config.json` into `ModelSpec`.
- **Normalisation:** vectors are scaled to length 1, so the dot product of two vectors *is* their cosine similarity.

## Block by block
- `ModelSpec` (frozen dataclass): repo, **revision (commit hash)**, licence, max_length, pooling and query_prefix. A pinned commit means the files can never change under us, the same principle as the pinned datasets in M1.
- `MODELS`: four entries. The bge model appears twice, with and without its recommended query instruction ("Represent this sentence for searching relevant passages: "), because whether the instruction helps on claim→sentence search was a question to measure, not assume.
- `TextEncoder` / `PairScorer` (`Protocol`s): what the rankers need. Tests pass tiny fakes, so CI never downloads 300 MB of models.
- `OnnxModel.__init__`:
  - `hf_hub_download(repo, file, revision=..., cache_dir=...)` downloads once and reuses the cached files afterwards;
  - `enable_truncation` / `enable_padding` set up the tokenizer;
  - `intra_op_num_threads=0` lets ONNX Runtime use all cores;
  - `CPUExecutionProvider` is explicit, so a stray GPU provider is never picked.
- `_run`: builds the three int64 arrays and runs the graph.
- `_batches`: sorts inputs **by length** before batching, so each batch pads to a similar length and wastes less compute. Results are written back by original index (`vectors[batch] = ...`), so the order is preserved.
- `Encoder.encode(texts, queries=False)`: adds the prefix to queries only, pools, then normalises.
- `CrossEncoder.score(pairs)`: `encode_batch` with `(query, passage)` tuples builds `[CLS] query [SEP] passage [SEP]` with the right token types. The output is one logit per pair. A logit is an unbounded score, not a probability; only the order matters for re-ranking.

## Sanity check done when the code was written (not a benchmark)
For "How many people live in Berlin?", the cross-encoder scored "Berlin has a population of 3.5 million." at 8.68 and "Berlin is well known for its museums." at −4.32. The second matches the value published in the model's own documentation (−4.320) to three decimals, which is good evidence the ONNX path matches the original. An opt-in test (`GROUNDCHECK_TEST_MODELS=1`) checks that each real model ranks the obvious passage first.

## M4 changes: NLI models
- **Six new entries** `nli-deberta-v3-{xsmall,small,base}` and `…-int8`: the official cross-encoder NLI exports, pinned to commits. Trained on SNLI and MultiNLI only, so neither FEVER nor RAGTruth leaked into training (checked on the model cards, which list only those two datasets).
- **`-int8`** is the maintainers' dynamically quantized export (`model_quint8_avx2.onnx`): weights stored as 8-bit integers, activations quantized on the fly. About a third of the file size. "avx2" names the CPU instructions it was tuned for, which every x86-64 CPU of the last decade has; ARM laptops run it too, just without that tuning.
- **`labels`** on `ModelSpec`: the column order of the model's output, copied from its `config.json` (`id2label`: contradiction, entailment, neutral). Code looks columns up by name (`labels.index("entailment")`), so a model with another order cannot be misread.
- **Inputs filtered by name.** DeBERTa-v3 exports take no `token_type_ids` (BERT-style models do). `OnnxModel` now feeds only the inputs the graph declares (`session.get_inputs()`).
- **`NLIModel.probabilities(pairs)`**: (premise, hypothesis) pairs → softmax probabilities. Premise first, as the model was trained. With a pair over 512 tokens the tokenizer trims the longer side (the evidence), so the claim stays whole.
- **`softmax`**: subtracts each row's maximum before `exp` so large logits cannot overflow; the result is mathematically the same because the factor cancels.

**Checked by hand and in an opt-in test:** all six models give the labels the model card documents for its two example pairs (entailment, contradiction).
