## 简介

内核提供三种常见的文件系统接口给用户空间查看或控制驱动状态：

- **procfs**（`/proc`）：查看内核状态，如 `/proc/interrupts`、`/proc/meminfo`；驱动程序可以创建自己的条目。
- **sysfs**（`/sys`）：设备模型属性接口，使用 `DEVICE_ATTR` 等宏定义，见 [DEVICE_ATTR 与 sysfs 设备属性](../设备模型/DEVICE_ATTR与sysfs设备属性.md)。这是面向用户的产品接口，有稳定 ABI。
- **debugfs**（`/sys/kernel/debug`）：驱动调试接口，可以创建任意文件、直接读写变量，**没有稳定 ABI**，只在调试时使用。

本笔记主要记录 procfs 和 debugfs 的创建与使用；sysfs 属性见上面的链接。

## 整体流程

```mermaid
graph TD
    A["驱动初始化"] --> B["proc_create() 或 debugfs_create_dir()"]
    B --> C["注册 proc_ops / file_operations 或创建变量文件"]
    C --> D["用户空间 cat / echo 访问"]
    D --> E["回调函数输出或修改状态"]
    E --> F["模块退出时 remove_proc_entry() / debugfs_remove_recursive()"]
```

## 基础内容

### procfs

```c
#include <linux/proc_fs.h>
#include <linux/seq_file.h>

static int my_show(struct seq_file *m, void *v)
{
    seq_printf(m, "threshold=%d\n", my_threshold);
    return 0;
}

static int my_open(struct inode *inode, struct file *file)
{
    return single_open(file, my_show, NULL);
}

static const struct proc_ops my_proc_ops = {
    .proc_open = my_open,
    .proc_read = seq_read,
    .proc_lseek = seq_lseek,
    .proc_release = single_release,
};

proc_create("mydev", 0444, NULL, &my_proc_ops);
remove_proc_entry("mydev", NULL);
```

- `proc_create(name, mode, parent, ops)` 在 `/proc` 下创建文件，`parent` 为 `NULL` 表示根目录。
- 内核 5.6 起使用 `struct proc_ops`，旧内核使用 `struct file_operations`。
- 多行输出用 `seq_file`：`single_open()` 适合整个文件一次输出，`seq_start/seq_next/seq_stop/seq_show` 适合大文件分段输出。
- 读写普通变量可以直接实现 `proc_ops` 的 `.proc_read`/`.proc_write`，写入时用 `copy_from_user()` 解析。

### seq_file

```c
static int my_seq_show(struct seq_file *m, void *v)
{
    struct my_dev *priv = m->private;

    seq_printf(m, "threshold=%d\n", priv->threshold);
    return 0;
}

static int my_seq_open(struct inode *inode, struct file *file)
{
    return single_open(file, my_seq_show, PDE_DATA(inode));
}
```

- `single_open(file, show, data)` 的 `data` 会作为 `seq_file->private` 传给 show 回调。
- `seq_printf()`/`seq_puts()`/`seq_putc()` 按需扩容，不会像 `sprintf()` 那样溢出。
- `PDE_DATA(inode)` 取 `proc_create_data()` 传入的私有数据（旧内核为 `PDE_DATA`/`PDE(inode)->data`）。

### debugfs

```c
#include <linux/debugfs.h>

static struct dentry *my_dir;

my_dir = debugfs_create_dir("mydev", NULL);

debugfs_create_u32("threshold", 0644, my_dir, &my_threshold);
debugfs_create_bool("enabled", 0644, my_dir, &my_enabled);
debugfs_create_x32("reg", 0400, my_dir, &my_reg);
debugfs_create_file("stats", 0444, my_dir, priv, &my_stats_fops);

debugfs_remove_recursive(my_dir);
```

- `debugfs_create_dir()` 创建目录，`parent` 为 `NULL` 时在 `/sys/kernel/debug` 下。
- 常用变量文件接口：`debugfs_create_u8/u16/u32/u64()`、`debugfs_create_x8/x16/x32/x64()`、`debugfs_create_bool()`、`debugfs_create_str()` 等，直接用变量地址，不需要自己写回调。
- 需要自定义格式或复杂逻辑时，用 `debugfs_create_file(name, mode, parent, data, &fops)` 注册 `file_operations`。
- 调试前确认 debugfs 已挂载：`mount -t debugfs none /sys/kernel/debug`；很多系统默认挂载在 `/sys/kernel/debug`。
- 删除目录用 `debugfs_remove_recursive()`，会递归删除子项。

### procfs 和 debugfs 的选择

| 场景 | 使用接口 |
| --- | --- |
| 产品功能、稳定的用户接口 | sysfs 设备属性 |
| 系统级统计信息（中断、内存、模块） | procfs |
| 驱动临时调试、查看寄存器/状态 | debugfs |
| 大量文本数据、分段输出 | seq_file |

## 基础例程

```c
#include <linux/init.h>
#include <linux/kernel.h>
#include <linux/module.h>
#include <linux/proc_fs.h>
#include <linux/seq_file.h>

static int my_threshold = 100;

static int my_show(struct seq_file *m, void *v)
{
    seq_printf(m, "threshold=%d\n", my_threshold);
    return 0;
}

static int my_open(struct inode *inode, struct file *file)
{
    return single_open(file, my_show, NULL);
}

static const struct proc_ops my_proc_ops = {
    .proc_open = my_open,
    .proc_read = seq_read,
    .proc_lseek = seq_lseek,
    .proc_release = single_release,
};

static int __init my_init(void)
{
    if (!proc_create("mydev", 0444, NULL, &my_proc_ops))
        return -ENOMEM;
    return 0;
}

static void __exit my_exit(void)
{
    remove_proc_entry("mydev", NULL);
}

module_init(my_init);
module_exit(my_exit);
MODULE_LICENSE("GPL");
```

用户空间访问：

```
cat /proc/mydev
```

## 注意事项

- debugfs 仅用于调试，接口没有稳定 ABI，不要在产品驱动里依赖 debugfs 提供用户功能。
- procfs 条目在模块卸载前必须 `remove_proc_entry()`/`proc_remove()`，否则卸载后再访问会访问已卸载代码。
- debugfs 条目在模块退出前必须 `debugfs_remove_recursive()`，顺序要和创建相反或一次性递归删除。
- `proc_create()` 失败返回 `NULL`，要检查返回值；不同内核版本可能返回 `ERR_PTR`，以实际内核源码为准。
- `seq_file` 的 `show` 回调不能用 `sprintf()` 拼接超过一页的数据，统一使用 `seq_printf()`。
- 用户空间传入的指针要用 `copy_from_user()`，输出到用户空间用 `copy_to_user()` 或 `seq_file` 接口。
- 调试接口也要做权限控制，只读信息用 0444，涉及写硬件/寄存器的用 0200/0600。

## 参考

- [Linux procfs](https://docs.kernel.org/filesystems/proc.html)
- [Linux debugfs](https://docs.kernel.org/filesystems/debugfs.html)
- [Linux seq_file](https://docs.kernel.org/filesystems/seq_file.html)
