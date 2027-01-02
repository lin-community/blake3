# blake3

[English](README.md) | 简体中文

纯 Lin 实现的 [BLAKE3](https://github.com/BLAKE3-team/BLAKE3) 密码学哈希、带密钥哈希（MAC）、可扩展输出函数（XOF）与密钥派生函数（KDF）。

- 零外部依赖（`[pure]`）
- 热路径 `@NoGC` 零堆分配压缩（`src/compress.lin`、`src/simd4.lin`、`src/simd_xof.lin`），支持 7 轮展开的 4 路 `core.simd.U32x4` 并行块 / 父节点 / XOF 压缩，以及 `aarch64` / `x86_64` 向量寄存器单块 / 单 chunk 快路径
- 支持任意长度流式输入、完整 Merkle 树父链合并、常量时间 MAC 校验（`VerifyMac`）、敏感状态易失性清零（`Zeroize`）以及支持随机 `Seek` 的任意长度 XOF 输出
- 已通过官方 BLAKE3 测试向量验证（含 100 KiB 多块输入、131 字节 XOF、64 位 XOF 计数器回绕及并发 `--race` 测试）

## 环境要求

- [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`

## 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/blake3" = "0.1.9"
```

## 用法

```lin
import blake3

fun Example() {
	// 一次性哈希
	let digest = blake3.Hash(b"hello world")

	// 带密钥哈希（MAC）与常量时间校验
	let key: Array[U8, 32] = Array.Zero()
	let mac = blake3.KeyedHash(key, b"message")
	let ok = blake3.VerifyMac(key, b"message", mac.AsSlice())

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
	_ = ok
	_ = subkey
	_ = out32
}
```

## 公开 API

- `Hasher`：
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
- `OutputReader`：
  - `Seek(var self, offset: U64)`
  - `Fill(var self, out: Slice[U8])`
  - `Zeroize(var self)`
- 便捷函数：
  - `Hash(data: Slice[U8]) -> Array[U8, 32]`
  - `KeyedHash(key: Array[U8, 32], data: Slice[U8]) -> Array[U8, 32]`
  - `KeyedHashSlice(key: Slice[U8], data: Slice[U8]) -> Array[U8, 32] ! Blake3Error`
  - `VerifyMac(key: Array[U8, 32], data: Slice[U8], expectedTag: Slice[U8]) -> Bool`
  - `DeriveKey(context: String, keyMaterial: Slice[U8]) -> Array[U8, 32]`
  - `DeriveKeyInto(context: String, keyMaterial: Slice[U8], out: Slice[U8])`
  - `HashMany4(keyWords: Array[U32, 8], chunks: Slice[U8], counter: U64, flags: U32) -> Array[Array[U32, 8], 4]`
- 错误类型（`src/error.lin`）：
  - `Blake3ErrorKind`、`Blake3Error`

## 性能基准

测试环境：Apple Silicon（`aarch64-macos`），`Lin 0.22.0`（`lin bench --opt speed --samples 5 --time 300ms .`），所有基准均为 `0 B / 0 allocs`：

| 基准项 | `0.1.3` 基线 | `0.1.4` 优化后 | 加速比 | C `-O3` 标量参考 |
|---|---:|---:|---:|---:|
| `BenchBlake3Xof_1KB` | `3.9 us`（`251.8 MB/s`） | **`612.6 ns`（`1.56 GB/s`）** | **6.37×** | `0.67 us`（`1.45 GB/s`） |
| `BenchBlake3Hash_1KB` | `3.2 us`（`300.9 MB/s`） | **`1.7 us`（`571.3 MB/s`）** | **1.88×** | `0.75 us`（`1.30 GB/s`） |
| `BenchBlake3Hash_64B` | `257.6 ns`（`237.0 MB/s`） | **`140.2 ns`（`435.3 MB/s`）** | **1.84×** | `50.3 ns`（`1.21 GB/s`） |
| `BenchBlake3DeriveKey_64B` | `602.3 ns`（`101.3 MB/s`） | **`347.9 ns`（`175.4 MB/s`）** | **1.73×** | — |
| `BenchBlake3Hash_64KB` | `37.0 us`（`1.65 GB/s`） | **`33.0 us`（`1.85 GB/s`）** | **1.12×** | — |

## 说明

- `Finalize`、`FinalizeInto` 与 `FinalizeXof` 按值/不可变引用接收 `self`，不会消费或修改 `Hasher`，因此可在流式处理中途拍摄摘要快照并继续调用 `Update`。
- `FinalizeInto` 与 `OutputReader.Fill` 直接写入调用方提供的可变缓冲切片（`Array[U8, N].AsSlice()` 或 `List[U8].AsSlice()`），请勿传入只读静态字节字面量 `b"..."` 作为输出切片。

## 验证

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache -v .
lin test --no-cache --opt speed -v .
lin test --no-cache --race -v .
lin test --no-cache --ubsan -v .
```

## 许可证

[Apache-2.0](LICENSE)
