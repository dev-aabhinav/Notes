# Walkthrough: `engine/src/disk_manager.cpp`

Read `disk_manager.h.md` first. This file is the implementation: POSIX file I/O, done carefully.

## Includes
```cpp
#include <fcntl.h>      // open, O_RDWR, O_CREAT, posix_fadvise
#include <sys/stat.h>   // fstat, struct stat
#include <unistd.h>     // pread, pwrite, fsync, close
#include <cerrno>       // errno
#include <cstring>      // strerror, memset
#include <stdexcept>    // std::runtime_error, std::out_of_range
```
The first three are **POSIX** (Linux/macOS system calls), not standard C++. That is why the engine
targets Linux/macOS only.

## Anonymous-namespace helpers (lines 13-25)

```cpp
namespace {
[[noreturn]] void ThrowErrno(const std::string& what) {
    throw std::runtime_error(what + ": " + std::strerror(errno));
}
```
- **C++ feature: anonymous namespace.** Names inside are visible only in this .cpp file (like `static`
  in C). Keeps helpers out of the engine's public API and avoids link-time name clashes.
- **`[[noreturn]]` attribute**: tells the compiler this function never returns normally (it always
  throws). The compiler can then stop warning "control reaches end of non-void function" after it.
- `errno` is a per-thread variable the C library sets when a system call fails; `strerror` turns it
  into text like "No such file or directory". Error messages then say *why* an open failed.
- **C++ feature: exceptions.** `throw` unwinds the stack to the nearest matching `catch`. Destructors of
  local objects run during unwinding, which is what makes RAII (page guards!) work on error paths.

```cpp
off_t PageOffset(page_id_t page_id) {
    return static_cast<off_t>(page_id) * static_cast<off_t>(kPageSize);
}
```
**Critical line.** `page_id` is 32-bit. `524288 * 4096` = 2^31, which overflows a 32-bit int (undefined
behaviour for signed ints). Converting to `off_t` (64-bit file offset) *before* multiplying makes files
larger than 2 GB work. **Remove the casts** and the engine silently corrupts data once the file passes
2 GB: page 524288 would be written at a garbage offset. UBSan would flag it, but only if a test got
that big.

**C++ feature: `static_cast<T>(x)`**: an explicit, checked-at-compile-time conversion. Preferred over
C-style `(off_t)x` because it is greppable and cannot accidentally cast away `const`.

## Constructor (lines 28-46)

```cpp
DiskManager::DiskManager(const std::string& file_path)
    : file_path_(file_path) {
```
**C++ feature: member initializer list** (`: file_path_(file_path)`). Members are constructed directly
with that value, instead of default-constructed then assigned.

```cpp
    fd_ = ::open(file_path_.c_str(), O_RDWR | O_CREAT, 0644);
```
- `::open`: the leading `::` means "the global function", i.e. the POSIX one, not something in `minidb`.
- `O_RDWR`: read and write. `O_CREAT`: create if missing. `0644`: permissions for a new file
  (owner read/write, others read).
- `.c_str()`: system calls take C strings (`const char*`), not `std::string`.
- Not used: `O_DIRECT` (bypass the OS cache). Without it, data is cached twice: in our buffer pool
  and in the kernel's page cache. Postgres also relies on the OS cache; InnoDB typically uses O_DIRECT.
  Simpler here, and the benchmarks measure both cache states explicitly.

```cpp
    if (fd_ < 0) { ThrowErrno("open " + file_path_); }
```
Fail loudly: a constructor that cannot acquire its resource should throw, so a half-built object never
exists.

```cpp
    struct stat st {};
    if (::fstat(fd_, &st) != 0) {
        ::close(fd_);
        ThrowErrno("fstat " + file_path_);
    }
    num_pages_ = static_cast<page_id_t>(st.st_size / static_cast<off_t>(kPageSize));
```
- Reopening an existing file: the page count is recovered from the file size.
- `struct stat st {};` the `{}` zero-initialises the struct.
- Why `::close(fd_)` before throwing: if a constructor throws, **the destructor does not run** (the
  object never finished being constructed). Without this line the descriptor would leak.
- Integer division drops a partial page at the end of the file (e.g. a crash mid-write left 4100
  bytes): it counts as 1 page, and the trailing 4 bytes are ignored.
- **Edge case to remember for M2:** a page that was *allocated* but never written does not extend the
  file, so after a restart it is "forgotten". Harmless today (nothing points to an unwritten page after
  a clean shutdown, because the buffer pool flushes on destruction), but recovery must reason about it.

## Destructor (lines 49-53)
```cpp
DiskManager::~DiskManager() { if (fd_ >= 0) { ::close(fd_); } }
```
Note: no `fsync` here. Closing a file does **not** guarantee data reached the disk; the OS may still
hold it in memory. After a normal process exit the OS writes it eventually; after a power cut it could
be lost. Durability is the WAL's job (M2), which calls `Sync()` at the right moments.

