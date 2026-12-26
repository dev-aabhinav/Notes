# `rag/models.py`

The two small AI models that do the searching. They run on your own CPU, cost nothing and need no network after the download.

## The two models
**The embedder** turns a text into 384 numbers, its **embedding**. Texts with a similar meaning get similar numbers. Think of a library where each book has a place on the floor and related books stand close together, only with 384 directions instead of two.

**The re-ranker** (a **cross-encoder**) reads the question and one text *together* and gives one number for how well they fit. That is more accurate, because it can compare word by word. It is also slower: the embedder has done its work before the question arrives, while the re-ranker must read each pair anew. So it only sees a short list.

In the ward: the embedder is the nurse who knows on which shelf to look. The re-ranker is the doctor who opens the ten files she brings.

## Block by block
**`EMBEDDER`, `RERANKER`**: name, exact version and SHA-256 of each file. A SHA-256 is a fingerprint of the content. *Without the version*, a new upload would silently change our results. *Without the hash*, we would run whatever the server sends.

**`QUESTION_PREFIX`**: this model was trained with that sentence in front of questions and nothing in front of documents. This is in the description of the model. Forget it, and the results get a little worse with no error message.

**`Embedder(Protocol)`**: a description of what an embedder can do, without saying how. The real one and the simple one in the tests both fit. This is "duck typing" that the type checker can verify.

**`Model.__init__`**
- The **tokenizer** cuts text into **tokens**, words or parts of words, and gives each a number.
- **Truncation**: at most 512 tokens. More would crash the model.
- **Padding**: shorter texts are filled up, because a batch is a table and all rows need the same length.
- **ONNX** is a file format for finished models, and `onnxruntime` runs them. The usual library, `sentence-transformers`, needs PyTorch, which can also *train* models. We do not train, so we do not need it.

**`run`** passes three tables: the tokens, the **attention mask** (1 real, 0 filling) and the type (0 question, 1 document). *With a wrong mask*, the filling would change the meaning of short texts.

**`BgeEmbedder.documents`**
- `[:, 0]`: the model returns numbers for every token. This one was trained to collect the meaning of the whole text in the first token. Other models use the average. *With the wrong choice*, everything still runs and is simply worse.
- Dividing by `norm` gives each list the length 1, so only the direction counts.

**`EntailmentModel`** (M6) judges claims, see `verify/claims.py.md`. It comes from another family and has its own filling token, number 1. *With the wrong one*, the positions of the words would be counted wrongly.

**`ORT_DISABLE_TELEMETRY`** (M6): ONNX Runtime sends usage data to Microsoft by default. The switch must be set *before* `import onnxruntime`, so this import stands below the others. I noticed it only because of a warning in the container's log.

**`download`** checks the hash before saving, never afterwards. A file that is already there and correct is skipped.

## How do we know that it is right?
Since a mistake here gives no error message, I compared my results with `sentence-transformers` in a separate environment: three texts, among them a very long one, and one question. The embeddings were the same (cosine similarity 1.000000), and the re-ranker's numbers agreed to five decimal places.
