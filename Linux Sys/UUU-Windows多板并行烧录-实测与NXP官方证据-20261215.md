# UUU 在 Windows 上多板并行烧录：复测记录、源码依据与 NXP 官方证据

- 整理日期：2026-12-15（v2，修订 2026-12-08 初版结论）；2026-12-17 增补多板数量实测边界
- 适用工具：NXP `uuu`（Universal Update Utility，mfgtools）
- 复测平台：MYD-Y6ULX-Y2-256N256D（i.MX6UL）；uuu 1.2.39（MYIR UUU v1.1 包内）与 1.5.243（NXP 最新正式 release）
- 其它平台记录：MYD-LMX9X（i.MX93，单板，见 §6.3）
- 适用性：Windows 主机；Linux 主机不受本文所述问题影响

---

## 修订说明（相对 2026-12-08 初版）

| # | 初版说法 | v2 修订 | 依据 |
|---|---|---|---|
| 1 | 「官方 `-d` + 多 `-m` 是串行流水，并非真正并行」 | **错误。** 单进程 `-d` 时每块板各起一个独立线程，是真并发 | 源码：`usbhotplug.cpp: usb_add()` + `cmd.cpp: uuu_wait_uuu_finish()` |
| 2 | 「Windows 不能一拖多，只能串行或多机分摊」 | **改为**：Windows 单进程 `-d` 可一拖多，实测总体成功；但并发期间会偶发 USB 报错、随后自动恢复重烧，属「并发 + 瞬时错误自愈重烧」 | 2026-12-15 MYD-Y6ULX 实测（§1） |
| 3 | 未提及启动顺序 | **新增**：先启动 uuu 再插板存在 Windows 枚举/打开设备竞争，可能卡住或退出；推荐先插板进下载模式、枚举完成后再启动 | 1.5.243 源码 `open_libusb()` / `compare_list()`（§2.3）、实测现象（§3.3） |
| 4 | 未涉及新版本 | **新增**：1.5.243（2025-12-16 正式 release）可用，兼容旧 `.auto`；选项更全 | §3 |
| 5 | 多开 `uuu.exe` 各带一个 `-m` 不可靠 | **保留**，未推翻 | NXP 社区 + issue #194 / #392 |
| 6 | 不加 `-d` 时烧完一块进程就退出 | **保留**，并补上源码解释 | `notify_done` / `exit` 逻辑 |
| 7 | （未涉及并发板数上限） | **增补（2026-12-17）**：实测 4 台可以；接 5 台时有可能卡死且无法恢复。怀疑 USB Hub 供电不足（待验证） | 用户实测反馈 |

初版存档（2026-12-08，380 行）已从会话记录恢复：`D:\WorkBuddy_data\2026-10-20-15-29-10\_recover\old_doc.md`。

---

## 0. 结论摘要（v2）

| # | 结论 | 证据强度 |
|---|---|---|
| 1 | **Windows 下单进程 `uuu -d` 支持一拖多**：多块板同时接上可同时烧录，MYD-Y6ULX 实测总体成功 | A（实测） |
| 2 | 并发期间**会偶发 USB 报错**（进度卡在某格，如 `2:12  5/24`），随后**自动恢复并重新烧录**，最终完成。不是「无错并行」 | B（实测观察，待批量统计） |
| 3 | `-d` 模式下各板是**独立线程并发**，不是串行流水（推翻初版第 6 条） | A（源码） |
| 4 | **不加 `-d`** 时，任意一块烧完会触发主进程退出，其余板被中途打断（社区常见「只烧完第一块」的根源） | A（源码 + NXP 社区 2023 帖） |
| 5 | **多开多个 `uuu.exe` 各绑一个 `-m` 仍不可靠**，典型症状 `HID(W):LIBUSB_ERROR_IO` / `TIMEOUT` / `PIPE`，大文件阶段最易暴露 | B（NXP 社区 + GitHub issue 多方复现） |
| 6 | **启动顺序有坑**：先起 uuu 再插板，Windows 枚举/驱动绑定慢时可能第一次 `open` 失败并退出；同设备挂着不会自动重试，需拔插或重跑。推荐先插板枚举完再启动 uuu | A（源码）+ B（实测现象） |
| 7 | 新版 **uuu 1.5.243** 可用，旧 `.auto`（`uuu_version 1.2.39`）经 `-dry` 校验通过；新增 `-t/-T/-pp/-ms/-force-ctrl` 等选项 | A（`-dry` 实测） |
| 8 | 初版记录的 i.MX93 单板加签件 19% `LIBUSB_ERROR_PIPE` 是**加签固件 SDP 容器问题**（CST 3.1.0 无 AHAB/ELE 容器能力），**与多板并发无关** | A（3/3 复现 + 未签名件 100% 对比） |
| 9 | **并发板数存在上限**：实测 4 台可以；同时接 5 台时有可能卡死、无法恢复（不是「报错后自愈重烧」）。怀疑 USB Hub 供电不足，待验证 | C（用户实测反馈，原因待测） |

