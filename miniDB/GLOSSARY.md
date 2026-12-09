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

## Added in M1

| Term | Plain English | Precise meaning |
|---|---|---|
| Fan-out | How many drawers a signpost card can point to. | Max children of an internal node (340 here). Higher fan-out = shorter tree. |
| Separator key | The label on a signpost between two drawers. | Key in an internal node; child i holds keys in `[keys[i], keys[i+1])`. |
| Copy up | When an entry card splits, the first line of the new card is also written on the signpost above. | Leaf split: right leaf's first key goes to the parent and stays in the leaf. |
| Push up | When a signpost card splits, its middle label moves up and is removed from both halves. | Internal split: middle separator moves to the parent, kept in neither half. |
| Underflow | A card that has become less than half full. | Node size below `ceil(max/2)` after a delete. |
| Borrow (redistribute) | Take one line from a neighbour card that has spare. | Move one entry from a sibling and fix the parent separator. |
| Merge (coalesce) | Glue two half-empty cards into one. | Combine siblings, remove the separator (pull it down for internal nodes), free a page. |
| Root collapse | The top signpost has only one drawer left, so remove it. | Root with one child is replaced by that child; height - 1. |
| Leaf chain | Each entry card says which card comes next. | `next_leaf` links for range scans. |
| Header page | The card that says where the top of the catalog is. | Fixed page storing the root page id and size limits. |
| Global depth | How many binary digits the directory board looks at. | `g`: directory has 2^g entries. |
| Local depth | How many digits all tickets in one bin share. | `d` per bucket, `d <= g`; bucket is shared by 2^(g-d) entries. |
| Directory doubling | Make the board twice as big so it can tell one more digit apart. | Copy entries `[0, 2^g)` to `[2^g, 2^(g+1))`, `g++`. |
| Mixing hash / avalanche | Scramble the number so every digit depends on every digit. | splitmix64 finaliser: each input bit flips ~half the output bits. |
| Zipfian distribution | A few items are very popular, most are rare. | P(rank i) proportional to 1/(i+1)^theta. |
| Warm / cold run | Desk already has the boxes / desk empty at start. | Pool (and OS cache) pre-populated or not before timing. |
| Page cache (OS) | The building's own shelf between the basement and our desk. | Kernel's in-memory cache of file pages. |
| `fadvise` / `mincore` | Ask the building to clear its shelf / ask what is on it. | Kernel hint to drop cached file pages / query residency. |
| cachegrind | A simulator that counts every cache miss. | Valgrind tool simulating L1/LL caches. |
| perf | The CPU's own counters. | Linux tool reading hardware performance counters. |
| Median, p50, p99 | The middle measurement; the value 99% of measurements are below. | Percentiles; robust to outliers, show tail latency. |
| Torn page | A box half old, half new after a power cut. | Partial write of a page during a crash. |
| Bulk loading | Build the catalog bottom-up from sorted cards, all full. | Construct a B+ tree from sorted data level by level. |
| Invariant | A rule that must always be true. | Property checked after every operation (e.g. all leaves same depth). |
| Brute-force model test | Check the fast version against a slow, obviously correct version. | Differential testing with a reference implementation. |

## Added in M2

