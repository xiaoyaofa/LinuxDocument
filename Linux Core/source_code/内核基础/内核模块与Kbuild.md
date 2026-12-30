## 简介

内核模块（`.ko`）是可以动态加载和卸载的内核代码，和直接编译进内核的代码运行在同一内核空间。驱动通常以模块形式开发：编译成 `.ko`，启动后按需 `insmod`/`modprobe` 加载，卸载时执行 `module_exit()`。

模块有固定入口 `module_init()` 和出口 `module_exit()`，必须声明许可证，并通过 Kbuild 编译。

## 整体流程

```mermaid
graph TD
    A["编写模块源码 module_init / module_exit"] --> B["Kbuild Makefile: obj-m += hello.o"]
    B --> C["make -C 内核目录 M=模块目录 modules"]
    C --> D["生成 hello.ko"]
    D --> E["insmod / modprobe 加载"]
    E --> F["执行 module_init()"]
    F --> G["驱动工作"]
    G --> H["rmmod 卸载，执行 module_exit()"]
```

## 基础内容

### 模块入口和出口

```c
static int __init hello_init(void)
{
    return 0;
}

static void __exit hello_exit(void)
{
}

module_init(hello_init);
module_exit(hello_exit);
MODULE_LICENSE("GPL");
```

- `module_init()`/`module_exit()` 把函数放到模块初始化/退出段，加载时调用，卸载时调用。
- `__init` 标记的代码在模块初始化完成后释放；`__exit` 标记的代码在模块无法卸载（编译进内核）时直接丢弃。
- `MODULE_LICENSE("GPL")` 必须写，否则内核会标记 taint，且不能使用 `EXPORT_SYMBOL_GPL()` 导出的符号。
- 常用描述宏：`MODULE_AUTHOR()`、`MODULE_DESCRIPTION()`、`MODULE_VERSION()`、`MODULE_ALIAS()`。

### 模块参数

```c
static int count = 1;
module_param(count, int, 0644);
MODULE_PARM_DESC(count, "number of messages to print");
```

支持的类型有 `int`、`uint`、`long`、`ulong`、`charp`、`bool` 等。权限非 0 时会在 `/sys/module/<模块名>/parameters/` 下生成对应属性文件，用户空间可以读写。

### 导出符号

```c
/* 提供方 */
EXPORT_SYMBOL_GPL(my_helper);

/* 使用方 */
extern int my_helper(int val);
```

`EXPORT_SYMBOL()` 对所有模块可用，`EXPORT_SYMBOL_GPL()` 只对 GPL 模块可用。使用方模块会记录对提供方的依赖，卸载提供方前必须先卸载所有使用方。

### Kbuild

单文件模块：

```
obj-m += hello.o
```

多文件模块：

```
obj-m += mydrv.o
mydrv-y := main.o ops.o
```

在内核源码树外编译：

```
KDIR ?= /lib/modules/$(shell uname -r)/build
PWD := $(shell pwd)

all:
	$(MAKE) -C $(KDIR) M=$(PWD) modules

clean:
	$(MAKE) -C $(KDIR) M=$(PWD) clean
```

交叉编译时把 `KDIR` 指向 SDK 内核源码目录。完整模板见 [编译模块Makefile模板](../../编译模块Makefile模板.md)。

内核树内集成还需要 Kconfig：

```
config MY_DEMO
	tristate "MYIR demo driver"
	depends on OF
	help
	  Say Y or M here to enable the MYIR demo driver.
```

并在 Makefile 中按配置项编译：

```
obj-$(CONFIG_MY_DEMO) += my_demo.o
```

### 加载与查看

```
insmod hello.ko count=3
modprobe hello
lsmod
modinfo hello.ko
rmmod hello
```

- `insmod` 只加载指定文件，不处理依赖；`modprobe` 从模块目录查找并自动加载依赖。
- `/proc/modules` 和 `/sys/module/<模块名>/` 可以查看模块状态。
- 模块引用计数不为 0（例如设备正被打开）时，`rmmod` 会返回 `-EBUSY`。

## 基础例程

```c
#include <linux/init.h>
#include <linux/kernel.h>
#include <linux/module.h>
#include <linux/moduleparam.h>

static int count = 1;
module_param(count, int, 0644);
MODULE_PARM_DESC(count, "number of messages to print");

static int __init hello_init(void)
{
    int i;

    for (i = 0; i < count; i++)
        pr_info("hello: init, count=%d\n", count);
    return 0;
}

static void __exit hello_exit(void)
{
    pr_info("hello: exit\n");
}

module_init(hello_init);
module_exit(hello_exit);

MODULE_LICENSE("GPL");
MODULE_AUTHOR("example");
MODULE_DESCRIPTION("Minimal kernel module example");
```

对应的 Makefile：

```
obj-m += hello.o

KDIR ?= /lib/modules/$(shell uname -r)/build
PWD := $(shell pwd)

all:
	$(MAKE) -C $(KDIR) M=$(PWD) modules

clean:
	$(MAKE) -C $(KDIR) M=$(PWD) clean
```

## 注意事项

- 模块初始化失败时返回负错误码，驱动核心会根据返回值决定是否回滚 probe。
- `module_exit()` 返回前要停止自己创建的线程、定时器、工作队列，释放资源；否则卸载后仍运行的回调会导致崩溃。
- 一个源文件里只能使用一次 `module_init()`/`module_exit()`，多文件模块只在主文件里定义。
- `.ko` 文件名由 `obj-m` 中的目标名决定，不是由源码文件名决定。
- 内核模块运行在内核空间，没有内存保护，指针错误、越界会直接导致 oops/panic，调试时优先看 `dmesg`。

## 参考

- [Linux Kbuild 模块编译](https://docs.kernel.org/kbuild/modules.html)
- [Linux Kconfig 语言](https://docs.kernel.org/kbuild/kconfig.html)
- [Linux 内核模块 API](https://docs.kernel.org/core-api/kernel-api.html)