**一句话**：uuu 在 Windows 上**可以一拖多**（单进程 `-d`，每设备独立线程，实测能跑完），但会伴随**偶发 USB 报错 + 自动恢复重烧**，且存在**先起 uuu 后插板的枚举竞争**；产线可用，但要按「查重试次数、确认最终启动」的口径验收，而不是当作无错并行。

---

## 1. 2026-12-15 复测：MYD-Y6ULX + uuu 1.2.39（实测）

### 1.1 环境与文件

| 项 | 值 |
|---|---|
| 主机 | Windows 11（中文），cmd |
| 板卡 | MYD-Y6ULX-Y2-256N256D（i.MX6UL，NAND 256MB / DDR 256MB） |
| 工具目录 | `Z:\00_tmp\download\MYD-i.MX6ULX_UUU_v1.1\MYD-i.MX6ULX_UUU_v1.1\` |
| uuu 版本 | `libuuu_1.2.39-0-gdcc404f`（`uuu.exe`，929,792 字节，2019-01-02） |
| 烧录脚本 | `myd-y6ulx-y2-256n256d-core-base.auto`（首行 `uuu_version 1.2.39`） |
| 连接方式 | 多块板同时进 Serial Download 模式接 USB |

### 1.2 执行命令

```bat
@echo off
cd /d "%~dp0"
uuu.exe -d .\myd-y6ulx-y2-256n256d-core-base.auto
pause
```

脚本文件：同目录 `test_uuu_daemon.bat`。

### 1.3 现象

| 观察 | 结果 |
|---|---|
| 同时烧多块 | 可以，多块都在走流程（`-d` 守护模式，`wait for forever`） |
| 中途异常 | 会出现 USB 报错，进度停在 `2:12  5/24` 这类位置 |
| 之后 | **过一会自动恢复、重新烧录**，最终**总体烧录成功** |
| 退出方式 | `-d` 不会自行退出，烧完需手动 Ctrl+C / 关窗口 |

### 1.4 本次实测的边界

- 记录的是「能完成」，**未量化**重烧次数、总耗时、失败率；产线评估前需按 §7 记录 ≥5 轮。
- `.auto` 末尾若无回读校验，建议烧完断电重启、确认从 eMMC/NAND 正常启动，再判「成功」。
- `-d` 期间设备若因错误退出线程，需拔插该板或 Ctrl+C 重跑（见 §2.3）。
- **2026-12-17 补充**：板数增加不只是「变慢」——实测 4 台可以；同时接 5 台时有可能卡死且恢复不了（见 §1.5）。

### 1.5 并发板数上限的补充实测（2026-12-17）

| 同时板数 | 实测结果 | 说明 |
|---|---|---|
| 4 台 | 可以完成 | 正常烧录 |
| 5 台 | 有可能卡死且恢复不了 | 不是偶发 USB 报错后自动重烧，而是卡死后无法继续 |

- **当前怀疑**：USB Hub 供电不足（多块板同时取电 + 大文件传输阶段电流上升，可能造成端口掉电或设备异常；且 uuu 对挂在原位的设备不会重新接管）。
- **待验证**：换带独立外接电源的 Hub、或把板分散到主板后置口/不同 USB 控制器，测 Hub 端口供电电流与压降，观察 5 台是否稳定（见 §7 组 E）。

---

## 2. 源码依据（1.2.39 与 1.5.243 同结构）

### 2.1 每块设备一个线程：`libuuu/usbhotplug.cpp: usb_add()`

```cpp
ConfigItem *item = get_config()->find(desc.idVendor, desc.idProduct, desc.bcdDevice);
if (item)
{
    ...
    g_known_device_state = KnownDeviceToDo;
    libusb_ref_device(dev);
    std::thread(run_usb_cmds, item, dev, desc.bcdDevice).detach();
}
```

每枚举到一个匹配设备（VID/PID/bcdDevice + 过滤条件）就起一个 detached 线程执行命令脚本 → **同进程内多板并发**。

### 2.2 `-d` 与退出条件：`libuuu/cmd.cpp: uuu_wait_uuu_finish()`

```cpp
int notify_done(uuu_notify nt, void *p)
{
    if (nt.type == uuu_notify::NOTIFY_DONE)
        *(std::atomic<int> *) p = 1;
    if (nt.type == uuu_notify::NOTIFY_CMD_END && nt.status)
        *(std::atomic<int> *) p = 1;
    return 0;
}

