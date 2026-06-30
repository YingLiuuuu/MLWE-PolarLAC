# POLARLAC-128 FFT rejection 的 AVX2 友好化实现说明

本版本在 `PolarLAC-128-AVX2NTT-FusedAcc-FFTAVX2` 的基础上继续修改 FFT rejection 路径。上一版虽然已经将 FFT combine 层和 bound check 向量化，但复数乘法仍然沿用了更接近 C 标量写法的结构：先把 `re/im` 拆成 32-bit 向量，再用 3 次 `vpmulld` 完成 Karatsuba 形式的复数乘法。

本版本改为更适合 AVX2 的 `vpmaddwd` 复数乘法核。

## 1. 修改位置

主要修改文件：

```text
POLARLAC-128/fft.c
```

对外接口保持不变：

```c
int fft_within_bound_int16(const int16_t *a, int32_t bound);
int fft_within_bound_int16_avx2(const int16_t *a, int32_t bound);
void real_fft_unique_raw_i16(const int16_t *a, int stride, int n, ci16_t *out);
```

因此 `pke.c`、`sample.c` 等调用侧无需改动。

## 2. 核心变化

原先 AVX2 combine 中的复数乘法逻辑等价于：

```text
re = tw.re * odd.re - tw.im * odd.im
im = (tw.re + tw.im) * (odd.re + odd.im) - tw.re * odd.re - tw.im * odd.im
```

向量实现需要拆出 `re/im` 后执行 3 次 32-bit 乘法。

本版本改为：

```text
re = odd.re * tw.re + odd.im * (-tw.im)
im = odd.re * tw.im + odd.im * tw.re
```

对应 AVX2 实现为：

```text
re32 = vpmaddwd([odd.re, odd.im], [tw.re, -tw.im])
im32 = vpmaddwd([odd.re, odd.im], [tw.im,  tw.re])
```

这样每 8 个复数点的 twiddle 乘法只需要 2 次 `vpmaddwd`，避免了上一版的多次 `vpmulld`、`re/im` 拆分和额外 32-bit 加减。

## 3. 为什么更适合 AVX2

AVX2 对 16-bit 数据的乘加支持更强。FFT 输入、twiddle 和中间复数值都以 `int16_t` 表示，因此使用 `vpmaddwd` 可以直接把相邻的两个 16-bit lane 做乘加并输出 32-bit 结果，天然匹配复数乘法的二元点积结构。

相比上一版：

```text
旧路径：unpack re/im -> 3 * vpmulld -> 32-bit combine -> pack
新路径：2 * vpmaddwd -> round shift -> pack
```

因此新路径更接近 AVX2 的硬件优势。

## 4. 正确性

已对 10000 组三元随机输入比较：

```text
新 real_fft_unique_raw_i16() == 旧 real_fft_unique_raw_i16()
新 fft_within_bound_int16()  == 旧 fft_within_bound_int16()
```

同时通过：

```bash
make CC=clang test
./test
make CC=clang kat_kem
./kat_kem
make CC=clang cycles_test
./cycles_test
```

其中 `cycles_test` 的 sanity 为 `PASS`。

## 5. 本地粗测结果

在同一环境、低轮数 cycle 测试下，核心 FFT rejection 路径大致为：

```text
上一版 real half fft      : 约 3839 cycles
本版本 real half fft      : 约 3391 cycles

上一版 fft bound check    : 约 4131 cycles
本版本 fft bound check    : 约 3528 cycles

上一版 selected rejection : 约 4175 cycles
本版本 selected rejection : 约 3543 cycles
```

不同机器和编译器下绝对 cycle 会有波动，但该修改减少了 FFT combine 中的指令数量，通常应比上一版更稳定。
