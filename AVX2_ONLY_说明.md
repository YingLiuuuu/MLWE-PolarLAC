# AVX2-only FFT path cleanup

本版本删除了 `fft.c` 中不会走 AVX2 的 scalar fallback 分支。

修改要点：

1. 五套参数的 `fft.c` 均增加：

```c
#ifndef __AVX2__
#error "This AVX2 implementation must be compiled with -mavx2."
#endif
```

2. `#if defined(__AVX2__) ... #else ... #endif` 中的非 AVX2 fallback 已删除。

3. `fft_combine_scalar()` 仍保留。它不是编译选项 fallback，而是 AVX2 FFT 小规模 stage/tail 使用的固定辅助函数；删除会影响当前 AVX2 FFT 调度。

4. 如果编译命令没有 `-mavx2`，编译会直接报错，不再静默切到 scalar 路径。

测试：
- USE_SHAKE=0/1 下五套参数 `./test` 快速正确性测试通过。
- POLARLAC-256 `cycles_test` sanity 通过。
- 手动移除 `-mavx2` 编译时，按预期触发 `#error`。