int uuu_wait_uuu_finish(int deamon, int dry)
{
    std::atomic<int> exit;
    exit = 0;
    ...
    if (!deamon)
        uuu_register_notify_callback(notify_done, &exit);

    polling_usb(exit);
    ...
}
```

- **不带 `-d`**：注册 `notify_done` → 任意一块烧完（`NOTIFY_DONE`）或报错（`NOTIFY_CMD_END && status`）就置 `exit=1` → `polling_usb` 退出 → 主进程返回，其余板线程随进程结束被掐断。**这就是「只烧完第一块」的由来。**
- **带 `-d`**：不注册该回调 → `exit` 永远为 0 → 进程常驻（帮助：`Daemon mode, wait for forever`），每块板各自跑完。

### 2.3 启动顺序的坑：`open_libusb()` 与 `compare_list()`

```cpp
/* libuuu/usbhotplug.cpp */
static int open_libusb(libusb_device *dev, void **usb_device_handle)
{
    int retry = 10;
    while (retry) {
        retry--;
        /* work around windows open device failure 1/10
         * sometime HID device detect need some time, refresh list
         * to make sure HID driver installed. */
        if (libusb_open(dev, ...) < 0) {
            if ((ret != LIBUSB_ERROR_NOT_SUPPORTED && ret != LIBUSB_ERROR_ACCESS)
                || (retry == 0)) { ... return -1; }
            this_thread::sleep_for(200ms);
        } else return 0;
    }
    return -1;
}
```

- 注释明确写着 Windows 下 **HID 设备识别偶尔（约 1/10）需要时间**；打开失败只在 `NOT_SUPPORTED` / `ACCESS` 时重试 **10 次 × 200ms ≈ 2 秒**。
- `compare_list(old, nw)` 只在设备**相对上一轮快照新出现**时调用 `usb_add()`；如果线程因 open 失败/传输错误退出、而设备仍挂在原口没有重新枚举，**uuu 不会主动再接管**它。
- Windows 下 libusb 不支持热插拔事件，`usbhotplug.cpp` 注释：`Windows libusb don't support hotplug yet / Will polling devices list every 100ms`。

**建议顺序**：先把所有板拨到下载模式、接好 USB 并上电，等 2~3 秒让 Windows 完成枚举（可用 `uuu -lsusb` 确认能看到设备），再启动 `-d` 脚本；首轮 `old == nullptr` 会把所有已在线设备一并 `usb_add`。中途某块报错：单独拔插那块板，或 Ctrl+C 后重跑。

---

## 3. 2026-12-15 新版测试：uuu 1.5.243

### 3.1 获取与校验

| 项 | 值 |
|---|---|
| 来源 | https://github.com/nxp-imx/mfgtools/releases/download/uuu_1.5.243/uuu.exe（最新正式 release，2025-12-16；仓库另有 `master` 预发布 2026-09-25，未取） |
| 文件 | 同目录 `uuu_1.5.243.exe`，1,265,664 字节，SHA256 `f6b76a6246befabeadfebdc1cbfe58f35939596caf7b78717ceab599b0c85027` |
| 依赖 | 仅 KERNEL32 / ADVAPI32 / WINHTTP（单文件可运行，无需额外 DLL） |
| 版本输出 | `uuu (Universal Update Utility) for nxp imx chips -- libuuu_1.5.243-0-g230f1b1` |

