## 简介

驱动访问外设有两种方式：

- **寄存器访问（MMIO）**：设备寄存器的物理地址通过设备树 `reg` 属性给出，驱动先用 `ioremap()` 映射成内核虚拟地址，再用 `readl()`/`writel()` 等访问。
- **DMA**：设备直接读写系统内存，不需要 CPU 搬运。驱动需要把内存映射成设备能识别的 DMA 地址，分为一致性 DMA（`dma_alloc_coherent()`）和流式 DMA（`dma_map_single()`/`dma_map_sg()`）。

## 整体流程

```mermaid
graph TD
    A["设备树 reg 属性给出寄存器地址"] --> B["devm_platform_ioremap_resource() 映射"]
    B --> C["readl / writel 访问寄存器"]
    C --> D["申请 DMA 缓冲区"]
    D --> E{"缓冲区用法"}
    E -->|"长期共享，缓存一致"| F["dma_alloc_coherent()"]
    E -->|"临时映射 kmalloc 缓冲"| G["dma_map_single()"]
    F --> H["把 dma_handle 写入设备寄存器启动 DMA"]
    G --> H
    H --> I["传输完成：dma_unmap_single / dma_free_coherent"]
```

## 基础内容

### 寄存器映射和访问

```c
#include <linux/io.h>

priv->base = devm_platform_ioremap_resource(pdev, 0);
if (IS_ERR(priv->base))
    return PTR_ERR(priv->base);

val = readl(priv->base + 0x04);
writel(0x1, priv->base + 0x00);
```

- `devm_platform_ioremap_resource(pdev, index)` 从设备树 `reg` 取第 `index` 个地址区域并映射，失败返回 `ERR_PTR`。
- 寄存器指针类型是 `void __iomem *`，不能直接解引用，也不要强转成普通指针。
- 常用访问函数：`readl()`/`writel()`（32 位）、`readw()`/`writew()`（16 位）、`readb()`/`writeb()`（8 位）、`readq()`/`writeq()`（64 位）；也可用 `ioread32()`/`iowrite32()` 等带前缀的版本。
- `readl()`/`writel()` 按小端序访问；访问顺序由 API 内部的屏障保证。
- 较大的寄存器区域用 `ioremap()` 后手动 `iounmap()`，或 `devm_ioremap()` 自动释放。

### 一致性 DMA

```c
#include <linux/dma-mapping.h>

priv->buf = dma_alloc_coherent(dev, size, &priv->buf_dma, GFP_KERNEL);
if (!priv->buf)
    return -ENOMEM;

/* 把 priv->buf_dma 写入设备 DMA 寄存器 */
/* CPU 可直接读写 priv->buf，设备通过 priv->buf_dma 访问同一块内存 */

dma_free_coherent(dev, size, priv->buf, priv->buf_dma);
```

`dma_alloc_coherent()` 分配的内存在 CPU 和设备之间保持一致（通常映射为 uncached 或 write-combine），适合长期共享的描述符环、缓冲区。CPU 可随时访问，不需要额外的 cache 同步。

### 流式 DMA

```c
dma_addr_t dma_addr;

dma_addr = dma_map_single(dev, buf, size, DMA_TO_DEVICE);
if (dma_mapping_error(dev, dma_addr))
    return -ENOMEM;

/* 设备使用 dma_addr 读取 buf */
/* 传输完成后解除映射 */
dma_unmap_single(dev, dma_addr, size, DMA_TO_DEVICE);
```

- 方向：`DMA_TO_DEVICE`（内存到设备）、`DMA_FROM_DEVICE`（设备到内存）、`DMA_BIDIRECTIONAL`（双向）。
- `dma_map_single()` 可能会建立映射或刷新 cache，返回 `dma_addr_t`；必须检查 `dma_mapping_error()`。
- CPU 访问已经 map 给设备的流式缓冲区前，用 `dma_sync_single_for_cpu()`；交还给设备前用 `dma_sync_single_for_device()`。
- 一次映射多块内存用 `dma_map_sg()`/`dma_unmap_sg()`，配合 `for_each_sg()` 遍历。
- 流式 DMA 的缓冲区不能是 `vmalloc()` 分配的内存。

### DMA 掩码

```c
ret = dma_set_mask_and_coherent(dev, DMA_BIT_MASK(64));
if (ret)
    return ret;
```

设备只能寻址 32 位地址时使用 `DMA_BIT_MASK(32)`；设备支持 64 位时设置 `DMA_BIT_MASK(64)`。设备树里也可以用 `dma-ranges` 描述地址转换。

## 基础例程

```c
#include <linux/device.h>
#include <linux/dma-mapping.h>
#include <linux/io.h>
#include <linux/module.h>
#include <linux/platform_device.h>

#define MY_BUF_SIZE PAGE_SIZE

struct my_dev {
    void __iomem *base;
    void *buf;
    dma_addr_t buf_dma;
    size_t buf_size;
};

static int my_probe(struct platform_device *pdev)
{
    struct my_dev *priv;

    priv = devm_kzalloc(&pdev->dev, sizeof(*priv), GFP_KERNEL);
    if (!priv)
        return -ENOMEM;

    priv->base = devm_platform_ioremap_resource(pdev, 0);
    if (IS_ERR(priv->base))
        return PTR_ERR(priv->base);

    priv->buf_size = MY_BUF_SIZE;
    priv->buf = dma_alloc_coherent(&pdev->dev, priv->buf_size,
                                   &priv->buf_dma, GFP_KERNEL);
    if (!priv->buf)
        return -ENOMEM;

    platform_set_drvdata(pdev, priv);

    /* 写寄存器，把 DMA 地址告诉设备 */
    writel(0x1, priv->base + 0x00);
    writel((u32)priv->buf_dma, priv->base + 0x04);

    dev_info(&pdev->dev, "reg=%#x, dma=%pad\n",
             readl(priv->base + 0x00), &priv->buf_dma);
    return 0;
}

static int my_remove(struct platform_device *pdev)
{
    struct my_dev *priv = platform_get_drvdata(pdev);

    dma_free_coherent(&pdev->dev, priv->buf_size, priv->buf, priv->buf_dma);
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

- `void __iomem *` 指针不能直接解引用，必须用 `readl()`/`writel()` 等访问函数。
- `devm_platform_ioremap_resource()` 映射的寄存器区域不需要手动 `iounmap()`，普通 `ioremap()` 需要配对 `iounmap()`。
- `dma_alloc_coherent()` 分配的内存必须在 `remove()` 中 `dma_free_coherent()` 释放，没有 `devm_` 版本可用时不要漏掉。
- `dma_map_single()` 和 `dma_unmap_single()` 必须成对出现，map 期间 CPU 不要访问缓冲区（除非使用 `dma_sync_single_*()`）。
- 每次 `dma_map_single()` 后检查 `dma_mapping_error()`，不要直接使用返回的地址。
- DMA 缓冲区不能使用 `vmalloc()` 内存；DMA 地址不是 CPU 虚拟地址，不能直接解引用。
- 设备寻址能力有限时，要先 `dma_set_mask_and_coherent()` 设置掩码，失败则不能启用 DMA。

## 参考

- [Linux DMA API](https://docs.kernel.org/core-api/dma-api.html)
- [Linux DMA API 使用指南](https://docs.kernel.org/core-api/dma-api-howto.html)
- [Linux 设备 IO 访问](https://docs.kernel.org/driver-api/device-io.html)
