# Sampling AVX2 优化说明：XOF x4 与三元采样 fused 评估

本版本在 q=257 参数集的矩阵 A 采样中接入 SHAKE128 x4：

- POLARLAC-Light
- POLARLAC-128
- POLARLAC-256
- POLARLAC-512Light

实现方式：

1. 新增 `fips202x4.c`、`fips202x4.h`、`f1600x4.S`；
2. `fips202.c` 中 `KeccakF_RoundConstants` 改为外部可见，供 `f1600x4.S` 使用；
3. `symmetric.c/h` 新增 `bit_xof128x4_bytes_nonce0()`；
4. q=257 的 `poly_generate_uniformQ()` 一次并行展开 4 个矩阵多项式，对应 `K=2` 的 `A[0][0]`、`A[0][1]`、`A[1][0]`、`A[1][1]`。

保持不变：

- XOF 输入格式仍为 `seed || index0 || index1 || nonce0`；
- `transposed` 下 index 顺序保持原逻辑；
- q=257 的系数仍为 byte-to-int16 展开；
- q=769 的矩阵 A 采样保持原 rejection/base-769 路径，未强行接入 x4，避免改变 streaming rejection 行为。

关于三元采样 fused：

本轮实现并测试了去掉中间 `t[]` 的 fused AVX2 版本，包括 bit extraction + ternary map 融合。但在当前编译器和参数下，实际 cycles 没有稳定正收益，部分参数反而变慢。因此最终版本保留上一版两阶段 AVX2 实现：

- `buf -> t[]` 的 bitplane 展开为 AVX2；
- `t[] -> ternary coefficients` 为 AVX2；
- 不启用 fused 版本，避免性能回退。

测试：五套参数均通过 `make CC=clang test && ./test` 与 `make CC=clang kat_kem && ./kat_kem`。