### 3.2 与 1.2.39 的选项差异

| 选项 | 1.2.39 | 1.5.243 | 说明 |
|---|---|---|---|
| `-d` | ✓ | ✓ | Daemon mode，wait for forever |
| `-m <usbpath>` | ✓ | ✓ | 只监控指定 USB 路径 |
| `-v/-V` | ✓ | ✓ | 详细日志 |
| `-t <秒>` / `-T <秒>` | ✗ | ✓ | 等设备 / 等下一阶段设备超时 |
| `-pp <ms>` | ✗ | ✓ | USB 轮询周期（默认 100ms） |
| `-ms <serial前缀>` | ✗ | ✓ | 按序列号前缀过滤设备 |
| `-force-ctrl` | ✗ | ✓ | 强制 HID 走 control endpoint |
| `-dry` / `-bmap` / `-no-bmap` / `-dm` | ✗ | ✓ | 干跑、bmap、小内存控制 |

### 3.3 兼容性与实测

- 旧脚本 `myd-y6ulx-y2-256n256d-core-base.auto`（`uuu_version 1.2.39`）用新版 `-dry` 跑通，全部命令识别，退出码 0。
- 新版测试脚本：同目录 `test_uuu_daemon_15243.bat`（同 `-d` 命令，仅换 exe）；日志版 `test_uuu_15243_log.bat`（输出重定向到 `uuu_15243_log.txt`，并记录退出码）。
- 首次运行时出现卡住/退出，重新插拔后又能正常烧录。**最可能原因是 §2.3 的枚举/打开竞争**（先开 uuu 后插板 / HID 驱动绑定未完成，open 重试 2 秒仍失败且不会对同一设备二次接管）；不是 bat 或脚本问题（bat 只有 `cd` + 启动 + `pause`，不解析输出）。后续按 §2.3 的顺序复测。

---

## 4. NXP 官方与社区证据（初版保留，仍有效）

### 4.1 NXP 社区工程师回复（2023-09-15，hector_delgado）

> "Our Universal Update Utility tool is our main method for flashing images to boards. **UUU has muli-board support and the number of devices that can be flashed at once is limited by the number of ports in your host device** ... review section **"3.3 multi boards support"**."
>
> 来源：https://community.nxp.com/t5/i-MX-Processors/Production-Image-Programming-Methods-for-the-iMX6ULL/m-p/1727232

### 4.2 NXP 技术日资料（Session #AMF-SOL-T3810，2019-09）

```
# 所有板子型号相同
uuu -d flash.bin
# 板子型号不同 / 只监控指定端口
uuu -d -m 1:2 -m 2:3 flash.bin
```

- 来源：https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/tech-days/173/1/AMF-SOL-T3810.pdf
- 官方示例全部是**单进程 + `-d`**（可带多个 `-m`）；`-d` 是常驻监听。

### 4.3 i.MX93 双板帖（2026-07-23）

https://community.nxp.com/t5/i-MX-Processors/Parallel-Programming-System-for-i-MX93-Processors/m-p/2398387

用户用两个 `uu.exe -m ...` 进程并行，出现一块成功、一块 `HID(W)` 报错；NXP 工程师（JorgeCas）给出替代：`uuu -d -m 1:7 -m 1:10 <file>`，并让用 `uuu -lsusb` 核对端口。

### 4.4 GitHub issue #194（2020-06，uuu 1.3.102）

https://github.com/nxp-imx/mfgtools/issues/194

- 用户：单板正常，双板 `USB_ERROR_PIPE`（大文件/rootfs 阶段）、`USB_ERROR_TIMEOUT`、卡死；换 USB2.0 口问题依旧。
- 维护者 nxpfrankli：4 板 i.MX8MM 压测通过、修过 libusb，并建议「多开 uuu 实例 + `-m`」——用户本来就是这么做的且仍失败，issue 无定论。

