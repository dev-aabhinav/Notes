# Walkthrough: `engine/include/minidb/replacer.h`

## What it is for

**Analogy.** When the reading desk is full and a new box must come up, *some* box has to go back
down. The replacer is the rule for choosing which one. It only ever considers boxes nobody is
reading right now (unpinned frames).

**Technically.** An abstract interface (base class) for page-replacement policies. The buffer pool
talks only to this interface, so LRU and LRU-2 are interchangeable.

```mermaid
classDiagram
    class Replacer {
      <<abstract>>
      +RecordAccess(frame)
      +Pin(frame)*
      +Unpin(frame)*
      +Victim()* optional~frame~
      +Forget(frame)
      +Size()* size_t
    }
    Replacer <|-- LRUReplacer
    Replacer <|-- LRUKReplacer
    BufferPoolManager o-- Replacer : unique_ptr
```

## Line by line

```cpp
class Replacer {
public:
    virtual ~Replacer() = default;
```
**C++ feature: virtual destructor.** The pool holds a `std::unique_ptr<Replacer>` that actually points
at an `LRUReplacer` or `LRUKReplacer`. When it is destroyed through the base-class pointer, the
destructor must be `virtual` so the *derived* destructor runs. **Remove `virtual`** and deleting through
`Replacer*` is undefined behaviour (the derived class's vectors/sets would not be freed: ASan reports a
leak or worse).

`= default` asks the compiler to generate the normal destructor body.

```cpp
    virtual void RecordAccess(frame_id_t frame_id) { (void)frame_id; }
```
**C++ feature: virtual function with a default body.** Derived classes *may* override it. LRU ignores
access history (it orders by unpin time), so the default does nothing. LRU-K overrides it because it
needs every access time. `(void)frame_id;` silences the "unused parameter" warning.

```cpp
    virtual void Pin(frame_id_t frame_id) = 0;
    virtual void Unpin(frame_id_t frame_id) = 0;
    virtual std::optional<frame_id_t> Victim() = 0;
    virtual std::size_t Size() const = 0;
```
**C++ feature: pure virtual (`= 0`).** No default; every concrete replacer must implement it. A class
with a pure virtual function is *abstract*: you cannot create a plain `Replacer`.

- `Pin`: the frame is in use; remove it from the candidates.
- `Unpin`: its pin count reached 0; it becomes a candidate.
- `Victim`: choose, remove and return one candidate.

**C++ feature: `std::optional<T>`** (C++17): "either a T or nothing". `Victim()` returns `std::nullopt`
when every frame is pinned. Before C++17 you would return a magic value like -1 and hope callers
check it; `optional` makes "no answer" part of the type.

```cpp
    virtual void Forget(frame_id_t frame_id) { Pin(frame_id); }
```
Called when a page is deleted. Default: just stop considering the frame. LRU-K overrides it to also
wipe the frame's access history (a deleted page's history must not influence the next page in that frame).

## Design notes
- **Why an interface?** Strategy pattern: the eviction policy is a pluggable strategy. Benchmarks can
  compare LRU vs LRU-2 by changing one constructor argument.
- **Cost:** each call is a virtual call (one indirect jump). Negligible next to a page access.
- **Why only unpinned frames inside?** Then `Victim()` never has to skip over pinned frames: it is O(1)
  for LRU. Some textbook designs keep all frames and skip pinned ones, which degrades when many are pinned.

## Tests
Exercised by `lru_replacer_test.cpp`, `lru_k_replacer_test.cpp`, and through the buffer pool tests.

## M2 note
Unchanged. The buffer pool's default in `DatabaseOptions` is now LRU-2 (`ReplacementPolicy::kLRU2`).