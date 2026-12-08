# Walkthrough: `engine/tests/page_guard_test.cpp`

Proves the RAII guarantees of `PageGuard`. The trick used throughout: a **1-frame pool**. If a pin
leaked, the next `NewPage` would throw `BufferPoolFullError`, so `EXPECT_NO_THROW(bpm.NewPage(...))`
is a direct "no pin leaked" check.

| Test | Scenario | Proves |
|---|---|---|
| `UnpinsWhenScopeEnds` | guard inside `{ }` | destructor unpins |
| `UnpinsWhenAnExceptionIsThrown` | `throw` while a guard is alive, caught outside | stack unwinding runs the destructor: no leak on error paths |
| `MoveTransfersOwnershipWithoutExtraUnpin` | `b = std::move(a)` with a second raw pin | move does not unpin; `a` becomes invalid; only `b` unpins (pin 2 -> 1, not 0) |
| `MoveAssignReleasesTheOldPage` | `guard = NewPageGuard(...)` over an existing guard | the old page is unpinned (pin 0) |
| `ReleaseTwiceUnpinsOnce` | `Release(); Release();` | idempotent |
| `MarkDirtyChangeSurvivesEviction` | modify + `MarkDirty`, evict, refetch | change persisted |
| `ForgettingMarkDirtyLosesTheChange` | modify without `MarkDirty`, evict, refetch | change lost: documents *why* MarkDirty is mandatory |

`ForgettingMarkDirtyLosesTheChange` is a "negative" test: it asserts the bug behaviour on purpose, so
anyone reading the tests learns the rule. (If one day pages tracked dirtiness automatically, this test
would be the one to update.)

`EXPECT_FALSE(a.IsValid())` after a move: using a moved-from object is legal in C++ only for things
documented as safe; our guard documents "empty after move", and `IsValid` is safe on an empty guard.