### 4.5 GitHub issue #392（2023-09，uuu 1.5.21，Win10）

https://github.com/nxp-imx/mfgtools/issues/392

- 用户用多个 cmd 各 `-m` 并行：**同一时刻只有一个在真正传输**，其余报 `LIBUSB_ERROR_IO` / `TIMEOUT`；单板无问题。
- 用户称「Using option -d allows to serialize these procedures」，想并行省时间。维护者回复 "Strange, I use this ways every days."，无进一步结论。
- **v2 解读**：这是**多进程**场景的观察，不能推出「单进程 `-d` 也是串行」。1.2.39 / 1.5.243 源码（§2）显示单进程 `-d` 是每设备独立线程；2026-12-15 实测也确认单进程 `-d` 多板可并发完成（只是会瞬时报错重试）。

### 4.6 Windows 支持口碑

- 「IMX8QM uuu u-boot Failed」用户结论：`Using Ubuntu 18.04 solved the problem ... uuu does not support well Windows`（https://community.nxp.com/t5/i-MX-Processors/IMX8QM-uuu-u-boot-Failed/m-p/832875）
- 「IMX8 board recognized as SE blank 815」NXP 工程师对 `LIBUSB_ERROR_TIMEOUT` 的建议：Win10、Zadig 驱动、用 1.2.x 版 uuu、或换 Ubuntu（https://community.nxp.com/t5/i-MX-Processors/IMX8-board-recognized-as-SE-blank-815/m-p/1472639）

---

## 5. 机理分析（更新）

### 5.1 传输路径

| 平台 | uuu 访问设备的方式 | 并发表现 |
|---|---|---|
| Linux | libusb → usbfs（`/dev/bus/usb/BBB/DDD`） | 每进程/每线程独立 open，内核隔离好，多板稳定 |
| Windows | libusb → WinUSB / HID 驱动栈 | 同一驱动路径并发访问会排队、超时；枚举/绑定慢 |

日志中的 `HID(W)` / `HID(R)` 即 HID Write / Read：SDP 阶段数据走 HID 传输。

### 5.2 并发时为什么会「报错 → 又自己恢复重烧」

| 因素 | 作用 |
|---|---|
| HID/USB 驱动层并发竞争 | 多板同时传时某块超时/被 STALL，uuu 报 `LIBUSB_ERROR_IO` / `TIMEOUT` / `PIPE`，进度停住 |
| 设备复位/重枚举 | 失败后板子可能被主机或自身复位、重新进下载模式（新枚举事件）→ `compare_list` 视作新设备再次 `usb_add`，从头重烧 → 看起来「过一会自恢复重新烧录」 |
| USB 带宽分摊 | 两块并发传大文件（rootfs），每块都变慢，耗时约为单板 1.x 倍而非 0.5 倍 |
| open 重试窗口仅 2 秒 | 先起 uuu 后插板时，HID 驱动绑定慢会导致 open 失败；同一设备不重试，表现为卡住/退出 |

### 5.3 错误码对照（libusb）

| 错误码 | 数值 | 含义 | 多板场景典型来源 |
|---|---:|---|---|
| `LIBUSB_ERROR_IO` | -1 | 传输失败 / 设备端断开 | 设备复位、端点被关 |
| `LIBUSB_ERROR_ACCESS` | -3 | 权限/占用冲突 | 句柄被占、驱动未装好 |
| `LIBUSB_ERROR_NO_DEVICE` | -4 | 设备消失 | 板子复位重枚举，旧句柄失效 |
| `LIBUSB_ERROR_TIMEOUT` | -7 | 超时 | 驱动层排队、板端未响应 |
| `LIBUSB_ERROR_PIPE` | -9 | 端点 STALL | 控制传输被设备拒绝 |

**判读**：`IO`/`TIMEOUT`/`ACCESS` 偏主机侧竞争或枚举；`PIPE` 也可能是设备侧拒绝。

### 5.4 与单板 19% `PIPE` 案例的区别（i.MX93）

