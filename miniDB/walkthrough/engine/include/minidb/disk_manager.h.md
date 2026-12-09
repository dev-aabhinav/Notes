# Walkthrough: `engine/include/minidb/disk_manager.h`

## What it is for

**Analogy.** The basement porter. Give them a shelf number and they bring up exactly one box, or take
one box down and put it on its shelf. They do not remember anything; they do not keep boxes nearby.
That is the reading desk's job (buffer pool).

**Technically.** The lowest layer: reads and writes whole 4 KB pages of a single data file, at byte
offset `page_id * 4096`. No caching, no knowledge of what is inside a page.

```mermaid
flowchart TD
    BPM[BufferPoolManager] -->|"ReadPage(id, buf) / WritePage(id, buf) / AllocatePage()"| DM[DiskManager]
    DM -->|"pread / pwrite at id*4096, fsync"| F[("data file")]
```

## Line by line (header)

```cpp
class DiskManager {
public:
    explicit DiskManager(const std::string& file_path);
```
**C++ feature: `explicit` constructor.** Without `explicit`, C++ would let a `std::string` silently
convert into a `DiskManager` wherever one is expected (an *implicit conversion*), e.g. passing
`"x.db"` to a function taking `const DiskManager&` would open a file. `explicit` forbids that surprise.

**C++ feature: `const std::string&`.** Pass by reference to const: no copy of the string, and the
function promises not to change it.

```cpp
    ~DiskManager();
```
**C++ feature: destructor.** Runs automatically when the object is destroyed (goes out of scope or is
deleted). Here it closes the file descriptor. This is the first example of **RAII** (Resource
Acquisition Is Initialization): the constructor acquires a resource (opens the file), the destructor
releases it. You cannot forget to close the file, even if an exception is thrown.

```cpp
    DiskManager(const DiskManager&) = delete;
    DiskManager& operator=(const DiskManager&) = delete;
```
**C++ feature: deleted copy operations.** By default C++ lets you copy objects member by member. A
copy would duplicate the integer `fd_`, and then *both* destructors would `close()` the same
descriptor. The second close could close an unrelated file that reused that number. `= delete` turns
any attempt to copy into a compile error.
(This is the "rule of three/five": if a class needs a custom destructor, it almost always needs
custom or deleted copy/move operations too.)

```cpp
    void ReadPage(page_id_t page_id, char* out);
    void WritePage(page_id_t page_id, const char* data);
```
The caller provides the 4096-byte buffer. The disk manager never allocates. `const char*` on
`WritePage` promises the data is only read.

```cpp
    page_id_t AllocatePage();
    void Sync();
    bool DropOsCache();
```
- `AllocatePage` hands out the next page id (see the .cpp for the "lazy growth" detail).
- `Sync` = `fsync`: make sure written data reached the device, not just the OS cache. Becomes central
  in M2 (the WAL must be fsynced at commit).
- `DropOsCache` exists only for benchmarks: it lets a "cold" run really read from the device.

```cpp
    page_id_t NumPages() const { return num_pages_; }
    std::uint64_t NumReads() const { return num_reads_; }
    std::uint64_t NumWrites() const { return num_writes_; }
```
Counters. Tests use them to prove things like "a buffer-pool hit did not touch the disk".
`uint64_t` so they cannot overflow in any realistic run.

```cpp
private:
    void CheckPageId(page_id_t page_id) const;
    std::string file_path_;
    int fd_ = -1;
    page_id_t num_pages_ = 0;
    std::uint64_t num_reads_ = 0;
    std::uint64_t num_writes_ = 0;
};
```
`fd_` is the POSIX **file descriptor**, a small integer the kernel gives us to refer to the open file.
`-1` means "not open".

"**Not thread-safe (except that pread/pwrite themselves are safe)**": the counters and `num_pages_` are
plain integers; two threads incrementing them at once is a data race. M3 fixes this (atomics or a mutex).

## M2 change: `EnsurePage(page_id)`

Recovery may meet a log record for a page that was allocated (`AllocatePage` only bumps a counter) but
never written before the crash, so the page lies beyond the end of the file and `CheckPageId` would
reject it. `EnsurePage` raises `num_pages_` to include it; reading it returns zeros until it is written.
This answers the "edge case to remember for M2" noted in `disk_manager.cpp.md`.

## M3 change
`num_pages_`, `num_reads_`, `num_writes_` are atomics. `AllocatePage` uses `fetch_add(1)` (atomic "return
the old value, then add 1"). The buffer pool only calls the disk manager under its own mutex; the atomics
are for monitoring threads that read the counters.