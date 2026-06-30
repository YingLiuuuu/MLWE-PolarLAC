# 未使用内容清理说明

本次清理基于 `PolarLAC-MLWE-AVX2-PerfBuild-NTTFastPath`，目标是在不修改 `polar.c/polar.h` 的前提下，删除 GCC `-O3 -flto -Wall -Wextra -Wpedantic` 下暴露出的未使用变量、表和函数。

## 清理内容

1. NTT 表定义整理
   - 将 `ntt.h` 中的 `static f[]/fn[]` 表改为 `extern` 声明；
   - 新增 `ntt_tables.c` 统一定义 `f[]/fn[]`；
   - 避免每个包含 `ntt.h` 的 translation unit 都生成一份静态表并触发 unused warning。

2. 删除未使用的 q=257 `qinv[]` 表
   - 该表在当前 AVX2 NTT/pointwise/PKE 后处理中没有被引用；
   - 已从 `ntt.h` 中删除。

3. 删除未使用的 AVX2 NTT 派生表/常量
   - 删除 `ntt_avx2_params.h` 中未被使用的 `poly_basemul_f[]`；
   - 保留实际被 AVX2 点乘使用的 `poly_basemul_f2[]`；
   - 删除未使用的 `INVERSE_N_BETA2_2`。

4. 删除未使用的采样 helper
   - 删除未默认启用的 fused ternary helper；
   - 删除不属于当前参数三元采样类型的 helper；
   - q=769 参数删除已不在主路径调用的 `pack_uniformQ_tmp()`、`sample_uniformQ_packed()`、`poly_unpack()`；
   - 删除 rejection 中未使用的局部变量 `mask`。

5. 删除未使用的 c2 scalar pack/unpack fallback
   - 当前五套参数的 `D_C2_BITS` 固定为 3 或 4，已走专用 pack/unpack 路径；
   - 删除不再可达的 `pack_c2_dbit_scalar()` 和 `unpack_c2_dbit_scalar()` 及其预处理 fallback 分支。

## 未修改部分

- 未修改 `polar.c`；
- 未修改 `polar.h`；
- 未修改算法接口；
- 未修改 KEM/PKE 主流程。

## 验证

已用 GCC 性能编译配置进行小轮数测试：

```bash
make CC=gcc EXTRA_CFLAGS='-DTestNum=5' test
./test
```

Light/128/256 通过；512/512Light 使用 `TestNum=2` 通过。所有参数均输出：

```text
All unit tests passed
```

非 Polar 代码在 GCC `-Wall -Wextra -Wpedantic` 下未再出现 unused 相关 warning。`polar.c` 的原有 warning 保留，因为本轮明确不修改 Polar 码部分。
