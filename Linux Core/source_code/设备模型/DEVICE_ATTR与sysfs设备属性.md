## 简介

`DEVICE_ATTR` 属于 Linux 驱动模型的设备属性接口，声明在 `<linux/device.h>` 中。它为 `struct device` 定义一个 sysfs 属性，注册后可以在设备目录下看到对应文件，例如 `/sys/devices/.../threshold`。

设备属性适合公开少量文本形式的设备状态或配置。一个文件通常只表达一个值，读取时内核调用 `show()`，写入时调用 `store()`。用户空间用普通文件操作（如 `cat`/`echo`）访问，不需要专门的 ioctl。

## 整体流程

```mermaid
graph TD
    A["定义私有数据并绑定到 struct device"] --> B["实现 show() 和 store()"]
    B --> C["DEVICE_ATTR_RW(threshold) 生成 dev_attr_threshold"]
    C --> D["probe() 中 device_create_file() 注册"]
    D --> E["/sys/devices/.../threshold 出现"]
    E --> F["cat 读取"]
    E --> G["echo 写入"]
    F --> H["threshold_show() 用 sysfs_emit() 输出"]
    G --> I["threshold_store() 解析 buf 更新状态，返回 count"]
```

## DEVICE_ATTR 宏

```
DEVICE_ATTR(name, mode, show, store);
```

- `name` 是 sysfs 文件名，宏会生成名为 `dev_attr_<name>` 的 `struct device_attribute`。
- `mode` 是访问权限，同时限制读写；实际权限还会受 umask/udev 规则影响。
- `show`、`store` 是读写回调，只提供一侧时另一个传 `NULL`。

常用的辅助宏：

| 宏 | 权限 | 需要的回调 |
| --- | --- | --- |
| `DEVICE_ATTR_RO(name)` | 0444 | `name_show()` |
| `DEVICE_ATTR_RW(name)` | 0644 | `name_show()` + `name_store()` |
| `DEVICE_ATTR_WO(name)` | 0200 | `name_store()` |
| `DEVICE_ATTR_ADMIN_RO(name)` | 0400 | `name_show()` |
| `DEVICE_ATTR_ADMIN_RW(name)` | 0600 | `name_show()` + `name_store()` |

回调函数原型：

```c
ssize_t (*show)(struct device *dev, struct device_attribute *attr, char *buf);
ssize_t (*store)(struct device *dev, struct device_attribute *attr,
                 const char *buf, size_t count);
```

- `show()`：用 `sysfs_emit()`（或 `sysfs_emit_at()`）格式化输出，返回写入的字节数（不含结尾 `\0`），出错返回负错误码。缓冲区大小为一个 PAGE_SIZE，不要用 `sprintf()` 拼接。
- `store()`：`buf` 是用户写入的文本，通常以 `\n` 结尾，用 `kstrtoint()`/`kstrtoul()` 解析数字，用 `sysfs_streq()` 比较字符串。完整处理成功返回 `count`，输入无效返回 `-EINVAL` 等负错误码。
- `show()`/`store()` 可能在不同 CPU 上并发执行，共享数据要用 `mutex` 等锁保护。`device_remove_file()` 会等待正在执行的属性回调结束后才返回。

## 基础例程

下面给设备添加一个可读写的 `threshold` 属性和一个只读的 `device_name` 属性，私有数据通过 `dev_get_drvdata()` 取回。

```c
#include <linux/device.h>
#include <linux/fs.h>
#include <linux/kstrtox.h>
#include <linux/mutex.h>
#include <linux/sysfs.h>

struct my_dev {
    struct mutex lock;
    int threshold;
};

static ssize_t threshold_show(struct device *dev,
                              struct device_attribute *attr, char *buf)
{
    struct my_dev *priv = dev_get_drvdata(dev);
    int val;

    mutex_lock(&priv->lock);
    val = priv->threshold;
    mutex_unlock(&priv->lock);

    return sysfs_emit(buf, "%d\n", val);
}

static ssize_t threshold_store(struct device *dev,
                               struct device_attribute *attr,
                               const char *buf, size_t count)
{
    struct my_dev *priv = dev_get_drvdata(dev);
    int val, ret;

    ret = kstrtoint(buf, 0, &val);
    if (ret)
        return ret;
    if (val < 0 || val > 1000)
        return -EINVAL;

    mutex_lock(&priv->lock);
    priv->threshold = val;
    mutex_unlock(&priv->lock);

    return count;
}

static DEVICE_ATTR_RW(threshold);

static ssize_t device_name_show(struct device *dev,
                                struct device_attribute *attr, char *buf)
{
    return sysfs_emit(buf, "%s\n", dev_name(dev));
}

static DEVICE_ATTR_RO(device_name);
```

### 注册和注销

在 `probe()` 初始化好设备状态后注册属性，注册失败要回滚已经注册的属性；在 `remove()` 中逆序注销：

```c
static int my_probe(struct device *dev)
{
    struct my_dev *priv;
    int ret;

    priv = devm_kzalloc(dev, sizeof(*priv), GFP_KERNEL);
    if (!priv)
        return -ENOMEM;

    mutex_init(&priv->lock);
    dev_set_drvdata(dev, priv);

    ret = device_create_file(dev, &dev_attr_threshold);
    if (ret)
        return ret;

    ret = device_create_file(dev, &dev_attr_device_name);
    if (ret)
        goto err_remove_threshold;

    return 0;

err_remove_threshold:
    device_remove_file(dev, &dev_attr_threshold);
    return ret;
}

static void my_remove(struct device *dev)
{
    device_remove_file(dev, &dev_attr_device_name);
    device_remove_file(dev, &dev_attr_threshold);
}
```

`my_probe()`/`my_remove()` 省略了具体总线驱动的 probe 外壳，核心是 `device_create_file()`/`device_remove_file()` 成对调用。

### 属性组

如果需要用户空间在收到设备加入事件时立即读取属性，属性要在 uevent 发出前就存在，应使用属性组：

```c
static struct attribute *my_dev_attrs[] = {
    &dev_attr_threshold.attr,
    &dev_attr_device_name.attr,
    NULL,
};

ATTRIBUTE_GROUPS(my_dev);
```

随后在注册设备前设置 `dev->groups = my_dev_groups`，或在设备注册后用 `device_add_groups(dev, my_dev_groups)` 添加、`device_remove_groups()` 删除。

## 用户空间读写

```bash
cat /sys/devices/.../device_name
cat /sys/devices/.../threshold
echo 100 > /sys/devices/.../threshold
```

`echo` 写 `threshold` 时 `store()` 收到 `"100\n"`，`kstrtoint()` 会跳过结尾换行，解析成功返回 `count`，写入生效。

## 注意事项

- 不要用已废弃的 `simple_strtol()`，统一用 `kstrtoint()`/`kstrtoul()` 等接口，解析失败时它们会返回负错误码。
- `sysfs_emit()` 需要内核 5.10+，旧内核用 `scnprintf(buf, PAGE_SIZE, ...)`，返回值语义相同。
- `DEVICE_ATTR_RW` 的 0644 权限只允许 root 写入，普通用户写入会被 VFS 拒绝，需要 udev 规则调整权限。
- `store()` 必须返回 `count`；返回 0 或小于 `count` 会让 `echo` 等写入操作看到不完整写入。
- 使用辅助宏时回调必须先于宏定义，函数名必须是 `<name>_show`/`<name>_store`。

## 参考

- [Linux 驱动模型的设备属性](https://docs.kernel.org/driver-api/driver-model/device.html)
- [Linux sysfs 属性读写](https://docs.kernel.org/filesystems/sysfs.html)