## CheckPageId (lines 56-60)
```cpp
if (page_id < 0 || page_id >= num_pages_) throw std::out_of_range(...);
```
Rejects ids that were never allocated, including `kInvalidPageId` (-1). Without it, reading page -1
would `pread` at offset -4096 and fail with a confusing `EINVAL`; reading page 10^6 would silently
return zeros (past EOF) and hide a bug.

## ReadPage (lines 63-90)

```cpp
    std::size_t done = 0;
    while (done < kPageSize) {
        ssize_t n = ::pread(fd_, out + done, kPageSize - done,
                            PageOffset(page_id) + static_cast<off_t>(done));
```
- **`pread` vs `lseek` + `read`:** `pread` takes the offset as an argument and does not move the file
  position. Two threads can `pread` different pages at once without racing on a shared position. This
  is why the header says pread/pwrite are thread-safe.
- **Short reads:** `pread` may return fewer bytes than asked (signals, some file systems, network file
  systems). The loop keeps reading until the whole page is in. **Remove the loop** and a rare short
  read would hand the B+ tree a page whose tail is stale garbage, which is the kind of bug that appears
  once a month in production.

```cpp
        if (n < 0) {
            if (errno == EINTR) { continue; }
            ThrowErrno("pread");
        }
```
`EINTR`: the call was interrupted by a signal before reading anything. Not an error; retry.

```cpp
        if (n == 0) {
            std::memset(out + done, 0, kPageSize - done);
            break;
        }
```
`0` = end of file. A page that was allocated but never written lies past the end of the file, so it
reads as **all zeros**. That matters: a zeroed page has `NodeType::kInvalid` (0) as its type.

```cpp
        done += static_cast<std::size_t>(n);
    }
    ++num_reads_;
```
Counted once per page, not per system call.

## WritePage (lines 93-113)
Same loop with `pwrite`. There is no `n == 0` case: writing past the end of a file **extends** it.
If you write page 10 while pages 5..9 were never written, the file gets a *hole*; on Linux holes read
back as zeros and take no disk space ("sparse file").

Not atomic: a crash in the middle of a 4 KB write can leave half old and half new bytes on disk
(a **torn page**). Real systems defend with checksums plus full-page images in the WAL (Postgres) or a
doublewrite buffer (InnoDB). Noted for M2.

## AllocatePage (lines 116-120)
```cpp
return num_pages_++;
```
Returns the current count, then increments (post-increment). No disk I/O: the file grows when the page
is first written. Freed pages are never reused (no free list), so deleting B+ tree nodes leaves holes in
the file. A free-page list is a known gap.

## Sync (lines 123-127)
`fsync(fd_)` blocks until the kernel has sent this file's dirty data **and metadata** to the device.
(`fdatasync` skips metadata like modification time; slightly faster.) It is the single most expensive
call in a database: milliseconds on many SSDs, which is why commits are batched later.

## DropOsCache (lines 130-136)
```cpp
Sync();
return ::posix_fadvise(fd_, 0, 0, POSIX_FADV_DONTNEED) == 0;
```
- The kernel will not drop dirty cached pages, so write them first.
- `posix_fadvise(..., DONTNEED)` is a *hint*: "I will not need this file's cached pages". Offset 0,
  length 0 means the whole file. Returns 0 on success; the kernel may still keep some pages, which
  is why the benchmarks also measure residency with `mincore`.

## Tests (`disk_manager_test.cpp`)
| Test | Edge case |
|---|---|
| `NewFileHasNoPages` | fresh file, page count 0 |
| `AllocateReturnsSequentialIds` | ids 0,1,2 |
| `WriteThenReadRoundTrip` | out-of-order writes, exact bytes back, I/O counters |
| `UnwrittenPageReadsAsZeros` | the EOF -> memset branch |
| `DataSurvivesReopen` | page count recovered from file size |
| `DataStillReadableAfterDroppingOsCache` | DropOsCache does not lose data |
| `InvalidPageIdThrows` | -1, one-past-end, far past end |

## Interview angles
- "Why pread instead of read?" Positional, no shared file offset, safe across threads.
- "What happens if the machine crashes in the middle of WritePage?" Torn page; need checksums plus WAL
  full-page images or a doublewrite buffer.
- "Why not fsync on every write?" Too slow; durability comes from the log, not from every data write.

## M2 change: EnsurePage

```cpp
void DiskManager::EnsurePage(page_id_t page_id) {
    if (page_id < 0) throw std::out_of_range(...);
    if (page_id >= num_pages_) num_pages_ = page_id + 1;
}
```
Used by recovery's redo and undo before fetching a page named in the log. It also keeps future
`AllocatePage` calls from handing out an id the log already uses.

## M3 change
Atomic counters (`.load()`, `.store()`, `fetch_add`); behaviour unchanged.