| Term | Plain English | Precise meaning |
|---|---|---|
| Write-ahead log (WAL) | Write in the register before touching the box. | Log records reach stable storage before the data pages they describe. |
| WAL rule | A box may go back to the basement only after its register lines are in ink. | Before writing a dirty page, flush the log up to the page's LSN. |
| Page LSN | The sticker on the lid: "contains changes up to line N". | LSN of the newest log record applied to the page, stored in its first 8 bytes. |
| Durable | Survives a power cut. | fsynced to the storage device. |
| Commit point | The moment the job officially happened. | The fsync that makes the COMMIT record durable. |
| Steal / no-steal | May a box with unfinished work go back to the basement? | Steal: dirty pages of uncommitted transactions may be written to disk. |
| Force / no-force | Must every box be shelved before saying "done"? | Force: all of a transaction's pages written at commit. miniDB is steal + no-force. |
| Redo | Re-do the work the register says was done. | Re-apply logged changes (after-images) to pages that lack them. |
| Undo | Erase unfinished work. | Reverse the changes of transactions that did not commit. |
| Repeat history | Rebuild the exact moment of the fire first, then erase. | ARIES redo re-applies losers' changes too, then undo rolls them back. |
| Loser / winner | A job that never finished / one that did. | Transaction without / with a COMMIT (or completed ABORT) in the log at crash time. |
| Analysis pass | Read the register to see what was going on. | Find the log end, running transactions and where to start. |
| Physical logging | "Bytes 24-40 of page 7 changed from X to Y." | Log records describing byte changes. |
| Logical logging | "Inserted key 42." | Log records describing operations. |
| Physiological logging | "On page 7, insert key 42 at slot 3." | Physical to a page, logical within it (what real engines do). |
| CLR (compensation log record) | An "erased" note in the register that is itself never erased. | Redo-only record describing an undo step; undo_next skips what it undid. |
| undo_next | "Continue erasing from line N." | In a CLR or OP_END, the next record of the transaction to undo. |
| Nested top action | A multi-step chore that is kept as a whole once finished, even if the job is later cancelled. | A sub-operation (like a page split) whose effects are not undone page by page once complete. |
| Checkpoint | A note: "all boxes shelved up to here". | Log record after flushing dirty pages; recovery starts from it. |
| Sharp vs fuzzy checkpoint | Shelve everything first / just write down which boxes are still out. | Flush all dirty pages vs record the dirty page table. |
| Master record | A card on the door saying where the last checkpoint note is. | Small file with the last checkpoint LSN, replaced atomically. |
| Torn write / torn tail | A line cut off mid-word by the fire. | A partially written record (or page) after a crash. |
| CRC / checksum | A number computed from a line's letters to detect smudges. | Cyclic redundancy check detecting accidental corruption. |
| Idempotent | Doing it twice is the same as doing it once. | Re-running an operation does not change the result further. |
| Group commit | Wait a moment so several jobs share one trip to dry the ink. | Batch several commits' log flushes into one fsync. |
| SIGKILL / `kill -9` | Pulling the plug on one process. | Uncatchable signal: the process dies immediately, no cleanup. |
| Mutation testing | Break the code on purpose and check the tests notice. | Inject faults to measure whether tests detect them. |

## Added in M3

| Term | Plain English | Precise meaning |
|---|---|---|
| Thread | One librarian. | An independent flow of execution sharing the process's memory. |
| Data race | Two librarians writing on the same line at once without agreeing. | Concurrent accesses to the same memory, at least one a write, without synchronization: undefined behaviour in C++. |
| Mutex | A key to a room: one person inside at a time. | Mutual-exclusion lock. |
| Reader-writer latch (`shared_mutex`) | Many may read the box, or one may write in it. | Lock with shared and exclusive modes. |
| Latch vs lock | Hands-off-this-page-for-a-moment vs reserve-this-row-for-my-whole-job. | Latch: short, protects in-memory structures; lock: transaction-long, protects logical data (M4). |
| Latch crabbing / coupling | Grab the next rung before letting go of the current one. | Acquire the child's latch before releasing the parent's. |
| Safe node | A signpost card that cannot overflow or become too empty with this change. | Insert: node not full; remove: node above minimum size. |
| Optimistic latching | Assume the change is small; go back if it is not. | Shared latches down, exclusive on the leaf only; restart pessimistically if the leaf would split/merge. |
| Pessimistic latching | Hold firmly everything that might change. | Exclusive latches from the top, released above safe nodes. |
| Lock hierarchy | Everyone takes keys in the same order. | A fixed acquisition order that makes deadlock cycles impossible. |
| Deadlock | Two people each holding the key the other needs. | A cycle of threads each waiting for a lock held by the next. |
| Try-lock | Knock; if busy, walk away instead of waiting. | Non-blocking acquire that fails if the lock is held. |
| Contention | Many people waiting for the same key. | Threads competing for one lock or cache line. |
| futex | Asking the building manager to wake you when the key is free. | Linux kernel mechanism a contended mutex uses to sleep/wake threads (costly). |
| Cache-line ping-pong | A notepad passed back and forth across the room. | A cache line written by several cores moving between their caches on every write. |
| Quiesce | Wait until nobody is mid-task. | Block new operations and wait for running ones to finish (sharp checkpoint). |
| ThreadSanitizer (TSan) | An inspector who watches every librarian's hands. | Compiler instrumentation that detects data races and lock-order inversions at runtime. |
| Suppression | Telling the inspector which reports are known to be harmless. | A rule that hides matching sanitizer reports. |
| B-link tree | Every card also points to its right neighbour, so readers need fewer latches. | Lehman-Yao tree with right-links and high keys; used by Postgres. |
| CLOCK replacement | A clock hand that gives each box a second chance. | LRU approximation using reference bits and a rotating hand; cheap to update without locks. |
| Scalability / speedup | Does adding librarians make the library faster? | Throughput with N threads divided by throughput with 1. |

