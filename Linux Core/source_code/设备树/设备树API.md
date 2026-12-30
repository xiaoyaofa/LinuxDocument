## 简介

设备树（Device Tree）用树形结构描述板级硬件：CPU、内存、总线、外设地址、中断、时钟、GPIO 等。驱动不直接写死硬件资源，而是在 `probe()` 中通过设备树 API 从对应节点读取 `compatible`、`reg`、`interrupts`、`clocks`、`*-gpios` 等属性。

DTS 源文件由 `dtc` 编译成 DTB，由 bootloader 传给内核；内核解析后为节点创建 `struct device`（如 platform device），驱动通过 `of_match_table` 匹配 `compatible`。运行时可在 `/proc/device-tree/` 或 `/sys/firmware/devicetree/base/` 查看实际生效的设备树。

## 整体流程

```mermaid
graph TD
    A["DTS 源文件描述硬件节点"] --> B["dtc 编译生成 DTB"]
    B --> C["bootloader 把 DTB 地址传给内核"]
    C --> D["内核解析设备树，创建 device 和 of_node"]
    D --> E["platform_driver 按 compatible 匹配"]
    E --> F["probe() 中用 of_* API 读取属性"]
    F --> G["注册驱动，申请 reg/irq/clk/gpio 资源"]
```

## 基础内容

### 设备树节点示例

```dts
my-demo@10000000 {
    compatible = "myir,my-demo";
    reg = <0x10000000 0x1000>;
    interrupts = <0 42 IRQ_TYPE_LEVEL_HIGH>;
    clocks = <&clkctrl 12>;
    clock-names = "core";
    xxx-gpios = <&gpio1 12 GPIO_ACTIVE_HIGH>;
    myir,threshold = <100>;
    status = "okay";
};
```

- `compatible`：驱动匹配字符串，格式通常是 `"厂商,型号"`，要和驱动的 `of_match_table` 一致。
- `reg`：寄存器地址和长度（父节点的 `#address-cells`/`#size-cells` 决定每项占几个 32 位）。
- `interrupts`：中断号和触发类型，具体编码由中断控制器规定。
- `clocks`/`clock-names`：时钟 phandle 和名字；`xxx-gpios`：GPIO phandle、引脚号、极性标志。
- `status`：`"okay"` 启用，`"disabled"` 禁用。
- `&label` 引用其他节点，展开为 phandle。

### 常用读取 API

| API | 用途 |
| --- | --- |
| `of_property_read_u32(np, name, &val)` | 读取一个 u32 属性 |
| `of_property_read_u64(np, name, &val)` | 读取一个 u64 属性 |
| `of_property_read_string(np, name, &str)` | 读取字符串属性 |
| `of_property_read_u32_array(np, name, arr, n)` | 读取 u32 数组 |
| `of_property_read_bool(np, name)` | 判断布尔属性是否存在 |
| `of_get_child_by_name(np, name)` | 按名字查找子节点，用完 `of_node_put()` |
| `of_parse_phandle(np, name, index)` | 解析 phandle 属性，用完 `of_node_put()` |
| `of_device_is_compatible(np, compat)` | 判断节点 compatible |

这些 `of_property_read_*()` 函数成功返回 0，属性不存在或格式错误返回负错误码（常见 `-EINVAL`）。

### 驱动侧常用资源接口

多数资源有设备模型封装，优先使用它们而不是直接解析原始属性：

| 需求 | 推荐接口 |
| --- | --- |
| 匹配设备 | `of_match_table` + `MODULE_DEVICE_TABLE(of, ...)` |
| 读取 `reg` | `platform_get_resource()`、`devm_platform_ioremap_resource()` |
| 读取中断 | `platform_get_irq()`、`platform_get_irq_optional()` |
| 获取时钟 | `devm_clk_get()` |
| 获取 GPIO | `gpiod_get()`、`devm_gpiod_get()` |
| 获取 DMA 通道 | `dma_request_chan()` |

### 节点引用计数

`of_find_node_by_name()`、`of_get_child_by_name()`、`of_parse_phandle()` 等返回的 `struct device_node *` 增加引用计数，用完必须 `of_node_put()`；`pdev->dev.of_node` 由设备模型持有，不需要额外释放。

### 编译和查看

```
dtc -I dts -O dtb -o board.dtb board.dts
dtc -I dtb -O dts -o board.dts board.dtb
```

反编译和调试方法见 [设备树反编译](../../设备树反编译.md)。运行时查看生效的设备树：

```
ls /proc/device-tree/
cat /proc/device-tree/my-demo@10000000/status
```

## 基础例程

```c
#include <linux/device.h>
#include <linux/module.h>
#include <linux/of.h>
#include <linux/platform_device.h>

struct my_dev {
    u32 threshold;
    struct resource *res;
};

static int my_probe(struct platform_device *pdev)
{
    struct device_node *np = pdev->dev.of_node;
    struct my_dev *priv;
    u32 threshold;
    int ret;

    priv = devm_kzalloc(&pdev->dev, sizeof(*priv), GFP_KERNEL);
    if (!priv)
        return -ENOMEM;

    ret = of_property_read_u32(np, "myir,threshold", &threshold);
    if (ret)
        return dev_err_probe(&pdev->dev, ret,
                             "missing myir,threshold property\n");
    priv->threshold = threshold;

    priv->res = platform_get_resource(pdev, IORESOURCE_MEM, 0);
    if (!priv->res)
        return -ENODEV;

    platform_set_drvdata(pdev, priv);
    dev_info(&pdev->dev, "threshold=%u, reg=%pR\n",
             priv->threshold, priv->res);
    return 0;
}

static int my_remove(struct platform_device *pdev)
{
    return 0;
}

static const struct of_device_id my_of_match[] = {
    { .compatible = "myir,my-demo" },
    { }
};
MODULE_DEVICE_TABLE(of, my_of_match);

static struct platform_driver my_driver = {
    .probe = my_probe,
    .remove = my_remove,
    .driver = {
        .name = "my-demo",
        .of_match_table = my_of_match,
    },
};
module_platform_driver(my_driver);
MODULE_LICENSE("GPL");
```

## 注意事项

- 属性名建议加厂商前缀（如 `myir,threshold`），避免和通用属性冲突；新增绑定要先查 `Documentation/devicetree/bindings/`。
- 不要假设设备树节点一定存在，也不要假设可选属性一定存在，读取返回值必须检查。
- 驱动里不要写死寄存器地址、中断号，统一从设备树获取，地址由 `reg` 属性给出。
- `of_find_*()`/`of_parse_phandle()` 返回的节点用完要 `of_node_put()`，否则引用计数泄漏。
- 优先用 `platform_get_irq()`、`devm_clk_get()` 等封装，它们同时兼容设备树和 ACPI，出错信息也更完整。
- 修改 DTS 后要重新编译 DTB 并确认板子实际使用的是新 DTB，可以在 `/proc/device-tree/` 下核对。

## 参考

- [Linux 设备树使用模型](https://docs.kernel.org/devicetree/usage-model.html)
- [Linux 设备树内核 API](https://docs.kernel.org/devicetree/kernel-api.html)
- [Linux 设备树绑定文档](https://docs.kernel.org/devicetree/bindings/)
