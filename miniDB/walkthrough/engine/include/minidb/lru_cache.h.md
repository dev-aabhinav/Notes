# Walkthrough: `engine/include/minidb/lru_cache.h`

## What it is for
A generic, textbook **LRU cache** (`Get`/`Put` in O(1)). It is a learning piece kept from project3 and
a classic interview question ("design an LRU cache"). **The engine does not use it**: the buffer pool
uses `LRUReplacer`, which stores its list in pre-allocated arrays. Comparing the two teaches why.

**Analogy.** A small shelf that holds N items. Every time you use an item you move it to the front;
when the shelf is full, the item at the back (unused for longest) is thrown out.

```mermaid
flowchart LR
    subgraph index_ ["unordered_map: key -> list iterator"]
      k1[key 7] ; k2[key 3] ; k3[key 9]
    end
    subgraph items_ ["list: front = most recent ... back = least recent"]
      n1["(7,a)"] <--> n2["(3,b)"] <--> n3["(9,c)"]
    end
    k1 --> n1
    k2 --> n2
    k3 --> n3
```

## Line by line

```cpp
template <typename K, typename V>
class LRUCache {
```
**C++ feature: class template.** `K` and `V` are type parameters; `LRUCache<int, std::string>` makes the
compiler generate a version for those types. That is why the whole class is in the header: the compiler
must see the full definition wherever it is used.

```cpp
    explicit LRUCache(std::size_t capacity) : capacity_(capacity) {
        if (capacity_ == 0) throw std::invalid_argument(...);
        index_.reserve(capacity_);
    }
```
- Capacity 0 would make every `Put` evict from an empty list (`items_.back()` on an empty list is
  undefined behaviour). Rejected up front.
- `reserve`: an `unordered_map` grows by **rehashing** (allocating a bigger bucket array and moving every
  entry), an O(n) pause. Since the size is bounded, we allocate buckets once.

```cpp
    std::optional<V> Get(const K& key) {
        auto found = index_.find(key);
        if (found == index_.end()) return std::nullopt;
        items_.splice(items_.begin(), items_, found->second);
        return found->second->second;
    }
```
- **C++ feature: `auto`.** The compiler deduces the type (here a long iterator type).
- `splice` relinks an existing list node to the front: no copy, no allocation, O(1), and **iterators
  stay valid** (that is why the map can store list iterators at all). A `std::vector` could not do this:
  moving an element invalidates iterators.
- `found->second` is the list iterator; `->second` again is the value in the `(key, value)` pair.

```cpp
    void Put(const K& key, const V& value) {
        auto found = index_.find(key);
        if (found != index_.end()) {          // existing key: update + refresh
            found->second->second = value;
            items_.splice(items_.begin(), items_, found->second);
            return;
        }
        if (items_.size() == capacity_) {     // full: evict the back
            const K& victim = items_.back().first;
            index_.erase(victim);
            items_.pop_back();
            ++evictions_;
        }
        items_.emplace_front(key, value);
        index_[key] = items_.begin();
    }
```
- **Order matters:** `victim` is a *reference* into the last list node. We erase from the map *first*
  (while the node still exists), then pop the node. Swap the two lines and `victim` dangles: a
  use-after-free that ASan catches.
- **C++ feature: `emplace_front`** constructs the pair in place inside the new node (no temporary).

```cpp
private:
    using Node = std::pair<K, V>;
    std::list<Node> items_;
    std::unordered_map<K, typename std::list<Node>::iterator> index_;
```
**C++ feature: `typename` in a dependent type.** Inside a template, `std::list<Node>::iterator`
depends on `K` and `V`; the compiler needs `typename` to know it names a type.

## Why the buffer pool does not use this
Each `std::list` node is a separate heap allocation, scattered in memory (cache misses on every
splice), and `unordered_map` allocates too. `LRUReplacer` stores the same doubly linked list as two
arrays indexed by frame id: zero allocations after construction, contiguous memory.

## Tests (`lru_cache_test.cpp`)
Basic behaviour, capacity 1, capacity 0 throws, and a 200,000-operation random test against a
brute-force vector implementation with a fixed seed.

## Interview angle
"Design an LRU cache with O(1) get and put": hash map from key to a node in a doubly linked list;
move to front on access; evict from the back. Then the follow-up: "how would you make it
allocation-free / thread-safe?" (arrays indexed by slot; a mutex or sharding).