## Added in M4

| Term | Plain English | Precise meaning |
|---|---|---|
| Transaction | A job that happens completely or not at all, and as if alone. | Unit of work with ACID properties. |
| ACID | All-or-nothing, rules kept, not disturbed by others, survives crashes. | Atomicity, Consistency, Isolation, Durability. |
| Isolation level | How much of others' unfinished work a job may see. | READ UNCOMMITTED / READ COMMITTED / SERIALIZABLE (and others). |
| Serializable | Results as if the jobs ran one after another. | Equivalent to some serial order of the transactions. |
| Dirty read | Reading a note someone may still erase. | Reading data written by an uncommitted transaction. |
| Non-repeatable read | Reading the same thing twice and getting two answers. | A committed update by another transaction between two reads. |
| Phantom | A new row appears in a range you already read. | Another transaction inserts into a range read twice. |
| Lost update | Two people update from the same old value; one update vanishes. | Concurrent read-modify-write without proper locking. |
| Two-phase locking (2PL) | Take reservations while working; give them back only at the end. | Growing phase then shrinking phase; strict 2PL releases at commit/abort. |
| Shared / exclusive lock (S/X) | "I read it" / "I change it". | Lock modes; S compatible with S only. |
| Intention lock (IS/IX) | A note on the shelf: "someone is reading/writing a book in here". | Coarse-level mode announcing fine-level locks (hierarchical locking). |
| Lock upgrade | Turning a reading reservation into a writing one. | Converting S to X on a resource already held. |
| Waits-for graph | Who is waiting for whom. | Directed graph, edge T1 -> T2 if T1 waits for a lock T2 holds. |
| Deadlock victim | The one sent home to break the circle. | Transaction aborted to break a waits-for cycle. |
| Starvation | Waiting forever while others keep cutting in. | A request never granted; prevented by FIFO queues. |
| Key-range / next-key locking | Reserving the gaps between books too. | Locking key intervals to prevent phantoms with finer granularity (InnoDB). |
| Early lock release | Giving back reservations before the ink is dry. | Releasing locks before the commit record is durable. |

## Added in M5

