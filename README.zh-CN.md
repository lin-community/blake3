# blake3

[English](README.md) | 简体中文

纯 Lin 实现的 [BLAKE3](https://github.com/BLAKE3-team/BLAKE3) 密码学哈希、带密钥哈希（MAC）、可扩展输出函数（XOF）与密钥派生函数（KDF）。

- 零外部依赖（`[pure]`）
- 热路径 `@NoGC` 零堆分配压缩（`src/compress.lin`），支持直接块压缩、非对齐字读取与单块快路径
- 支持任意长度流式输入、完整 Merkle 树父链合并以及任意长度 XOF 输出（含 `Seek`）
- 已通过官方 BLAKE3 测试向量验证（含 100 KiB 多块输入与 131 字节 XOF 输出）

## 环境要求

- [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`

## 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/blake3" = "0.1.1"
```

## 用法

```lin
import blake3

fun Example() {
	// 一次性哈希
	let digest = blake3.Hash(b"hello world")

	// 带密钥哈希（MAC）
	let key: Array[U8, 32] = [0u8; 32]
	let mac = blake3.KeyedHash(key, b"message")

	// 密钥派生（KDF）
	let subkey = blake3.DeriveKey("shadowsocks 2022 session subkey", b"key material")

	// 流式哈希与任意长度 XOF 输出
	var h = blake3.Hasher.New()
	h.Update(b"hello ")
	h.Update(b"world")
	let out32 = h.Finalize()

	var xofBuf: Array[U8, 128] = Array.Zero()
	var reader = h.FinalizeXof()
	reader.Fill(xofBuf.AsSlice())

	// Reset 保留当前模式（普通 / 带密钥 / 密钥派生）
	h.Reset()
	_ = digest
	_ = mac
	_ = subkey
	_ = out32
}
```

## 公开 API

- `Hasher`：
  - `New() -> Hasher`
  - `NewKeyed(key: Array[U8, 32]) -> Hasher`
  - `NewDeriveKey(context: String) -> Hasher`
  - `Update(var self, data: Slice[U8])`
  - `Finalize(self) -> Array[U8, 32]`
  - `FinalizeInto(self, out: Slice[U8])`
  - `FinalizeXof(self) -> OutputReader`
  - `Reset(var self)`
- `OutputReader`：
  - `Fill(var self, out: Slice[U8])`
- 便捷函数：
  - `Hash(data: Slice[U8]) -> Array[U8, 32]`
  - `KeyedHash(key: Array[U8, 32], data: Slice[U8]) -> Array[U8, 32]`
  - `DeriveKey(context: String, keyMaterial: Slice[U8]) -> Array[U8, 32]`
- 错误类型（`src/error.lin`）：
  - `Blake3ErrorKind`、`Blake3Error`

## 说明

- `Finalize`、`FinalizeInto` 与 `FinalizeXof` 按值/不可变引用接收 `self`，不会消费或修改 `Hasher`，因此可在流式处理中途拍摄摘要快照并继续调用 `Update`。
- `FinalizeInto` 与 `OutputReader.Fill` 直接写入调用方提供的可变缓冲切片（`Array[U8, N].AsSlice()` 或 `List[U8].AsSlice()`），请勿传入只读静态字节字面量 `b"..."` 作为输出切片。

## 验证

```bash
lin fmt --check
lin check --deny-warnings
lin test --no-cache
```

## 许可证

[Apache-2.0](LICENSE)
