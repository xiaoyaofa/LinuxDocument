## 简介

Linux GPIO 子系统把引脚分为两类角色：GPIO controller（provider，如 SoC 的 gpiochip）负责管理一组引脚并实现底层读写；consumer（驱动或设备）通过 GPIO 子系统申请和操作某个引脚。

驱动里推荐使用 descriptor API（`gpiod_get()`、`gpiod_get_value()`、`gpiod_set_value()` 等），它根据设备树 `*-gpios` 属性直接找到引脚，不依赖全局 GPIO 编号。`gpio_request()`/`gpio_get_value()` 这类 legacy 整数编号 API 已不推荐在新代码中使用。

## 整体流程

```mermaid
graph TD
    A["设备树定义 xxx-gpios 属性指向 gpio1 12"] --> B["platform_driver 通过 of_match_table 匹配设备"]
    B --> C["probe() 调用 gpiod_get(dev, 'xxx', GPIOD_OUT_LOW)"]
    C --> D["register_chrdev + class_create + device_create"]
    D --> E["用户空间打开 /dev/myir_gpioctr0"]
    E --> F["read 调用 gpiod_get_value()"]
    E --> G["write 调用 gpiod_set_value()"]
    D --> H["remove() 逆序释放：device_destroy → class_destroy → unregister_chrdev → gpiod_put"]
```

## 设备树写法

```dts
myir_gpioctr {
    compatible = "myir,gpioctr";
    xxx-gpios = <&gpio1 12 GPIO_ACTIVE_HIGH>;
};
```

`gpiod_get(&pdev->dev, "xxx", GPIOD_OUT_LOW)` 的 `"xxx"` 对应属性名 `xxx-gpios` 去掉 `-gpios` 后缀；如果属性名就是 `gpios`，`con_id` 传 `NULL`。

请求标志决定初始方向：

- `GPIOD_ASIS`：不改变方向，后面用 `gpiod_direction_input()`/`gpiod_direction_output()` 设置。
- `GPIOD_IN`：配置为输入。
- `GPIOD_OUT_LOW`：配置为输出并输出低电平。
- `GPIOD_OUT_HIGH`：配置为输出并输出高电平。

引脚在设备树中标记 `GPIO_ACTIVE_LOW` 时，`gpiod_get_value()`/`gpiod_set_value()` 使用逻辑值（1 表示有效），物理电平由 GPIO 子系统换算。

## 常用 API

| API | 作用 |
| --- | --- |
| `gpiod_get(dev, con_id, flags)` | 获取 GPIO descriptor，返回 `ERR_PTR`，用 `IS_ERR()` 检查 |
| `devm_gpiod_get(dev, con_id, flags)` | 同上，设备销毁时自动释放，推荐新驱动使用 |
| `gpiod_get_value()` / `gpiod_get_value_cansleep()` | 读取逻辑电平，返回 0/1 或负错误码 |
| `gpiod_set_value()` / `gpiod_set_value_cansleep()` | 设置逻辑电平 |
| `gpiod_direction_input()` / `gpiod_direction_output()` | 动态切换方向 |
| `gpiod_to_irq()` | 获取引脚对应的中断号，用于 `request_irq()` |
| `gpiod_put()` | 释放 `gpiod_get()` 得到的 descriptor |

`gpiod_get()` 失败时返回 `ERR_PTR`，把 `PTR_ERR()` 原样返回即可；如果返回 `-EPROBE_DEFER`，说明 GPIO controller 还没就绪，内核会稍后重试 probe。可能睡眠的 GPIO controller（如 I2C 扩展芯片）要使用 `_cansleep` 版本，且不能在原子上下文调用。

## 基础例程

一个平台驱动，通过 `xxx-gpios` 获取引脚，注册 `/dev/myir_gpioctr0`，读返回当前电平，写 `0`/`1` 设置电平。