| Term | Plain English | Precise meaning |
|---|---|---|
| Schema | The form every row must fill in. | Ordered list of columns with types, lengths and nullability. |
| Tuple / row | One filled-in form. | A list of values matching a schema; stored as encoded bytes. |
| NULL | "Unknown / empty", not zero. | A missing value; sorts first in miniDB indexes; NULL is not equal to NULL in UNIQUE. |
| Slotted page | A box with a numbered pocket list in the lid. | Page with a slot array (offset, length) and variable-length records growing from the end. |
| RID (record id) | A shelf mark: box and pocket. | (page id, slot); stable for the row's life. |
| Table heap | The shelves where rows live, unordered. | Chain of slotted pages holding a table's rows. |
| Tombstone | A red sticker "removed by X". | A deleted row kept in place until the deleter's transaction ends. |
| Compaction | Pushing books together to make one big gap. | Moving records inside a page to coalesce free space; slots unchanged. |
| Catalog | The library's register of its own shelves. | Metadata about tables, columns and indexes; in miniDB, system tables. |
| System table | A shelf the library uses for itself. | `mdb_tables`, `mdb_columns`, `mdb_indexes`. |
| DDL / DML | Changing the forms / filling them in. | CREATE TABLE/INDEX vs INSERT/DELETE/SELECT. |
| Secondary index | A second card drawer, sorted by another field. | An index on non-primary columns mapping key -> RID. |
| Composite key | Sort by city, then by age. | Index key over several columns, compared lexicographically. |
| Key encoding (memcmp-ordered) | Writing values so a letter-by-letter comparison sorts them right. | Bytes whose memcmp order equals the values' order (big-endian, sign flip, padding, null flag). |
| Unique constraint | No two cards with the same title. | No two rows with equal non-NULL key values. |
| Index scan vs table scan | Use the drawer vs walk every shelf. | Seek + read matching entries + fetch rows by RID, vs read all rows. |
| Selectivity | What fraction of books match. | Fraction of rows a predicate selects; decides index vs scan. |
| ABA problem | You come back and the pocket holds a different book. | A location reused between your read and your action, so a check on the location alone is wrong. |
| Key-value lock | Reserving a title, not a book. | A lock on a key value (here: hash of the unique key bytes). |
| Physical vs logical undo | Restore the photo vs reverse the action. | Before-image restore vs inverse operation; physical only while nobody else touched the page. |

## Added in M6

| Term | Plain English | Precise meaning |
|---|---|---|
| Lexer / tokenizer | Splitting a request slip into words. | Turns text into tokens (keywords, names, literals, symbols) with positions. |
| Parser, AST | Filling in a structured form from the words. | Checks the grammar and builds an abstract syntax tree. |
| Recursive descent | One checklist per kind of phrase, calling each other. | A parser with one function per grammar rule. |
| Binder | Checking the form against the real shelves. | Resolves names to columns and checks types. |
| Three-valued logic | Yes, no, or "can't tell". | SQL's TRUE / FALSE / UNKNOWN; comparisons with NULL are UNKNOWN. |
| Query plan | The route for fetching the books. | A tree of operators that computes a query's result. |
| Cost-based optimizer | Estimate the effort of each route, take the cheapest. | Chooses plans by estimated cost from statistics. |
| Selectivity / cardinality | What fraction of cards match / how many. | Estimated fraction / number of rows a condition keeps. |
| Access path | Walk the shelf, or use an index drawer. | Full table scan vs index scan for one table. |
| Volcano / iterator model | Clerks on a line asking the previous one for the next card. | Operators with open / next / close, pulling rows. |
| Blocking operator | A clerk who must see everything first. | Sort, aggregate, join inner: consume all input before output. |
| Nested loop / index nested loop join | Compare every pair / look each one up in a drawer. | Join algorithms: all pairs vs index lookup per outer row. |
| Sort elimination | The drawer is already in the order you want. | Skipping a sort because an index delivers the order. |
| EXPLAIN / EXPLAIN ANALYZE | Show the route / walk it and time each step. | Print the plan with estimates / run it and add actual rows and time. |
| Autocommit | Each request is final on its own. | Every statement is its own transaction unless BEGIN was issued. |
| Halloween problem | Promoting a card, then finding it again further on and promoting it again. | An update scan re-visiting rows it already updated. |
| Differential testing | Two independent clerks answer the same question; compare. | Comparing a system's results with a separate reference implementation on random inputs. |
| In-sample vs out-of-sample | Grading a student on the exact questions they studied. | Evaluating a fitted model on the data it was fitted on vs on new data. |


