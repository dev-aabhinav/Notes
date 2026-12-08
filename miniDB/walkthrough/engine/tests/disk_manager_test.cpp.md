# Walkthrough: `engine/tests/disk_manager_test.cpp`

**Read this test walkthrough first**: it explains the GoogleTest features every other test file uses.

## GoogleTest in 2 minutes

```cpp
#include <gtest/gtest.h>
namespace minidb { namespace {
```
- The test code is inside `minidb` (no `minidb::` prefixes needed) and an **anonymous namespace** (test
  helpers like `FillPattern` cannot clash with helpers of the same name in other test files, since all
  test files link into one `unit_tests` binary).

```cpp
class DiskManagerTest : public ::testing::Test {
protected:
    void SetUp() override {
        path_ = "disk_manager_test_" + std::to_string(::getpid()) + "_" +
                ::testing::UnitTest::GetInstance()->current_test_info()->name() + ".db";
        std::remove(path_.c_str());
    }
    void TearDown() override { std::remove(path_.c_str()); }
    std::string path_;
};
```
- A **fixture**: a class whose `SetUp()` runs before each test and `TearDown()` after it. Each `TEST_F`
  gets a **fresh object**, so tests cannot leak state into each other.
- The file name includes the **process id** and the **test's own name**. `ctest -j4` runs tests in
  parallel as separate processes; unique names mean they never share a file. (A fixed name like
  `test.db` would make parallel tests corrupt each other's data, which is a classic flaky-test cause.)
- `std::remove` in `SetUp` cleans up after a previous crashed run; in `TearDown` it keeps the build
  directory clean.

```cpp
TEST_F(DiskManagerTest, NewFileHasNoPages) { DiskManager dm(path_); EXPECT_EQ(dm.NumPages(), 0); }
```
- `TEST_F(Fixture, Name)` = a test using the fixture. `TEST(Suite, Name)` = a test without one.
- `EXPECT_EQ(a, b)`: records a failure but keeps running the test. `ASSERT_EQ`: records a failure and
  **stops this test immediately**. Rule: use `ASSERT_` when continuing would crash or be meaningless
  (e.g. inside a loop of 4096 byte checks, to avoid 4096 failure messages).
- `EXPECT_THROW(expr, Type)`: passes only if `expr` throws `Type`.
- `<< "page " << p` after an assertion adds context to the failure message.

## The tests

| Test | What it does | Edge case covered |
|---|---|---|
| `NewFileHasNoPages` | open a new file | page count starts at 0 |
| `AllocateReturnsSequentialIds` | 3 allocations | ids 0, 1, 2; count 3 |
| `WriteThenReadRoundTrip` | write 4 different patterns in order 2,0,3,1, read back | out-of-order writes; offsets correct; exact counters (4 writes, 4 reads) |
| `UnwrittenPageReadsAsZeros` | allocate, read without writing into a buffer pre-filled with 0x7F | the EOF branch must zero the buffer, not leave garbage |
| `DataSurvivesReopen` | write, `Sync`, destroy, reopen | page count recovered from file size; bytes intact |
| `DataStillReadableAfterDroppingOsCache` | write, drop OS cache, read | `DropOsCache` returns true and loses nothing |
| `InvalidPageIdThrows` | read page 1 of 1, page -1, write page 5 | bounds check incl. `kInvalidPageId` |

`FillPattern(buf, seed)` writes `(i * 31 + seed) % 251` into each byte: different for every page and
every position, so a write at the wrong offset (e.g. page 2's data landing in page 0) is detected.
251 is prime, so the pattern does not repeat with period 4096.

**Why `char in[kPageSize]` on the stack is fine:** 4 KB per buffer, well within the default 8 MB stack.

## What is not tested (and why)
- Short reads/writes and `EINTR`: hard to provoke on a local disk. The loop is simple and reviewed;
  a fault-injection layer would be the next step.
- Disk full (`ENOSPC`): would need a tiny file system. Noted for M2's crash tests.
