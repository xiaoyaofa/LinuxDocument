# Linux Core source_code 阅读指南

本目录整理 Linux 内核驱动的公共基础笔记，面向**已有 Linux 驱动基础**的读者（写过字符设备或平台驱动、了解设备树、`probe()`、`file_operations` 的基本流程），用于系统梳理内核机制、查漏补缺和复习回顾，不是零基础入门教程。

按具体外设（I2C、SPI、音频、摄像头等）做的项目调试记录放在 `Linux Core/driver/` 和各平台目录；这里只讲写驱动需要掌握的内核公共部分。

## 推荐阅读顺序（复习路线）

按「驱动接口 → 内核机制 → 内存与硬件访问 → 按需查阅」组织，适合有基础后按这条路线系统复习一遍。不需要从第一条顺序通读，可以按当前问题跳转，前置关系见流程图。

```mermaid
graph TD
    A["设备模型 + 设备树API"] --> B["字符设备 + 字符设备进阶"]
    B --> C["DEVICE_ATTR与sysfs设备属性"]
    A --> D["并发与同步"]
    D --> E["中断 / 软中断 / tasklet / 工作队列"]
    D --> F["时间与延时 / 等待队列 / 内核线程"]
    E --> G["内核内存管理 + DMA与寄存器访问"]
    F --> G
    G --> H["按需：gpio / firmware / 电源管理 / 调试"]
```

### 一、驱动接口：设备模型与用户空间接口

1. [设备模型](设备模型/设备模型.md)：kobject、device/bus/driver/class、probe 匹配、uevent，理清驱动在设备模型里的位置。
2. [设备树API](设备树/设备树API.md)：`compatible`、`reg`、`interrupts`、`of_*` 读取接口，和驱动资源获取对应起来。
3. [字符设备](字符设备/字符设备.md)：设备号、cdev、`file_operations`、`/dev` 节点。
4. [字符设备进阶](字符设备/字符设备进阶.md)：`ioctl`、`poll`、`mmap`、非阻塞读写，实际字符设备驱动更常用。
5. [DEVICE_ATTR 与 sysfs 设备属性](设备模型/DEVICE_ATTR与sysfs设备属性.md)：sysfs 属性读写、属性组，设备状态和配置的常用出口。

### 二、内核机制：并发、中断与异步

6. [并发与同步](并发与同步/并发与同步.md)：原子操作、自旋锁、mutex、completion、RCU、内存屏障，写可中断、多实例驱动前先看。
7. [中断](中断/中断.md)：中断申请、中断上下文和上下半部。
8. [软中断](中断/软中断.md)：软中断机制和触发方式。
9. [tasklet](中断/tasklet.md)：基于软中断的小任务下半部。
10. [工作队列](中断/工作队列.md)：推迟到进程上下文执行的工作。
11. [时间与延时](时间与定时/时间与延时.md)：`jiffies`、`timer_list`、`hrtimer`、`delayed_work`、`msleep`。
12. [等待队列](进程调度/等待队列.md)：阻塞等待和唤醒，阻塞读、`poll` 的基础。
13. [内核线程](进程调度/内核线程.md)：`kthread_run()`/`kthread_stop()` 和后台线程循环。
14. [进程管理](进程调度/进程管理.md)：进程状态（R/S/D/T/Z/X）含义，排查 D 状态卡死时用。

### 三、内存与硬件访问

15. [内核内存管理](内存管理/内核内存管理.md)：`kmalloc`/`kzalloc`/`vmalloc`/`kmem_cache`/页分配。
16. [DMA与寄存器访问](内存管理/DMA与寄存器访问.md)：`ioremap`、`readl`/`writel`、`dma_alloc_coherent`、`dma_map_single`。

### 四、按需查阅

- [内核模块与Kbuild](内核基础/内核模块与Kbuild.md)：模块参数、符号导出、Kbuild/Kconfig 编译细节。
- [内核错误处理与资源管理](内核基础/内核错误处理与资源管理.md)：`ERR_PTR`、`goto` 回滚、`devm_*`、`dev_err_probe()`。
- [内核常用数据结构](内核数据结构/内核常用数据结构.md)：list_head、kfifo、rbtree、IDR/IDA。
- [内核日志与调试](调试/内核日志与调试.md)：`printk`/`dev_*`、dynamic debug、`WARN`/`dump_stack`。
- [procfs与debugfs](调试/procfs与debugfs.md)：procfs、seq_file、debugfs 调试接口。
- [GPIO](gpio.md)：gpiod consumer API、设备树 `*-gpios`、字符设备控制 GPIO 例程。
- [firmware](firmware.md)：`request_firmware()`/`request_firmware_nowait()` 固件加载。
- [驱动电源管理](电源管理/驱动电源管理.md)：系统 suspend/resume、runtime PM、唤醒源。
- 进阶调试：[ftrace 内核跟踪](../ftrace内核跟踪.md)、[kmemleak 内存泄露](../kmemleak内存泄露.md)。

## 目录索引

| 目录 | 内容 |
| --- | --- |
| `内核基础/` | 内核模块与 Kbuild、错误处理与资源管理 |
| `设备模型/` | 设备模型、DEVICE_ATTR 与 sysfs 设备属性 |
| `设备树/` | 设备树 API |
| `字符设备/` | 字符设备基础、字符设备进阶（ioctl/poll/mmap） |
| `并发与同步/` | 锁、原子操作、completion、RCU、内存屏障 |
| `内存管理/` | 内核内存管理、DMA 与寄存器访问 |
| `时间与定时/` | 时间、延时、定时器、delayed_work |
| `中断/` | 中断、软中断、tasklet、工作队列 |
| `进程调度/` | 进程管理、等待队列、内核线程 |
| `电源管理/` | 驱动 suspend/resume 与 runtime PM |
| `调试/` | 内核日志与调试、procfs 与 debugfs |
| `内核数据结构/` | list_head、kfifo、rbtree、IDR/IDA |
