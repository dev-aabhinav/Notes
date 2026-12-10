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
6. `milestones/M2-summary.md`, then the M2 walkthroughs in this order:
   1. `engine/include/minidb/page_header.h.md`, `crc32.h.md`
   2. `log_record.h.md` + `engine/src/log_record.cpp.md`, `log_manager.h.md` + `.cpp.md`
   3. `engine/src/page_guard.cpp.md` and the "M2 changes" sections of `page_guard.h.md`,
      `buffer_pool_manager.h.md` / `.cpp.md`, `disk_manager.h.md`
   4. "M2 changes" in `b_plus_tree.h.md`, `engine/src/b_plus_tree.cpp.md`, `b_plus_tree_page.h.md`,
      `hash_table_page.h.md`
   5. `transaction.h.md`, `transaction_manager.h.md` + `.cpp.md`
   6. `recovery_manager.h.md` + `engine/src/recovery_manager.cpp.md` (the core of M2)
   7. `database.h.md` + `.cpp.md`
   8. tests: `wal_test.cpp.md`, `crash_workload.h.md`, `recovery_test.cpp.md`, `crash_recovery_test.cpp.md`;
      then `engine/tools/crash_test.cpp.md`, `bench/bench_recovery.cpp.md`
7. `milestones/M3-summary.md`, then the M3 sections ("M3 changes") of: `page.h.md`, `page_guard.h.md` +
   `.cpp.md`, `buffer_pool_manager.h.md`, `engine/src/b_plus_tree.cpp.md` (the core of M3),
   `log_manager.cpp.md`, `transaction.h.md`, `database.cpp.md`, `recovery_manager.cpp.md`,
   `extendible_hash_table.cpp.md`; then `engine/tests/concurrency_test.cpp.md`, `engine/tests/tsan.supp.md`,
   `bench/bench_pool_contention.cpp.md`, `bench/bench_concurrency.cpp.md`
8. `milestones/M4-summary.md`, then: `engine/include/minidb/lock_types.h.md` + `.cpp.md`, `lock_manager.h.md`
   + `engine/src/lock_manager.cpp.md`, `transactional_tree.h.md` + `.cpp.md`, the M4 sections of
   `transaction.h.md`, `transaction_manager.*.md`, `database.*.md`; then `engine/tests/lock_manager_test.cpp.md`,
   `engine/tests/isolation_test.cpp.md`, and the M4 section of `crash_recovery_test.cpp.md`
9. `milestones/M5-summary.md`, then: `engine/include/minidb/key_codec.h.md`, `schema.h.md`, `rid.h.md`,
   `slotted_page.h.md`, `table_heap.h.md`, `catalog.h.md`, `table_manager.h.md` (+ their `.cpp.md`), the M5
   sections of `b_plus_tree_page.h.md`, `b_plus_tree.*.md`, `recovery_manager.cpp.md`, `log_manager.cpp.md`;
   then the tests `schema_test`, `table_heap_test`, `catalog_test`, `b_plus_tree_bytes_test`, and the M5
   sections of `recovery_test` and `crash_recovery_test`
10. `milestones/M6-summary.md`, then the SQL layer in pipeline order: `sql/lexer.h.md`, `sql/ast.h.md`,
    `sql/parser.h.md`, `sql/expression.h.md`, `sql/binder.h.md`, `sql/stats.h.md`, `sql/planner.h.md`,
    `sql/executor.h.md`, `sql/session.h.md` (+ their `.cpp.md`); then `sql_differential_test.cpp.md` and
    `bench/bench_sql.cpp.md`
