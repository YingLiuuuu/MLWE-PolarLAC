# 性能优化版编译配置说明

本版本按照截图中的 x86 性能优化版要求统一了五套参数的 Makefile。

默认编译器和编译选项为：

```bash
gcc -O3 -march=x86-64 -mavx2 -mtune=native -flto -fomit-frame-pointer -std=c99 -Wpedantic -Wall -Wextra
```

对应 Makefile 变量：

```make
CC ?= gcc
OPTFLAGS ?= -O3 -march=x86-64 -mavx2 -mtune=native -flto -fomit-frame-pointer -std=c99 -Wpedantic -Wall -Wextra
LDFLAGS += -flto
```

默认使用性能优化后端：

```make
USE_SHAKE ?= 1
CFLAGS += -DBIT_USE_SHAKE=$(USE_SHAKE)
```

若需要按 API_PKC 辅助函数模式编译，可使用：

```bash
make USE_SHAKE=0
```

调试 KEM 重复测试轮数时，可临时传入：

```bash
make EXTRA_CFLAGS=-DTestNum=100 test
```

正式正确性测试不传 `-DTestNum`，默认 `TestNum=100000`。
