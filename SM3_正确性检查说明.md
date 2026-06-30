# SM3 / pseudoXOF 模式正确性检查说明

本版本修复了 `USE_SHAKE=0` 编译路径中的一个类型错误，并调整 Makefile，使 SM3/pseudoXOF 模式下不再编译未使用的 fips202 / fips202x4 / f1600x4.S 文件。

## 修复内容

1. `symmetric.c` 中 `bit_xof128x4_bytes_nonce0()` 的 SM3 fallback 路径：
   - 原代码误用了不存在的类型 `bit_xof128_stream`；
   - 已修正为 `xof128_stream`。

2. `Makefile` 中按 `USE_SHAKE` 选择 symmetric backend 源文件：
   - `USE_SHAKE=1`：编译 `fips202.c fips202x4.c f1600x4.S`，启用 SHAKE / SHAKE128x4；
   - `USE_SHAKE=0`：只编译 `auxfunc.c` 和统一 `symmetric.c`，走 `sm3hash()` / `pseudoXOF()`。

3. `bit_xof128x4_bytes_nonce0()` 在 SM3 模式下没有真正 x4 并行，而是顺序调用 4 个 `xof128_stream`，保证接口和矩阵 A 生成规则不变。

## 测试情况

SM3/pseudoXOF 模式下，五套参数均通过：

```bash
make CC=gcc USE_SHAKE=0 OPTFLAGS='-O2 -march=x86-64 -mavx2 -mtune=native -fomit-frame-pointer -std=c99 -Wpedantic -Wall -Wextra' EXTRA_CFLAGS='-DTestNum=2' test
./test
```

结果均包含：

```text
All unit tests passed
```

并通过：

```bash
make CC=gcc USE_SHAKE=0 OPTFLAGS='-O2 -march=x86-64 -mavx2 -mtune=native -fomit-frame-pointer -std=c99 -Wpedantic -Wall -Wextra' kat_kem
./kat_kem
```

五套参数的 `kat_kem` 均能正常生成 output 文件。

同时确认 `USE_SHAKE=1` 模式下，五套参数的小轮数 `test` 仍然通过。

## 说明

默认 Makefile 仍使用性能模式 `USE_SHAKE=1`；若要按 API_PKC 辅助函数要求检查或提交，可使用：

```bash
make USE_SHAKE=0
```
