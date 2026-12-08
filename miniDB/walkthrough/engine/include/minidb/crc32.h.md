# Walkthrough: `engine/include/minidb/crc32.h` (M2)

## What it is for
A **checksum** for every log record. If a crash interrupts an append, the end of the log holds a
partial or garbled record. Recovery must notice that and stop there instead of decoding garbage.
The record stores a CRC of its own bytes; a mismatch means "not a valid record: the log ends here".

**Analogy.** Each line in the register ends with a small number computed from the line's letters. If ink
was smudged or the line was cut off mid-way by the fire, the number no longer matches.

## How CRC-32 works (enough to explain it)
Treat the bytes as one huge binary number and take the remainder of dividing it by a fixed 33-bit
polynomial (`0x04C11DB7`), using XOR instead of subtraction. Any single-bit error, any burst error up to
32 bits, and almost all other damage change the remainder. It is **not** cryptographic: it detects
accidents, not attackers.

## Line by line

```cpp
constexpr std::array<std::uint32_t, 256> MakeCrc32Table() { ... }
inline constexpr std::array<std::uint32_t, 256> kCrc32Table = MakeCrc32Table();
```
- Processing one byte at a time with a 256-entry lookup table is the classic fast implementation.
- **C++ feature: `constexpr` function** (C++14/17): can run at compile time. The table is computed by the
  compiler and stored in the binary: no start-up cost.
- **C++ feature: `inline constexpr` variable** (C++17): a constant defined in a header that is shared by
  every .cpp that includes it (one definition, no linker errors).
- **C++ feature: `std::array<T, N>`**: a fixed-size array with value semantics, usable in `constexpr`.
- `0xEDB88320` is the bit-reversed polynomial; the table builder shifts right ("reflected CRC"), which is
  the zlib / Ethernet convention.

```cpp
inline std::uint32_t Crc32(const void* data, std::size_t len) {
    std::uint32_t crc = 0xFFFFFFFFu;
    for (...) crc = table[(crc ^ p[i]) & 0xFF] ^ (crc >> 8);
    return crc ^ 0xFFFFFFFFu;
}
```
Start with all ones and invert at the end (standard; makes leading zero bytes count). The check value
`Crc32("123456789") == 0xCBF43926` is asserted in `Crc32Test.StandardCheckValue`, which proves this is
the standard CRC-32 and not a home-made variant.

## Alternatives
CRC32C (Castagnoli) has a hardware instruction on x86 (SSE4.2) and is what RocksDB, Postgres and ext4
use; xxHash is faster in software. Plain table CRC-32 is the simplest to explain and plenty fast at our
log rates.
