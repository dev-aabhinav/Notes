# Walkthrough: `engine/src/log_record.cpp` (M2)

Read `log_record.h.md` first.

## Helpers (anonymous namespace, line 10)
```cpp
template <typename T>
void Put(std::vector<char>* out, T value) {
    const char* p = reinterpret_cast<const char*>(&value);
    out->insert(out->end(), p, p + sizeof(T));
}
```
Appends the raw bytes of an integer (little-endian on our machines). Viewing any object's bytes as
`char` is always allowed in C++ (the one exception to strict aliasing).

```cpp
class Reader {
    template <typename T> bool Get(T* value) { if (pos_ + sizeof(T) > size_) return false; memcpy(...); ... }
    bool GetBytes(std::vector<char>* out, std::size_t n) { ... }
    bool AtEnd() const { return pos_ == size_; }
};
```
**Every read is bounds-checked against the record's size.** A corrupted length field (say "len = 60,000")
can therefore never make decoding read past the buffer. Without these checks, a torn log tail could crash
recovery with a segfault, the worst possible place to crash.

## Describe (line 77)
`std::ostringstream` builds a string with `<<`, like `std::cout`. Used for the recovery log lines.

## SerializeLogRecord (line 104)
1. Write the 40-byte header with **size and crc as 0 placeholders** (we do not know them yet).
2. Write the payload for the record's type (`switch`).
3. Patch `size` = bytes written.
4. Compute the CRC over the whole record (crc field still 0) and patch it in.

Computing the CRC *with the crc field zeroed* is the standard trick for a checksum stored inside the data
it protects; the reader zeroes the field in a copy before recomputing.

`out->insert(out->end(), 6, 0)` appends six zero bytes (reserved/padding): explicit, so the file format
never contains uninitialised memory.

## DeserializeLogRecord (line 163): the paranoid reader
In order:
1. Fewer than 40 bytes available: not a record.
2. Read `size`; reject `size < 40`, `size > kMaxLogRecordSize`, or `size > available` (a record that runs
   past the end of what was written: the classic torn tail; a zero-filled tail gives size 0).
3. Copy the record, zero the crc field, recompute, compare. Mismatch: not a record.
4. Decode the header; reject unknown types.
5. Decode the payload with the bounds-checked `Reader`.
6. **`in.AtEnd()` must be true**: a record whose payload is shorter or longer than its type implies is
   corrupt, even if the CRC matched.
7. For page records, `offset + len <= 4096`: otherwise redo would write past the end of a page frame.

Each check costs nanoseconds; each one closes a way for a damaged log to corrupt memory or data.

## Tests (`wal_test.cpp`)
`LogRecordTest.EveryTypeRoundTrips` (all 6 payload shapes survive serialize/deserialize with every field
equal) and `LogRecordTest.DamagedRecordsAreRejected` (truncated at 0, 10, 40 and size-1 bytes; a flipped
bit in the header, the payload and the last byte; 200 zero bytes).

## M5
OP_END layout: `op:u8 | pad:1 | key_len:u16 | op_page:i32 | value:i64 | undo_next:u64 | key[key_len]`.
The key goes last because its length varies. `Describe()` prints an 8-byte key as its int64 and heap
operations as "heap insert row (page,slot)".
