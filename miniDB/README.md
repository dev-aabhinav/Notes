# miniDB learning notes (private)

Notes for the public project https://github.com/dev-aabhinav/miniDB. Never copy these into the public repo.

## Reading order
1. `GLOSSARY.md` - skim once, come back whenever a word is unclear.
2. `milestones/M0-summary.md` - setup, stack decisions, CI.
3. `milestones/M1-summary.md` - the engine as it was ported, with the reading order below.
4. `CPP_FEATURES.md` - every C++ feature used, and the walkthrough where it is first explained.
5. `walkthrough/` - per-file explanations, mirroring the miniDB repo's paths. Read in this order:
   1. `engine/include/minidb/config.h.md`, `page.h.md`, `disk_manager.h.md`, `engine/src/disk_manager.cpp.md`
   2. `replacer.h.md`, `lru_cache.h.md`, `lru_replacer.h.md` + `.cpp.md`, `lru_k_replacer.h.md` + `.cpp.md`
   3. `buffer_pool_manager.h.md` + `.cpp.md`, `page_guard.h.md`
   4. `b_plus_tree_page.h.md`, `b_plus_tree.h.md`, `engine/src/b_plus_tree.cpp.md`
   5. `hash_table_page.h.md`, `extendible_hash_table.h.md` + `.cpp.md`
   6. `engine/tests/` (start with `disk_manager_test.cpp.md`), then `tree_test_util.h.md`
   7. `engine/tools/tree_shape.cpp.md`, then `bench/` (start with `bench_util.h.md`)
   8. Build and CI: `CMakeLists.txt.md`, `engine/CMakeLists.txt.md`, `bench/CMakeLists.txt.md`,
      `.github/workflows/ci.yml.md`, `.gitignore.md`
6. Later milestone summaries `milestones/M2-summary.md` ... `M11-summary.md`.
7. `INTERVIEW_PREP.md` (completed in M11).

## Status
| Milestone | Summary | Teach-back done |
|---|---|---|
| M0 Repo setup and decisions | [M0-summary.md](milestones/M0-summary.md) | no |
| M1 Understand the existing engine | [M1-summary.md](milestones/M1-summary.md) | no |
