# KEM 100000 次端到端正确性测试说明

本版本在五套参数的 `test.c` 中新增了 KEM 重复端到端正确性测试。

## 默认测试轮数

```c
#ifndef TestNum
#define TestNum 100000
#endif
```

即默认执行 100000 次：

```text
kem_keygen -> kem_enc -> kem_dec -> memcmp(ss, ss_dec)
```

每一轮均检查：

1. `kem_keygen()` 返回值；
2. `kem_enc()` 返回值；
3. `kem_dec()` 返回值；
4. `pk/sk/ct/ss` 输出长度是否与 API 长度一致；
5. 解封装共享密钥 `ss_dec` 是否与封装共享密钥 `ss` 完全一致。

## 临时覆盖测试轮数

调试时可通过编译参数覆盖默认值，例如：

```bash
make CC=clang CFLAGS='-O3 -std=c99 -fomit-frame-pointer -march=native -mavx2 -DBIT_USE_SHAKE=1 -DTestNum=20' test
./test
```

正式测试默认不传 `-DTestNum`，即为 100000 次。

## 已验证结果

五套参数均已执行默认 `TestNum=100000` 的 KEM 重复测试，结果均通过：

```text
[PASS] KEM repeated end-to-end roundtrip
All unit tests passed
```
