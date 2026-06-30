# 清理说明

本版本删除了未启用/未调用的旧代码路径：

1. 删除 `ntt.c/ntt.h/params.h` 中的共轭 NTT rejection 相关宏、函数、声明和测试项。当前筛选统一使用 `fft_within_bound_int16()`。
2. 删除 `ntt.c` 中原始 C 版 `base_mul()` / 标量 pointwise 乘法 NTT 残留；NTT、INTT、pointwise 乘法统一通过 `ntt_avx2.c` 后端。
3. 删除 `.bak`、`.DS_Store`、旧修改说明等容易造成误读的冗余文件。

保留内容均为当前 Makefile 构建、PKE/KEM 调用或测试需要的源码。
