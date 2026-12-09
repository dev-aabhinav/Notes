# Walkthrough: `engine/tests/tsan.supp` (M3)

ThreadSanitizer suppression file. It suppresses **only lock-order (deadlock) reports that involve page
latches** (`deadlock:minidb::Page::RLatch` etc.). Data races are never suppressed, and lock order among the
other mutexes is still checked.

**Why page latches only.** TSan identifies a mutex by its address, i.e. by buffer-pool frame. The tree
latches pages in tree order (parent before child), but frames are reused for different pages: a frame that
held a parent can later hold a leaf. TSan then sees "frame A before B" and later "B before A" and reports a
cycle. At any single moment the order follows the tree, which only changes shape under those same latches,
which is the classic deadlock-freedom argument for latch crabbing. An address-based detector cannot see that.

**How the decision was made.** The first TSan run reported many such cycles; every report I examined was
a `Page::WLatch`/`RLatch` pair (I read several in full, not all of them). Then the file was added, a report with empty stacks appeared
only when several tests ran in one process (a new pool's frames at an old pool's addresses), and running each
test in its own process (as ctest and CI do) gave 134/134 clean with `halt_on_error=1`.

The file also documents the lock hierarchy: checkpoint latch -> hash directory latch -> page latches (tree
order) -> buffer pool mutex -> log mutex.

## M5
Added `deadlock:minidb::BPlusTreeIterator::SkipToValid`. The scan only try-latches while holding a
leaf, so it cannot deadlock; the existing `Page::TryRLatch` entry stopped matching when the compiler
inlined it into `SkipToValid` (the report's top frame was `SkipToValid` itself). Lesson: suppress by a
function that is sure to appear in the stack, and say why.
Also learned: running a TSan test with `--gtest_repeat` inside one process exhausts TSan's stack
history and produces reports with `<null>` stacks that no suppression can match; ctest runs each test
in its own process, which is what CI does.
