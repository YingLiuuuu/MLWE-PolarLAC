# 编译指令对照检查

已按截图要求设置五套参数的 Makefile：

```sh
gcc -O3 -march=x86-64 -mavx2 -mtune=native -flto -fomit-frame-pointer -std=c99 -Wpedantic -Wall -Wextra
```

Makefile 中对应配置为：

```make
CC ?= gcc
OPTFLAGS ?= -O3 -march=x86-64 -mavx2 -mtune=native -flto -fomit-frame-pointer -std=c99 -Wpedantic -Wall -Wextra
CFLAGS += $(OPTFLAGS) $(EXTRA_CFLAGS)
LDFLAGS += -flto
```

说明：`-flto` 同时出现在编译和链接阶段，避免只编译启用 LTO 而链接阶段未启用。

快速验证：五套参数在 `USE_SHAKE=0` 和 `USE_SHAKE=1` 下均可用小轮数测试通过。
