# miniDB glossary

Plain-English first, then the precise meaning. Grows every milestone.

| Term | Plain English | Precise meaning |
|---|---|---|
| Page | One box in the basement. | A fixed-size block (4096 bytes here) that is the unit of disk I/O and caching. |
| Page id | The box's shelf number. | Integer index of a page in the data file; byte offset = id x 4096. |
| Frame | A spot on the reading desk. | One page-sized slot in the buffer pool's memory. |
| Buffer pool | The reading desk. | Fixed set of in-memory frames caching disk pages, with a page table mapping page id -> frame. |
| Pin / pin count | "Someone is reading this box, do not take it away." | Counter of current users of a frame; a pinned frame cannot be evicted. |
| Dirty page | A box with notes written in it that the basement copy lacks. | In-memory page modified since it was read; must be written back before eviction. |
| Eviction | Sending a box back to the basement to make room. | Choosing an unpinned frame (the victim), writing it if dirty, reusing it. |
| Replacer | The rule for which box goes back down. | Policy object choosing eviction victims among unpinned frames. |
| LRU | Send back the box untouched for the longest. | Least Recently Used replacement. |
| LRU-K / LRU-2 | Send back the box whose 2nd-to-last use was longest ago; boxes used only once go first. | Evicts by largest backward K-distance; resists sequential flooding. |
| Sequential flooding | One big scan pushes all the popular boxes off the desk. | A scan touching more pages than the pool evicts the hot working set under LRU. |
| Hit / miss / hit rate | Box already on the desk / had to fetch it / share of requests already on the desk. | Buffer pool lookup found / did not find the page; hits / (hits + misses). |
| B+ tree | The library catalog: sorted, with signposts leading to the right shelf. | Balanced search tree; internal nodes hold separator keys, leaves hold all entries and are linked for range scans. |
| Split / merge | A catalog drawer overflows and becomes two / two half-empty drawers become one. | Node exceeds capacity and is divided / node underflows and is combined with a sibling. |
| Extendible hashing | A directory of bins that doubles when a bin overflows. | Hash index with a directory of 2^global_depth pointers to buckets that split on overflow. |
| RAII | "Whoever takes the box is guaranteed to return it, even if they trip." | Resource Acquisition Is Initialization: a C++ object acquires a resource in its constructor and releases it in its destructor. |
| Page guard | A ticket that automatically returns the box when you leave. | RAII object that unpins a page when it goes out of scope. |
| WAL | The register: write what you will change before you change it. | Write-ahead log: log records reach stable storage before the data pages they describe. |
| LSN | Line number in the register. | Log Sequence Number: monotonically increasing id of a log record. |
| fsync | Make sure the ink is dry, not just written. | System call forcing a file's data from the OS cache to the physical device. |
| ARIES | The standard way to rebuild after a fire using the register. | Recovery algorithm: analysis, redo (repeat history), undo (roll back losers). |
| Latch | A short "hands off this page for a moment". | Lightweight lock protecting an in-memory structure for a short critical section. |
| Lock | "This row is reserved for my whole task." | Logical lock on database objects held for a transaction's duration. |
| 2PL / strict 2PL | Grab all reservations before releasing any / release only when done. | Two-phase locking; strict: all locks released at commit/abort. |
| Deadlock | Two librarians each holding a box the other needs. | Cycle in the wait-for graph between transactions. |
| MVCC | Keep old copies so readers never wait for writers. | Multi-version concurrency control. |
| ADR | A note explaining why we chose something. | Architecture Decision Record. |
| CMake | The contractor's master plan. | Build-system generator producing Ninja/Make files. |
| Static library | A bundle of compiled code copied into each program. | `.a` archive of object files linked at build time. |
| ASan / UBSan / TSan | Inspectors for memory mistakes / illegal C++ / threads clashing. | Compiler sanitizers: AddressSanitizer, UndefinedBehaviorSanitizer, ThreadSanitizer. |
| Data race | Two librarians writing on the same page at the same time without agreeing who goes first. | Concurrent accesses to the same memory, at least one a write, without synchronisation: undefined behaviour in C++. |
| CI | A robot that rebuilds and tests every change. | Continuous Integration (GitHub Actions here). |
| SSE | A one-way news ticker from server to browser. | Server-Sent Events: HTTP response kept open, streaming `text/event-stream` messages. |
| Recursive descent | Reading a sentence by calling one small function per grammar rule. | Top-down parser with one function per non-terminal. |
| SIGKILL | Pulling the plug on a process. | Signal 9: the process is terminated immediately, no cleanup handlers run. |
