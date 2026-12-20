# `api/internal/httpapi/trending_cache_test.go`

## What this file is for (plain English first)
Proves the lobby board behaves: written once and reused for 30 s; rewritten
after; a failed rewrite is not pinned up; an empty board ("nothing trending
yet") is a real answer and is kept; with TTL 0 it is never kept; and 50
visitors arriving at once at an empty board cause **one** trip to the
records office.

## Concepts introduced here
- **Fake clock**: `c.now` is replaced, so "31 s later" takes no time.
- **Concurrency test**: 50 goroutines (`wg.Go`, Go 1.25+) and a slow fake
  load (10 ms) so they pile up; the load counter must be 1.
- **nil vs empty slice**: `nil` means "nothing cached"; `[]store.Card{}`
  is a cached empty list.

## Block by block
- `TestTrendingCache`: 3 calls, 1 load; advance 31 s with a failing load,
  error returned; next call loads again (3 loads total); empty list cached;
  TTL 0 loads every time.
- `TestTrendingCacheOneLoadUnderConcurrency`: 50 concurrent gets, 1 load.

## What would break if removed
A change that caches errors, never expires, or lets a stampede through
would pass CI.
