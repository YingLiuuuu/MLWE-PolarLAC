# SM3/pseudoXOF 模式下矩阵 A 生成路径优化说明

本次修改只针对 `USE_SHAKE=0` 时的矩阵 A 生成路径做实现优化，不修改 API_PKC README 中规定不可修改的文件：`drng.c/.h`、`auxfunc.c/.h`、`KAT_KEM.c`。

## 修改内容

1. 在 `symmetric.c/h` 中新增单路接口：

```c
int bit_xof128_bytes_nonce0(unsigned char *out, size_t out_len_bytes,
                             const unsigned char *in, size_t in_len_bytes);
```

该接口在 `USE_SHAKE=0` 下直接构造与 `bit_xof128_stream_squeeze()` 等价的输入：

```text
seed || matrix_index_0 || matrix_index_1 || nonce(0) || block(0,4 bytes)
```

然后调用模板提供的 `pseudoXOF()`。没有修改 `pseudoXOF()` 和 `auxfunc.c/.h`。

2. q=257 参数集的矩阵 A 生成路径：

- `USE_SHAKE=1`：仍使用 SHAKE128x4；
- `USE_SHAKE=0`：不再通过 x4 fallback 顺序模拟四路 stream，而是逐个多项式调用 `bit_xof128_bytes_nonce0()`；
- 每个 pseudoXOF 输出写入 32-byte aligned 临时 buffer；
- 使用 AVX2 byte-to-int16 展开写入目标多项式。

3. AVX2 展开的并行度：

```text
32 bytes -> 32 int16_t coefficients / loop
```

## 正确性

该修改不改变：

- seed 输入；
- transposed 规则；
- matrix index 顺序；
- nonce=0；
- pseudoXOF 的输入格式；
- q=257 byte-to-coeff 的映射。

因此输出矩阵 A 与原 stream-squeeze 路径保持等价。

## 测试

已测试：

```bash
make CC=gcc USE_SHAKE=0 EXTRA_CFLAGS='-DTestNum=1 -DNTESTS=1 -DNBATCH=1' test cycles_test
./test
./cycles_test
```

五套参数均通过 `All unit tests passed` 和 `cycles_test sanity : PASS`。

也测试了 `USE_SHAKE=1`，五套参数均通过 `All unit tests passed`。
