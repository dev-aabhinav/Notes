# `groundcheck/evaluation/sources.py`: pinned, checksum-verified raw data

## What this file is for
**Analogy.** Before testing anyone, the editor-in-chief photocopies the old drafts and stamps each copy with a unique fingerprint. Every later test checks the fingerprint first, so nobody can be tested on a quietly edited copy.

**Technical.** A registry of every raw file we use (URL at a fixed git revision, SHA-256 checksum, licence), plus functions to download a file and to hand out a verified path.

## Concepts
- **Pinning a revision:** Hugging Face and GitHub URLs can point at a branch (`main`, which changes) or at a commit hash (which never changes). We use commit hashes: `FEVER_REVISION`, `RAGTRUTH_REVISION`.
- **Cryptographic hash / checksum (SHA-256):** a 64-hex-character fingerprint of a file's bytes. Changing a single byte changes the fingerprint completely, and it is practically impossible to make two different files with the same one. Comparing fingerprints proves we have byte-identical data.
- **Atomic write via a temporary file:** download to `name.part`, verify, then rename. A rename is a single filesystem operation, so a crash mid-download never leaves a file at the real path that looks complete but is not.

## Block by block
- `RawFile` is a frozen `@dataclass`: a lightweight immutable record (no validation needed, so not Pydantic).
- `RAW_FILES`: five entries (FEVER train/valid/test, RAGTruth response/source_info). The checksums were computed from the files I downloaded while setting up M1.
- `sha256_of(path)`: reads 1 MiB at a time (`iter(lambda: f.read(1 << 20), b"")` keeps calling `read` until it returns empty bytes) so a 97 MB file never sits in memory at once. `1 << 20` is 2^20 = 1,048,576.
- `raw_path(key, raw_dir)`: what loaders call. Missing file → `FileNotFoundError` telling you to run `prepare_data.py`; wrong checksum → `ValueError`. Every load re-checks the checksum (a fraction of a second).
- `download(key, raw_dir)`: skips the download if a verified copy exists; otherwise streams the URL into the `.part` file with `shutil.copyfileobj`, checks the hash, deletes the partial file on mismatch, renames on success. A `User-Agent` header identifies the client politely and generically.

## Tests (`tests/test_sources.py`)
`sha256_of` agrees with `hashlib`; a missing file and a modified file each produce the right error; every pinned entry has a full 64-character hash, a licence and a pinned revision in its URL.

## What would break if we removed the checksum check
If the upstream dataset were edited, everyone would silently evaluate on different data, and numbers from different weeks would not be comparable, with no error anywhere.

## M3 change: the BEIR Wikipedia dump and file groups
- `BEIR_FEVER_REVISION` pins the BeIR/fever dataset commit; `RAW_FILES["beir_fever/corpus.parquet"]` pins its SHA-256 (1.9 GB, 5.4M pages).
- **Why BEIR and not the FEVER copy on the Hub:** the first copy tried was truncated (it ended at "Pedro_E._Pico"), so 252 of 666 dev queries had no page. The BEIR copy is complete; every gold sentence was found by its text. Lesson: check coverage before trusting a data file.
- `RawFile.group` (`"core"` or `"wiki"`): `prepare_data.py` downloads only `core`, so nobody fetches 1.9 GB to run the verification benchmarks. `prepare_retrieval.py` downloads `wiki`.
- `tests/test_sources.py` now checks that every file has a known group.

## M5 change: AttributionBench
- `ATTRIBUTION_BENCH_REVISION` pins osunlp/AttributionBench at commit `62569e6`; three entries `attribution_bench/{dev,test,test_ood}.jsonl` with their SHA-256, licence Apache-2.0, group `"attribution"`.
- `prepare_data.py` does not download them; `run_citation_eval.py` and `tune_citation.py` call `download()` on first use (12 MB in total).
- `tests/test_sources.py` accepts the new revision constant and group.
