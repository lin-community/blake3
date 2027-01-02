# blake3

English | [简体中文](README.zh-CN.md)

Pure-Lin implementation of the [BLAKE3](https://github.com/BLAKE3-team/BLAKE3) cryptographic hash function, keyed hash (MAC), extendable-output function (XOF), and key derivation function (KDF).

- Zero external dependencies (`[pure]`)
- `@NoGC` zero-heap-allocation compression hot path (`src/compress.lin`, `src/simd4.lin`, `src/simd_xof.lin`) with unrolled 4-way `core.simd.U32x4` chunk/parent/XOF parallelism and dedicated vector-register single-block/single-chunk fast paths on `aarch64` / `x86_64`
- Supports arbitrary streaming input, full Merkle tree parent chaining, constant-time MAC verification (`VerifyMac`), volatile zeroization (`Zeroize`), and arbitrary-length XOF output with random-access `Seek`
- Verified against official BLAKE3 test vectors (including 100 KiB multi-chunk input, 131-byte XOF, 64-bit XOF counter wraparound, and concurrent `--race` stress tests)

## Requirements

- [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`

## Installation

Add `blake3` to your `lin.toml`:

```toml
[dependencies]
"lin-community/blake3" = "0.1.9"
```

## Usage

```lin
import blake3

fun Example() {
	// One-shot hash
	let digest = blake3.Hash(b"hello world")

	// Keyed hash (MAC) and constant-time verification
	let key: Array[U8, 32] = Array.Zero()
	let mac = blake3.KeyedHash(key, b"message")
	let ok = blake3.VerifyMac(key, b"message", mac.AsSlice())

	// Key derivation (KDF)
	let subkey = blake3.DeriveKey("shadowsocks 2022 session subkey", b"key material")

	// Streaming hasher and arbitrary-length XOF
	var h = blake3.Hasher.New()
	h.Update(b"hello ")
	h.Update(b"world")
	let out32 = h.Finalize()

	var xofBuf: Array[U8, 128] = Array.Zero()
	var reader = h.FinalizeXof()
	reader.Fill(xofBuf.AsSlice())

	// Reset keeps the current mode (plain / keyed / derive_key)
	h.Reset()
	_ = digest
	_ = ok
	_ = subkey
	_ = out32
}
```

## Public API

- `Hasher`:
  - `New() -> Hasher`
  - `NewKeyed(key: Array[U8, 32]) -> Hasher`
  - `NewKeyedSlice(key: Slice[U8]) -> Hasher ! Blake3Error`
  - `NewDeriveKey(context: String) -> Hasher`
  - `Update(var self, data: Slice[U8])`
  - `Finalize(self) -> Array[U8, 32]`
  - `FinalizeInto(self, out: Slice[U8])`
  - `FinalizeXof(self) -> OutputReader`
  - `Reset(var self)`
  - `Zeroize(var self)`
- `OutputReader`:
  - `Seek(var self, offset: U64)`
  - `Fill(var self, out: Slice[U8])`
  - `Zeroize(var self)`
- Convenience functions:
  - `Hash(data: Slice[U8]) -> Array[U8, 32]`
  - `KeyedHash(key: Array[U8, 32], data: Slice[U8]) -> Array[U8, 32]`
  - `KeyedHashSlice(key: Slice[U8], data: Slice[U8]) -> Array[U8, 32] ! Blake3Error`
  - `VerifyMac(key: Array[U8, 32], data: Slice[U8], expectedTag: Slice[U8]) -> Bool`
  - `DeriveKey(context: String, keyMaterial: Slice[U8]) -> Array[U8, 32]`
  - `DeriveKeyInto(context: String, keyMaterial: Slice[U8], out: Slice[U8])`
  - `HashMany4(keyWords: Array[U32, 8], chunks: Slice[U8], counter: U64, flags: U32) -> Array[Array[U32, 8], 4]`
- Error types (`src/error.lin`):
  - `Blake3ErrorKind`, `Blake3Error`

## Benchmarks

Measured on Apple Silicon (`aarch64-macos`) with `Lin 0.22.0` (`lin bench --opt speed --samples 5 --time 300ms .`), all benchmarks `0 B / 0 allocs`:

| Benchmark | `0.1.3` Baseline | `0.1.4` Optimized | Speedup | C `-O3` Scalar Ref |
|---|---:|---:|---:|---:|
| `BenchBlake3Xof_1KB` | `3.9 us` (`251.8 MB/s`) | **`612.6 ns` (`1.56 GB/s`)** | **6.37×** | `0.67 us` (`1.45 GB/s`) |
| `BenchBlake3Hash_1KB` | `3.2 us` (`300.9 MB/s`) | **`1.7 us` (`571.3 MB/s`)** | **1.88×** | `0.75 us` (`1.30 GB/s`) |
| `BenchBlake3Hash_64B` | `257.6 ns` (`237.0 MB/s`) | **`140.2 ns` (`435.3 MB/s`)** | **1.84×** | `50.3 ns` (`1.21 GB/s`) |
| `BenchBlake3DeriveKey_64B` | `602.3 ns` (`101.3 MB/s`) | **`347.9 ns` (`175.4 MB/s`)** | **1.73×** | — |
| `BenchBlake3Hash_64KB` | `37.0 us` (`1.65 GB/s`) | **`33.0 us` (`1.85 GB/s`)** | **1.12×** | — |

## Notes

- `Finalize`, `FinalizeInto`, and `FinalizeXof` take `self` by value/immutable reference and do not consume or mutate the `Hasher`, so you can snapshot digests mid-stream and continue calling `Update`.
- `FinalizeInto` and `OutputReader.Fill` write directly into the caller-provided mutable buffer slice (`Array[U8, N].AsSlice()` or `List[U8].AsSlice()`). Do not pass a read-only static `b"..."` byte literal as the output slice.

## Verification

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache -v .
lin test --no-cache --opt speed -v .
lin test --no-cache --race -v .
lin test --no-cache --ubsan -v .
```

## License

[Apache-2.0](LICENSE)