初版记录的 MYD-LMX9X（i.MX93）加签件 `SDPS: boot -f` 固定在 19% 报 `LIBUSB_ERROR_PIPE`，3/3 复现；同一线/口换未签名件 100% Okay（2.138 s）。根因是 **CST 3.1.0 不支持 AHAB 容器（i.MX93 需 CST 3.4.0 起）**，设备在固定位置主动断链；**与多板并发无关**，不要混为一谈。

---

## 6. 产线建议（v2）

### 6.1 方案 A：Windows 单进程 `-d`（已验证可完成，推荐小批量/低成本）

```
uuu.exe -d .\xxx.auto          # 或新版 uuu_1.5.243.exe -d ...
```

| 要点 | 说明 |
|---|---|
| 启动顺序 | 先让板全部进下载模式、接好、枚举完成，再启动 uuu |
| 结束后 | `-d` 常驻，Ctrl+C 退出 |
| 验收 | 不能只看进度条走完：断电重启确认能启动；记录重烧次数/耗时 |
| 缺点 | 并发期间可能瞬时报错重烧；大文件阶段耗时被摊薄；不是确定性 100% |

### 6.2 方案 B：主机换 Linux（并行最稳）

```bash
for p in 1:7 1:10 1:11 1:12; do
    ./uuu -m $p -b emmc_all image.wic &
done
wait
```

udev 规则（一次性）：

```bash
echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="1fc9", MODE="0666"' | \
    sudo tee /etc/udev/rules.d/99-uuu.rules
sudo udevadm control --reload-rules
```

### 6.3 方案 C：多台 PC 分摊 / 单板返修工位

- 多台 PC 分摊失败风险；返修单板不需要并发。
- **不建议**「多开 uuu.exe 各绑 `-m`」（issue #194 / #392 + NXP 社区均不可靠）。

### 6.4 参数与硬件 checklist

| 项 | 建议 |
|---|---|
| USB 口 | 优先主板后置口；前面板常经内部 hub |
| Hub | 必须带外部供电，不用无源 hub；注意供电余量：实测 4 台可，5 台可能卡死且不恢复，怀疑供电不足（2026-12-17） |
| 线缆 | ≤1 m、带屏蔽 |
| 超时 | 1.5.243 可用 `-t`/`-T` 放宽；1.2.39 无此选项 |
| 日志 | 每批保留 uuu 输出；必要时 `-V`（1.5.243）打印 libusb 错误 |
| 模式 | 同一批所有板同一模式（全 SDP 或全 fastboot） |
| 观察 | 1.5.243 新增 `-lsusb` 可在启动前确认枚举 |

---

## 7. 仍建议补测的数据（待执行）

用现有脚本（`test_uuu_daemon.bat` / `test_uuu_daemon_15243.bat`）补一组对照，每组成 ≥5 轮、两块板：

| 组 | 命令 / 条件 | 记录 |
|---|---|---|
| A 单板基线 | 单块 `-d` 同一 `.auto` | 耗时、成功与否 |
| B 1.2.39 双板 | `uuu.exe -d`，先插板枚举后再启动 | 两块结果、报错次数、重烧次数、总耗时 |
| C 1.5.243 双板 | `uuu_1.5.243.exe -d`，同上 | 同上；对比是否更少瞬时错误 |
| D（对照） | 先启动 uuu 再插板 | 记录是否复现卡住/退出 |
| E | 5 台场景 | 当前 Hub vs 带独立供电 Hub / 分散到主板后置口；记录 Hub 供电电流、压降 | 是否卡死、能否恢复 |

记录模板：

| 轮次 | 组 | 板A结果 | 板B结果 | 重烧次数 | 报错类型 | 总耗时 | 启动验证 |
|---|---|---|---|---|---|---|---|
| 1 | B | | | | | | |
| … | | | | | | | |

判据：
- B/C 组 5/5 最终成功、重烧次数稳定且可接受 → 可用于小批量产线，验收规则写「最终启动验证通过」。
- 重烧频繁或偶发不恢复 → 产线改用 Linux 主机或多台 PC。

---

## 8. 一句话总结（可直接用于内部说明）

