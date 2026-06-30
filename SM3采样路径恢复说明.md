# SM3/pseudoXOF 采样路径恢复说明

本版本针对 USE_SHAKE=0 的 SM3/pseudoXOF 模式，将矩阵 A 生成与三元采样 r/e/s 的采样函数恢复为附件 C 版本的普通 C 实现。

## 修改范围

修改文件：五套参数的 `sample.c`。

未修改 README/API_PKC 规定不可修改的文件：

- `drng.c`
- `drng.h`
- `auxfunc.c`
- `auxfunc.h`
- `KAT_KEM.c`

未修改 `pseudoXOF()`、`sm3hash()`、DRNG 以及 KAT 模板文件。

## 实现方式

`sample.c` 中保留两套采样路径：

- `USE_SHAKE=1`：继续走原 AVX2/SHAKE 性能路径，包括 SHAKE128x4、AVX2 byte-to-int16、AVX2 ternary map 等。
- `USE_SHAKE=0`：调用从附件 C 版本恢复的普通 C 采样函数，用于矩阵 A 生成和 r/e/s 三元采样。

公开接口不变：

```c
void poly_generate_uniformQ(polarlac_polymat *a, const uint8_t *seed, int transposed);
void poly_generate_tenary(int16_t *a, const uint8_t *seed, uint8_t nonce);
```

内部根据 `BIT_USE_SHAKE` 分派：

```c
#if BIT_USE_SHAKE
    poly_generate_uniformQ_avx(...);
#else
    poly_generate_uniformQ_c_sm3(...);
#endif
```

三元采样同理。

## 参数映射

AVX2 目录与附件 C 目录的采样实现对应关系：

- `POLARLAC-Light` <- `POLARLAC-Light`
- `POLARLAC-128` <- `POLARLAC-128`
- `POLARLAC-256` <- `POLARLAC-256`
- `POLARLAC-512Light` <- `POLARLAC-512`，即 N=1024, q=257
- `POLARLAC-512` <- `POLARLAC-512-Star`，即 N=1024, q=769

## 测试

已测试：

```sh
make CC=gcc USE_SHAKE=0 EXTRA_CFLAGS='-DTestNum=1 -DNTESTS=1 -DNBATCH=1' test
./test
```

五套参数均输出：

```text
All unit tests passed
```

已测试 SHAKE 模式回归：

```sh
make CC=gcc USE_SHAKE=1 EXTRA_CFLAGS='-DTestNum=1 -DNTESTS=1 -DNBATCH=1' test
./test
```

五套参数均输出：

```text
All unit tests passed
```

已测试 SM3 模式 KAT：

```sh
make CC=gcc USE_SHAKE=0 EXTRA_CFLAGS='-DTestNum=1 -DNTESTS=1 -DNBATCH=1' kat_kem
./kat_kem
```

五套参数均可正常生成 KAT。
