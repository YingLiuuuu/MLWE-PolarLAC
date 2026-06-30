# AVX2 性能优化检查说明

本轮基于性能优化编译配置（gcc、-O3、-march=x86-64、-mavx2、-mtune=native、-flto、-fomit-frame-pointer、C99、Wall/Wextra/Wpedantic）检查 AVX2 热路径。

## 修改范围

仅修改五套参数的 `ntt.c`，没有修改 `polar.c` / `polar.h`。

## 已实施优化：NTT glue 层对齐快路径

原实现为了安全调用 `_mm256_load_si256()`，所有 `mq_poly_ntt()`、`mq_poly_intt()`、`mq_poly_pointwise_mul()` 都先复制到 64-byte aligned 临时数组，再调用 AVX2 后端，最后再复制回来。

在 PKE/KEM 主路径中，`polarlac_poly`、`polarlac_polyvec`、`polarlac_polymat` 已经使用 `POLARLAC_ALIGN64` 对齐，因此这些临时 `memcpy` 在热路径中大多是冗余的。本轮新增运行时对齐检测：

```c
static inline int polarlac_ntt_is_aligned32(const void *p)
{
    return (((uintptr_t)p) & 31u) == 0u;
}
```

当输入/输出已经 32-byte aligned 时，直接调用 AVX2 NTT/INTT/pointwise 后端；如果外部测试或其他代码传入未对齐数组，则自动回退到原来的 aligned 临时数组路径，保证兼容性。

## POLARLAC-512Light 额外修正

`mq_poly_pointwise_accumulate_aligned()` 原来内部调用 `mq_poly_pointwise_mul()`，会再次触发 a/b/r 的复制包装。本轮改为直接调用：

```c
lazyincom_mul_mod_avx2((int16_t *)a, (int16_t *)b, prod);
```

减少一次点乘包装开销。

## 未修改内容

- 未修改 polar 码部分；
- 未改变 NTT/INTT 数学实现；
- 未改变采样分布；
- 未改变压缩解压格式；
- 未改变 API/KEM 接口。

## 实测效果摘要

低轮数 cycles_test 粗测，cycles 存在波动，以下用于观察优化方向：

### POLARLAC-256

- ntt：约 1106 -> 624 cycles，约 1.77x
- intt：约 1087 -> 659 cycles，约 1.65x
- pointwise mul：约 30909 -> 2201 cycles，约 14.0x
- poly_mul：约 11554 -> 3965 cycles，约 2.9x
- PKE_Encrypt total：约 166892 -> 130211 cycles，约 1.28x
- PKE_Decrypt total：约 89792 -> 62000 cycles，约 1.45x

### POLARLAC-512Light

- ntt：约 2330 -> 1529 cycles，约 1.52x
- intt：约 2759 -> 1782 cycles，约 1.55x
- poly_mul_with_cached_ntt：约 10742 -> 9060 cycles，约 1.19x
- PKE_KeyGen total：约 258737 -> 216403 cycles，约 1.20x
- PKE_Encrypt total：约 329654 -> 258040 cycles，约 1.28x
- PKE_Decrypt total：约 178335 -> 135351 cycles，约 1.32x

