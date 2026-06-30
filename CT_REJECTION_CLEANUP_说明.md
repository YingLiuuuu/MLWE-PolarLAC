# 拒绝采样相关 constant-time 安全清理说明

本次按顺序完成以下修改：

1. 删除 q=257 参数集中未使用的 `rejection_uniformQ()` 旧路径。
   - 适用目录：POLARLAC-Light、POLARLAC-128、POLARLAC-256、POLARLAC-512Light。
   - 该函数未被当前 `poly_generate_uniformQ()` 调用，删除不影响运行路径。

2. `sample_screened_poly()` 改为直接写目标多项式，去掉 accepted 后的 `candidate -> output` 拷贝。
   - 仍保持相同的三元采样、nonce 增加顺序和 spectral bound 筛选条件。
   - 没有增加秘密相关的查表或早停；拒绝轮数本身与原实现一致。

3. 为 N=512/1024 的 FFT rejection 增加 bit-reversal 静态表。
   - N=512 使用 `g_bitrev8[256]`。
   - N=1024 使用 `g_bitrev9[512]`。
   - 表索引为公开循环变量，不依赖秘密数据；只替代运行时 bit-reversal 计算。

4. 修正 `cycles_test` 中 selected rejection / FFT bound check 的计时方式。
   - 使用 `static volatile int g_reject_sink` 接收结果，避免 `-O3/-flto` 删除被测调用。
   - 只影响 benchmark，不影响算法实现。

未执行会引入数据相关提前返回的 FFT final-stage early-stop，因此没有新增非 constant-time 控制流。
