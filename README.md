# blake3

Pure-Lin implementation of the [BLAKE3](https://github.com/BLAKE3-team/BLAKE3) cryptographic hash function, keyed hash (MAC), extendable-output function (XOF), and key derivation function (KDF).

纯 Lin 实现的 [BLAKE3](https://github.com/BLAKE3-team/BLAKE3) 密码学哈希、带密钥哈希（MAC）、可扩展输出函数（XOF）与密钥派生函数（KDF）。

- Zero external dependencies (`[pure]`)
- `@NoGC` zero-heap-allocation compression hot path (`src/compress.lin`)
- Supports arbitrary streaming input, full Merkle tree parent chaining, and arbitrary-length XOF output
- Verified against official BLAKE3 test vectors (including 100 KiB multi-chunk input and 131-byte XOF)

## Usage / 用法

```lin
import blake3

fun Example() {
	// One-shot hash
	let digest = blake3.Hash(b"hello world")

	// Keyed hash (MAC)
	let key: Array[U8, 32] = [0u8; 32]
	let mac = blake3.KeyedHash(key, b"message")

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
	_ = mac
	_ = subkey
	_ = out32
}
```

## Public API

- `Hasher`:
  - `New() -> Hasher`
  - `NewKeyed(key: Array[U8, 32]) -> Hasher`
  - `NewDeriveKey(context: String) -> Hasher`
  - `Update(var self, data: Slice[U8])`
  - `Finalize(self) -> Array[U8, 32]`
  - `FinalizeInto(self, out: Slice[U8])`
  - `FinalizeXof(self) -> OutputReader`
  - `Reset(var self)`
- `OutputReader`:
  - `Fill(var self, out: Slice[U8])`
- Convenience functions:
  - `Hash(data: Slice[U8]) -> Array[U8, 32]`
  - `KeyedHash(key: Array[U8, 32], data: Slice[U8]) -> Array[U8, 32]`
  - `DeriveKey(context: String, keyMaterial: Slice[U8]) -> Array[U8, 32]`
- Error types (`src/error.lin`):
  - `Blake3ErrorKind`, `Blake3Error`

## Notes

- `Finalize`, `FinalizeInto`, and `FinalizeXof` take `self` by value/immutable reference and do not consume or mutate the `Hasher`, so you can snapshot digests mid-stream and continue calling `Update`.
- `FinalizeInto` and `OutputReader.Fill` write directly into the caller-provided mutable buffer slice (`Array[U8, N].AsSlice()` or `List[U8].AsSlice()`). Do not pass a read-only static `b"..."` byte literal as the output slice.

## Verification / 验证

```bash
lin fmt --check
lin check --deny-warnings
lin test --no-cache
```

## License

[Apache-2.0](LICENSE)