11. `milestones/M7-summary.md`, then: `engine/include/minidb/events.h.md` + `.cpp.md`, `sql/deadline.h.md` +
    `.cpp.md`, the M7 sections of `sql/session.*.md`, `catalog.*.md` (DROP TABLE), `table_manager.cpp.md`,
    `key_codec.*.md`, `buffer_pool_manager.*.md` (Snapshot and the data race), `log_manager.*.md`,
    `lock_manager.cpp.md`, `database.*.md`; then the server in this order: `server/CMakeLists.txt.md`,
    `json.h.md` + `.cpp.md`, `visitors.h.md` + `.cpp.md`, `seed.*.md`, `crash_lab.h.md` + `.cpp.md`,
    `crashlab_worker.cpp.md`, `api.h.md` + `.cpp.md`, `main.cpp.md`; then the tests `events_test.cpp.md`,
    `sql_policy_test.cpp.md`, `server/tests/server_test.cpp.md`, and `bench/server_startup.sh.md`,
    `bench/crashlab_runs.sh.md`
12. `milestones/M8-summary.md`, then `WEB_FEATURES.md`, then: `server/include/minidb_server/load_test.h.md` +
    `.cpp.md`, the M8 sections of `b_plus_tree.*.md`, `api.*.md`, `server_test.cpp.md`; then the dashboard in this
    order: `web/package.json.md`, `tsconfig.json.md`, `vite.config.ts.md`, `index.html.md`, `src/main.tsx.md`,
    `src/lib/api.ts.md`, `src/lib/live.ts.md`, `src/App.tsx.md`, `src/components/*.md`, `src/lib/treeLayout.ts.md`,
    `src/tabs/*.md`, `src/styles.css.md`, the unit tests, `playwright.config.ts.md`, `e2e/dashboard.spec.ts.md`;
    then `bench/loadtest.sh.md` and the M8 section of `.github/workflows/ci.yml.md`
13. `milestones/M9-summary.md`, then: the M9 sections of `engine/include/minidb/log_manager.h.md`,
    `engine/src/log_manager.cpp.md` (the core), `transaction_manager.cpp.md`, `database.*.md`,
    `recovery_manager.cpp.md`; `engine/tests/txn_logging_test.cpp.md`; the M9 section of
    `engine/tests/crash_workload.h.md` (the hidden race); then `server/include/minidb_server/checkpointer.h.md`,
    `server/src/checkpointer.cpp.md`, and the M9 sections of `seed.cpp.md` and `bench/server_startup.sh.md`
14. `milestones/M10-summary.md`, then: `deploy/Dockerfile.md`, `.dockerignore.md`, `deploy/compose.yaml.md`,
    `deploy/Caddyfile.md`, `deploy/.env.example.md`, `deploy/setup-vm.sh.md`, `deploy/deploy.sh.md`,
    `deploy/backup.sh.md`, `deploy/restore.sh.md`, `.github/workflows/deploy.yml.md`, `web/vercel.json.md`
15. `milestones/M11-summary.md`, then `INTERVIEW_PREP.md` (pitches, whiteboard, numbers, stories), and the miniDB
    repository's `docs/SYSTEM_DESIGN.md`.

## Status
| Milestone | Summary | Teach-back done |
|---|---|---|
| M0 Repo setup and decisions | [M0-summary.md](milestones/M0-summary.md) | no |
| M1 Understand the existing engine | [M1-summary.md](milestones/M1-summary.md) | no |
| M2 Write-ahead log and crash recovery | [M2-summary.md](milestones/M2-summary.md) | no |
| M3 Concurrency | [M3-summary.md](milestones/M3-summary.md) | no |
| M4 Transactions and locking | [M4-summary.md](milestones/M4-summary.md) | no |
| M5 Tables, catalog, indexes | [M5-summary.md](milestones/M5-summary.md) | no |
| M6 SQL | [M6-summary.md](milestones/M6-summary.md) | no |
| M7 HTTP API and live events | [M7-summary.md](milestones/M7-summary.md) | no |
| M8 Web dashboard | [M8-summary.md](milestones/M8-summary.md) | no |
| M9 Performance: read-only transactions, log truncation | [M9-summary.md](milestones/M9-summary.md) | no |
| M10 Deployment | [M10-summary.md](milestones/M10-summary.md) | no |
| M11 Final documentation and interview preparation | [M11-summary.md](milestones/M11-summary.md) | no |