```c
#include <linux/fs.h>
#include <linux/gpio/consumer.h>
#include <linux/module.h>
#include <linux/of.h>
#include <linux/platform_device.h>
#include <linux/uaccess.h>

static int major;
static struct class *gpioctr_class;
static struct gpio_desc *gpioctr_gpio;

static int gpio_drv_open(struct inode *inode, struct file *file)
{
    return 0;
}

static ssize_t gpio_drv_read(struct file *file, char __user *buf,
                             size_t count, loff_t *ppos)
{
    char val[2];
    int level;

    if (*ppos != 0)
        return 0;

    level = gpiod_get_value(gpioctr_gpio);
    if (level < 0)
        return level;

    val[0] = level ? '1' : '0';
    val[1] = '\n';

    if (copy_to_user(buf, val, sizeof(val)))
        return -EFAULT;

    *ppos += sizeof(val);
    return sizeof(val);
}

static ssize_t gpio_drv_write(struct file *file, const char __user *buf,
                              size_t count, loff_t *ppos)
{
    char val;

    if (count < 1)
        return -EINVAL;

    if (copy_from_user(&val, buf, 1))
        return -EFAULT;

    if (val != '0' && val != '1')
        return -EINVAL;

    gpiod_set_value(gpioctr_gpio, val == '1');
    return count;
}

static int gpio_drv_close(struct inode *inode, struct file *file)
{
    return 0;
}

static const struct file_operations gpioctr_drv = {
    .owner = THIS_MODULE,
    .open = gpio_drv_open,
    .read = gpio_drv_read,
    .write = gpio_drv_write,
    .release = gpio_drv_close,
};

static int chip_demo_gpio_probe(struct platform_device *pdev)
{
    struct device *dev;
    int ret;

    gpioctr_gpio = gpiod_get(&pdev->dev, "xxx", GPIOD_OUT_LOW);
    if (IS_ERR(gpioctr_gpio)) {
        ret = PTR_ERR(gpioctr_gpio);
        dev_err(&pdev->dev, "failed to get gpio: %d\n", ret);
        return ret;
    }

    major = register_chrdev(0, "myir_gpioctr", &gpioctr_drv);
    if (major < 0) {
        ret = major;
        goto err_put_gpio;
    }

    gpioctr_class = class_create("myir_gpioctr");
    if (IS_ERR(gpioctr_class)) {
        ret = PTR_ERR(gpioctr_class);
        goto err_unregister_chrdev;
    }

    dev = device_create(gpioctr_class, NULL, MKDEV(major, 0), NULL,
                        "myir_gpioctr%d", 0);
    if (IS_ERR(dev)) {
        ret = PTR_ERR(dev);
        goto err_class_destroy;
    }

    return 0;

err_class_destroy:
    class_destroy(gpioctr_class);
err_unregister_chrdev:
    unregister_chrdev(major, "myir_gpioctr");
err_put_gpio:
    gpiod_put(gpioctr_gpio);
    return ret;
}

static int chip_demo_gpio_remove(struct platform_device *pdev)
{
    device_destroy(gpioctr_class, MKDEV(major, 0));
    class_destroy(gpioctr_class);
    unregister_chrdev(major, "myir_gpioctr");
    gpiod_put(gpioctr_gpio);
    return 0;
}

static const struct of_device_id myir_gpioctr[] = {
    { .compatible = "myir,gpioctr" },
    { }
};
MODULE_DEVICE_TABLE(of, myir_gpioctr);

static struct platform_driver chip_demo_gpio_driver = {
    .probe = chip_demo_gpio_probe,
    .remove = chip_demo_gpio_remove,
    .driver = {
        .name = "myir_gpioctr",
        .of_match_table = myir_gpioctr,
    },
};

module_platform_driver(chip_demo_gpio_driver);
MODULE_LICENSE("GPL");
```

`register_chrdev()` 是简化写法，一次完成设备号申请和 cdev 注册；需要多个设备或更细粒度控制时，使用 `alloc_chrdev_region()` + `cdev_add()`，流程见 [字符设备](字符设备/字符设备.md)。`class_create()` 在 6.4 起为单参数，旧内核为 `class_create(THIS_MODULE, name)`。

## 用户空间测试

```bash
cat /dev/myir_gpioctr0
echo 1 > /dev/myir_gpioctr0
echo 0 > /dev/myir_gpioctr0
```

## 注意事项

- `gpiod_get()` 的 `con_id` 必须与设备树属性 `<name>-gpios` 的 `<name>` 一致，否则报 `-ENOENT`。
- `gpiod_get()` 返回 `-EPROBE_DEFER` 时不要转换成别的错误码，原样返回让内核重试 probe。
- 使用 `GPIO_ACTIVE_LOW` 时只用逻辑值，不要自己按物理电平取反。
- 不要混用 legacy 的 `gpio_get_value()` 和 descriptor API。
- 用 `devm_gpiod_get()` 获取的引脚由设备资源自动释放，不要再调用 `gpiod_put()`；用 `gpiod_get()` 获取的必须在 `remove()` 和所有错误路径中 `gpiod_put()`。

## 参考

- [Linux GPIO consumer 接口](https://docs.kernel.org/driver-api/gpio/consumer.html)
- [Linux GPIO driver 接口](https://docs.kernel.org/driver-api/gpio/driver.html)
- [Linux legacy GPIO 接口](https://docs.kernel.org/driver-api/gpio/legacy.html)