> uuu 在 Windows 上支持多板烧录：单进程 `-d` 是每块板一个线程并发执行，实测 MYD-Y6ULX 双板可以烧完。但并发时会偶发 USB 报错、进度卡住，随后自动恢复并重新烧录，最终完成——属「并发 + 瞬时错误自愈重烧」，不是无错并行；另外 `-d` 必须配合「先插板枚举完成、再启动 uuu」，否则 Windows 枚举竞争会让它卡住或退出，需要拔插重试。
> 多开多个 uuu 进程各带 `-m` 仍不可靠（`LIBUSB_ERROR_IO` / `TIMEOUT`），要确定性并行产线仍推荐 Linux 主机。
> 并发数量有上限：实测 4 台可以；同时接 5 台时有可能卡死且无法恢复，当前怀疑 USB Hub 供电不足（待验证）——扩数量前需换独立供电 Hub 并分散 USB 控制器/端口。

---

## 9. 本轮相关文件

| 文件 | 说明 |
|---|---|
| `Z:\00_tmp\download\MYD-i.MX6ULX_UUU_v1.1\MYD-i.MX6ULX_UUU_v1.1\uuu_1.5.243.exe` | NXP 最新正式版 uuu（1,265,664 字节；SHA256 `f6b76a62…c85027`） |
| 同目录 `test_uuu_daemon.bat` | 旧版 1.2.39 `-d` 测试脚本 |
| 同目录 `test_uuu_daemon_15243.bat` | 新版 1.5.243 `-d` 测试脚本 |
| 同目录 `test_uuu_15243_log.bat` | 新版带日志输出脚本（写 `uuu_15243_log.txt`） |
| `D:\WorkBuddy_data\2026-10-20-15-29-10\_recover\old_doc.md` | 2026-12-08 初版原文存档 |

---

## 10. 参考链接汇总

| 类型 | 标题 | 链接 |
|---|---|---|
| 源码 | libuuu/usbhotplug.cpp（uuu_1.2.39） | https://github.com/nxp-imx/mfgtools/blob/uuu_1.2.39/libuuu/usbhotplug.cpp |
| 源码 | libuuu/cmd.cpp（uuu_1.2.39，`uuu_wait_uuu_finish`） | https://github.com/nxp-imx/mfgtools/blob/uuu_1.2.39/libuuu/cmd.cpp |
| 源码 | libuuu/usbhotplug.cpp（uuu_1.5.243） | https://github.com/nxp-imx/mfgtools/blob/uuu_1.5.243/libuuu/usbhotplug.cpp |
| Release | mfgtools uuu_1.5.243（2025-12-16） | https://github.com/nxp-imx/mfgtools/releases/tag/uuu_1.5.243 |
| GitHub | Issue #194 - libusb issues during multi-board flashing on Windows 10 | https://github.com/nxp-imx/mfgtools/issues/194 |
| GitHub | Issue #392 - Issue programing multiple devices at the same time | https://github.com/nxp-imx/mfgtools/issues/392 |
| NXP 社区 | Parallel Programming System for i.MX93 Processors | https://community.nxp.com/t5/i-MX-Processors/Parallel-Programming-System-for-i-MX93-Processors/m-p/2398387 |
| NXP 社区 | Production Image Programming Methods for the iMX6ULL | https://community.nxp.com/t5/i-MX-Processors/Production-Image-Programming-Methods-for-the-iMX6ULL/m-p/1727232 |
| NXP 社区 | IMX8QM uuu u-boot Failed | https://community.nxp.com/t5/i-MX-Processors/IMX8QM-uuu-u-boot-Failed/m-p/832875 |
| NXP 社区 | IMX8 board recognized as SE blank 815 | https://community.nxp.com/t5/i-MX-Processors/IMX8-board-recognized-as-SE-blank-815/m-p/1472639 |
| NXP 官方讲义 | Universal Update Utility Tool, Session #AMF-SOL-T3810 | https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/tech-days/173/1/AMF-SOL-T3810.pdf |

---

## 附：证据强度定义

| 等级 | 含义 |
|---|---|
| **A** | NXP 官方资料 / 源码，或本机可复现实测 |
| **B** | 维护者或用户的可复现实测描述，多方独立出现 |
| **C** | 单一用户报告，无他人复现 |