## Added in M7

| Term | Plain English | Precise meaning |
|---|---|---|
| HTTP API | The front desk's request forms. | Endpoints (method + path) that take requests and return responses, here JSON. |
| Status code | The stamp on the answer: done, refused, your mistake, our mistake. | 2xx success, 4xx client error (400 bad, 401 who are you, 409 conflict, 413 too large, 429 too many), 5xx server error. |
| CORS | The building's rule about which other buildings may send couriers. | Browser rule: a page from one origin may read responses from another only if the server allows it (`Access-Control-Allow-Origin`). |
| Preflight | The courier phones ahead before delivering. | An `OPTIONS` request the browser sends before a cross-origin request with custom headers. |
| Server-Sent Events (SSE) | A loudspeaker: the desk talks, listeners only listen. | One long HTTP response (`text/event-stream`) the server keeps writing messages into. |
| Token (visitor token) | A wristband: show it and you are recognized. | A random secret identifying a session; whoever has it is that visitor. |
| Namespace | A personal shelf with your label on it. | A prefix that keeps one visitor's table names apart from everyone else's. |
| Rate limiting / token bucket | A jar of tickets refilled at a steady pace; each request takes one. | Allows bursts up to the bucket size, and a long-run average of the refill rate. |
| Sliding window limit | "At most 10 in any 60 seconds." | Count of events in the last fixed duration, kept as a queue of timestamps. |
| Statement timeout | An egg timer per request. | A statement is aborted (and its transaction rolled back) after a time limit. |
| Ring buffer | A noticeboard with fixed slots: new cards cover the oldest. | A fixed-size array written at `index mod size`; old entries are overwritten. |
| Event stream batching | Announcing four times a second, not for every card. | Grouping many events into one message per interval. |
| fork / exec | Copy yourself, then become a different program. | `fork` duplicates the process; `exec` replaces its program, keeping the process id. |
| Async-signal-safe | Things you may do while half-awake. | Functions safe to call in a signal handler or between `fork` and `exec` in a multithreaded program. |
| Zombie process | A finished worker still waiting to hand in their report. | An exited child whose status nobody has collected with `waitpid`. |
| Close-on-exec | Hand back your keys before you change jobs. | `O_CLOEXEC` / `FD_CLOEXEC`: the descriptor is closed when the process `exec`s another program. |
| Signal mask | The doors you keep closed to interruptions. | The set of signals a thread has blocked; inherited by children and kept across `exec`. |
| Parent-death signal | "If I leave, you leave." | `PR_SET_PDEATHSIG` (Linux): the kernel signals a child when the thread that created it exits. |
| Data race | Two people writing on the same card at once, or one reading while the other writes. | Two threads access the same memory, at least one writes, without synchronization: undefined behaviour in C++. |
| Try-lock | Try the door; if locked, do something else. | Acquire a lock only if free, never wait; cannot take part in a deadlock. |
| Seed data (deterministic) | The same opening stock in every branch. | Data generated from a fixed random seed, identical on every run. |
| X-Forwarded-For | The trail of couriers' stamps on a parcel. | Header listing client and proxy addresses; only the entries added by trusted proxies can be believed. |

## Added in M8

