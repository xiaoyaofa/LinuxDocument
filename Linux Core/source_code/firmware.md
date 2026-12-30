## 固件子系统

`request_firmware()`：将固件以二进制文件形式存储于文件系统之中，在内核启动后再从用户空间将固件传递至内核空间，内核空间解析固件获得文件数据，最后加载至硬件设备。

固件文件默认放在 `/lib/firmware/` 下，传给接口的 `name` 是相对该目录的路径，例如 `"mytest"` 对应 `/lib/firmware/mytest`。同步接口是 `request_firmware()`，异步接口是 `request_firmware_nowait()`；内核在文件系统找不到固件时会走 userspace fallback，通过 uevent 通知用户空间，由用户空间经 sysfs 写入固件数据。

## 整体流程

```mermaid
graph TD
    A["驱动调用 request_firmware('mytest', dev)"] --> B["内核在 /lib/firmware/mytest 查找"]
    B -->|"找到"| C["返回 struct firmware，包含 data 和 size"]
    B -->|"找不到"| D["uevent 通知用户空间"]
    D --> E["用户空间写 /sys/class/firmware/.../loading 和 data"]
    E --> C
    C --> F["download_firmware() 把数据写入硬件"]
    F --> G["release_firmware() 释放固件内存"]
```

## struct firmware

```
struct firmware {
    size_t size;
    const u8 *data;

    /* firmware loader private fields */
    void *priv;
};
```

- `size`：固件长度。
- `data`：固件数据指针，由固件加载接口填充。
- `priv`：固件加载器内部使用，驱动不要访问。

## request_firmware

函数原型：

```
int request_firmware(const struct firmware **fw, const char *name,
                     struct device *device);
```

参数：

- `fw`：用于保存申请到的固件数据。
- `name`：固件名，相对 `/lib/firmware/` 的路径。
- `device`：申请固件的设备。

如果申请固件成功，函数返回 0；申请固件失败，返回一个负数值（如 `-EINVAL`、`-ENOENT`、`-EBUSY`）。

### 调用

调用 `request_firmware()` 时，内核先在 `/lib/firmware/` 下查找固件文件；需要走 userspace fallback 时，会在 `/sys/class/firmware` 下创建一个以设备名为目录名的目录，其中包含 3 个属性：

- `loading`：固件加载时被置 1，加载完毕被置 0，如果被置 -1 则终止固件加载。
- `data`：内核获取固件接口，当 `loading` 被置 1 时，用户空间通过该属性传递固件至内核空间。
- `device`：符号链接，链接至 `/sys/devices/` 下相关设备目录。

当 sysfs 接口创建完毕，uevent 会配合将固件通过 sysfs 节点写入内核。

`request_firmware_direct()` 与 `request_firmware()` 类似，但只从文件系统加载，不走 userspace fallback。

### 使用注意

`request_firmware()` 如果在 `probe()` 中使用，会一直阻塞至文件系统挂载或用户空间 fallback 超时才能拿到固件，所以一般需要在驱动中使用工作队列 `INIT_WORK()`，或改用异步接口 `request_firmware_nowait()`。

### 基础例程

```c
static int zl380tw_component_probe(struct snd_soc_component *snd)
{
    const struct firmware *fw_app;
    int ret;

    ret = request_firmware(&fw_app, "mytest", snd->dev);
    if (ret) {
        dev_err(snd->dev, "fail to request app firmware: %d\n", ret);
        return ret;
    }

    ret = download_firmware(snd->dev, fw_app);
    release_firmware(fw_app);

    if (ret)
        dev_err(snd->dev, "fail to download firmware: %d\n", ret);

    return ret;
}
```

## request_firmware_nowait

`request_firmware()` 以同步的方式申请固件；如果申请固件时所在上下文不能睡眠，或不想阻塞 `probe()`，就使用异步接口。它内部通过工作队列加载固件，加载完成后调用回调函数。

函数原型：

```
int request_firmware_nowait(
    struct module *module, bool uevent,
    const char *name, struct device *device, gfp_t gfp, void *context,
    void (*cont)(const struct firmware *fw, void *context));
```

参数：

- `module`：模块名，一般传 `THIS_MODULE`。
- `uevent`：是否允许 uevent/用户空间 fallback，一般传 `true`。
- `name`：固件名，相对 `/lib/firmware/` 的路径。
- `device`：需要申请固件的设备。
- `gfp`：内核内存分配标志位，一般为 `GFP_KERNEL`。
- `context`：用户自定义上下文数据，会原样传给回调。
- `cont`：加载完成后的回调函数。

回调在 workqueue 上下文执行，不能访问用户空间内存；申请成功时传入的 `fw` 非空，需要由回调调用 `release_firmware()` 释放；失败时 `fw` 为 `NULL`。

### 基础例程

```c
static void update_request_fw_callback(const struct firmware *fw, void *context)
{
    struct device *dev = context;
    int ret;

    if (!fw)
        return;

    /* 下载固件至硬件设备 */
    ret = download_firmware(dev, fw);
    if (ret)
        dev_err(dev, "fail to download firmware: %d\n", ret);

    /* 释放 firmware 结构体 */
    release_firmware(fw);
}

static ssize_t download_firmware_store(struct device *dev,
                                       struct device_attribute *attr,
                                       const char *buf, size_t count)
{
    int ret;

    ret = request_firmware_nowait(THIS_MODULE, true, "mytest", dev,
                                  GFP_KERNEL, dev,
                                  update_request_fw_callback);
    if (ret)
        return ret;

    return count;
}
```

## download_firmware

`request_firmware()` 用于申请固件数据，将固件下载到对应设备需要驱动自己实现。以 i2c 设备来举例，自定义下载函数：

```c
static int download_firmware(struct device *dev, const struct firmware *fw)
{
    /* 按实际总线实现，例如 I2C 设备可用 i2c_master_send() 发送 fw->data */
    return 0;
}
```

然后在 `request_firmware()` 成功之后调用 `download_firmware()`，参数为设备指针和申请到的固件。

## release_firmware

固件加载成功并下载完成后，需要释放固件内存：

```
void release_firmware(const struct firmware *fw);
```

只在申请成功时释放，传入 `request_firmware()` 得到的非空指针。同步接口在调用者中释放，`request_firmware_nowait()` 在回调中释放。

## 注意事项

- `name` 不要带 `/lib/firmware/` 前缀，传 `"mytest"` 而不是 `"/lib/firmware/mytest"`。
- 每次 `request_firmware()` 成功都要对应一次 `release_firmware()`，申请失败时不要释放。
- 固件文件要提前放到 rootfs 的 `/lib/firmware/` 下，或通过 `CONFIG_EXTRA_FIRMWARE` 编译进内核，否则只能依赖 userspace fallback。
- 在 `probe()` 中同步申请固件可能拖慢启动，优先用 `request_firmware_nowait()` 或工作队列。

## 参考

- [Linux firmware request API](https://docs.kernel.org/driver-api/firmware/request_firmware.html)
- [Firmware fallback 机制](https://docs.kernel.org/driver-api/firmware/fallback.html)
- [Firmware 使用注意事项](https://docs.kernel.org/driver-api/firmware/firmware-usage-guidelines.html)
