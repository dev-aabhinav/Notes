# Walkthrough: `engine/include/minidb/lru_replacer.h`

## What it is for
The classic LRU policy for the buffer pool: evict the frame that was **unpinned longest ago**.

**Analogy.** A queue of boxes nobody is reading. A box joins at the front when its last reader puts it
down. When space is needed, the box at the back (put down longest ago) goes to the basement. If someone
picks a box up again, it leaves the queue.

## The data structure

A doubly linked list **stored in arrays** instead of heap nodes:

```
frames:     0     1     2     3
prev_[] :  -1     2     0    -1      head_ = 3 (most recent)
next_[] :   2    -1     1     0      tail_ = 1 (least recent = next victim)
in_list_:   1     1     1     1
order:  head 3 -> 0 -> 2 -> 1 tail
```
`prev_[f]` / `next_[f]` hold **frame numbers**, not pointers. Every frame has a fixed slot, so after the
constructor there are **no allocations ever**, and the arrays are contiguous in memory (cache friendly).

```mermaid
stateDiagram-v2
    [*] --> NotInList
    NotInList --> InList: Unpin (pin count hit 0) -> LinkAtHead
    InList --> NotInList: Pin (used again) -> Unlink
    InList --> NotInList: Victim() picks the tail
    InList --> InList: Unpin again (no-op, keeps position)
```

## Line by line

```cpp
class LRUReplacer : public Replacer {
public:
    explicit LRUReplacer(std::size_t num_frames);
    void Unpin(frame_id_t frame_id) override;
    void Pin(frame_id_t frame_id) override;
    std::optional<frame_id_t> Victim() override;
    std::size_t Size() const override { return size_; }
```
**C++ feature: `override`.** Says "this replaces a virtual function of the base class". If the signature
does not match (typo, missing `const`), the compiler errors instead of silently creating a *new*
function that is never called. Always write it.

```cpp
private:
    void CheckFrameId(frame_id_t frame_id) const;
    void LinkAtHead(frame_id_t frame_id);
    void Unlink(frame_id_t frame_id);
    std::vector<frame_id_t> prev_;
    std::vector<frame_id_t> next_;
    std::vector<std::uint8_t> in_list_;
```
**Why `uint8_t` and not `std::vector<bool>`?** `std::vector<bool>` is a special case in the standard:
it packs 8 bools per byte, so `in_list_[f]` returns a proxy object, not a real `bool&`. That is slower
(bit masking) and, from M3, two threads writing *different* frames' flags could race on the same byte.
One byte per frame avoids both.

```cpp
    frame_id_t head_ = kInvalidFrameId;
    frame_id_t tail_ = kInvalidFrameId;
    std::size_t size_ = 0;
};
```
Empty list: both ends invalid. `size_` makes `Size()` O(1).