| Term | Plain English | Precise meaning |
|---|---|---|
| Single-page app (SPA) | One room whose walls change, instead of walking to a new room. | One HTML page; JavaScript redraws parts of it; no page reloads. |
| Component | A reusable piece of the room's furniture. | A function that returns part of the UI from its inputs (props) and state. |
| Hook | A clerk's standard procedure a component can call. | React functions (`useState`, `useEffect`...) that give components state and side effects. |
| Bundle / code splitting | Packing the furniture into boxes; delivering some boxes only when a room is first opened. | The build combines modules into files; lazy parts are separate files loaded on demand. |
| Load test | A timed drill. | Running a workload at full speed to measure throughput and latency. |
| Throughput | How many requests per second. | Operations completed per unit time. |
| Latency percentile (p50, p99) | The typical wait, and the wait only 1 in 100 exceed. | The value below which 50% / 99% of measured latencies fall. |
| Tail latency | The slowest few requests. | High percentiles (p99, max): what an unlucky user sees. |
| End-to-end test | A dress rehearsal with the real building. | Tests driving the real UI against the real server, like a user. |
| Unit test | Checking one tool on the workbench. | Tests of one function or module in isolation. |
| Colour-blind safe palette | Colours still distinguishable for people with colour vision deficiency. | Pairs keep a minimum perceptual distance under simulated deuteranopia / protanopia / tritanopia. |
| Unframed request body | A parcel with no size written on it. | An HTTP request without Content-Length or chunked encoding; by HTTP/1.1 it has no body. |

## Added in M9

| Term | Plain English | Precise meaning |
|---|---|---|
| Read-only transaction | Looking at books without writing in the register. | A transaction that changes nothing; it needs no log records and no fsync. |
| Lazy BEGIN | Writing your name in the register only when you first change something. | The BEGIN record is appended just before a transaction's first real record. |
| Log truncation | Starting a fresh register when nothing in the old one can be needed. | Removing log records that recovery can never need again. |
| Base LSN | The number of the first entry in the current register book. | The LSN of the first record in the log file; offsets are computed from it. |
| Quiet checkpoint | A checkpoint taken while nobody is in the middle of a change. | A checkpoint whose record lists no running transaction. |
| Atomic rename | Swapping the new register onto the shelf in one motion. | `rename(2)` replaces a file so readers see either the old or the new one, never a mix. |
| Directory fsync | Making the library's index card for the swap permanent. | fsync of the directory, which makes a rename (or create) durable. |
| Before/after measurement | Timing the same race before and after a change, same track, same day. | Benchmarks of old and new code under identical conditions, to attribute a difference to the change. |
| Tail latency (p99) | The wait the unlucky 1 in 100 have. | The 99th percentile of latency. |

## Added in M10

| Term | Plain English | Precise meaning |
|---|---|---|
| Container image | A sealed box with the program and everything it needs. | A file-system snapshot plus settings that Docker runs as an isolated process. |
| Multi-stage build | Build in the workshop, ship only the furniture. | A Dockerfile whose final image copies only artifacts from earlier build stages. |
| Volume | A shelf that stays when the box is replaced. | Storage managed by Docker that outlives containers. |
| Health check | The guard asking "are you all right?" every 15 seconds. | A command Docker runs periodically; its result marks the container healthy or not. |
| Reverse proxy | The receptionist who takes every visitor to the right room. | A server that accepts client connections and forwards them to a backend (Caddy here). |
| TLS / HTTPS certificate | A sealed, signed ID card for the website. | A certificate proving a domain's identity, letting browsers encrypt traffic to it. |
| Let's Encrypt / ACME | A free ID-card office with an automated counter. | A free certificate authority; ACME is the protocol tools like Caddy use to get and renew certificates. |
| Multi-architecture image | The same box packed for two kinds of shelf. | One image tag with variants for amd64 (x86) and arm64; Docker pulls the matching one. |
| Container registry | A warehouse of sealed boxes. | A server storing images (GitHub Container Registry here). |
| Smoke test | Switch it on and see if smoke comes out. | A quick end-to-end check that a build basically works before using it. |
| Rollback | Put the old furniture back. | Returning to the previous version when a new one fails. |
| Host key pinning | Only accept the building whose key you already know. | Trusting an SSH server only if its key matches one recorded in advance. |
| Idle reclamation | The landlord taking back an unused free room. | A cloud provider deleting free resources it considers unused. |
| Idempotent script | Running it twice does no more than running it once. | A script whose repeated runs leave the same end state. |
