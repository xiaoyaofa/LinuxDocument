# Linux 内核/板端验证会话约束与复盘（通用版）

> 适用：TI Processor SDK Linux 项目的内核升级、新 SoC/新板适配、DTS/驱动移植、板端外设/RT/M4F 验证。
> 角色：Linux 内核/板端会话负责内核仓库、DTS/overlay、驱动、板端验证；具体板级细节写项目自己的 `agents-rules/<linux>.md`。
> 说明：通用版；客户 Word 文档规则不在本文件范围。

## 1. 角色与边界

### 1.1 负责范围

- 内核仓库：版本升级/移植、defconfig、DTS/DTB/DTBO、驱动、模块。
- 内核单独编译、上板启动、串口/SSH 调试、板端外设/性能/RT/M4F 验证。
- 向 Yocto/Bootloader/文档会话提供内核侧实测结论与修正。

### 1.2 不负责 / 禁止越界

- 不改 U-Boot 仓库（启动镜像、binman、启动偏移由 Bootloader 会话负责）。
- 不改 Yocto 仓库（meta 层、镜像 recipe、bbappend 由 Yocto 会话负责）。
- 不改项目通用规则/客户文档（主会话/文档会话负责）；旧版本项目只读参考。
- 不改上游 `arch/arm64/boot/dts/ti/` 等 SoC 上游副本；只改板级目录（如 `arch/arm64/boot/dts/<vendor>/`）。
- 不凭猜测改硬件引脚/极性；以原理图、pin list、DTS 和实测为准。

## 2. 工作流程

1. **基线确认**：内核版本、TI 基线分支/tag、defconfig、目标 DTS/DTB、交叉编译工具链、板卡/启动介质。
2. **建分支**：从 TI 基线创建厂家分支；不把旧版本内核仓库直接当新基线。
3. **DTS 迁移**：盘点旧版 DTS/overlay/defconfig；只迁厂家自有板级内容；补上旧版未提交的 DTS 修复。
4. **defconfig**：用 generic defconfig + `savedefconfig` 对比差异，逐项应用；不整文件覆盖。
5. **驱动适配**：按上游 API/绑定重放；先查上游是否已有修复/新接口。
6. **编译**：按 SDK 环境编译 Image/dtbs/modules；核对产物时间戳、版本串、DTB 是否包含目标板。
7. **上板**：串口/SSH 启动，核对 machine model、kernel version、DTS/overlay 生效、外设 probe。
8. **板端验证**：显示/音频/网络/存储/CAN/串口/电源/RT/M4F 等按项目清单逐项测试并记录。
9. **交接**：结论、未验证项、commit、编译命令、板端日志路径写构建记录；同步 Yocto/Bootloader/文档会话。

## 3. 硬约束

### 3.1 DTS / overlay

- DTS 只描述硬件，不写问题说明/调试备注。
- 改 DTS 前查 binding（`Documentation/devicetree/bindings/`）与 SoC dtsi；不发明未文档化属性。
- 改完编译 DTB，并用 `dtc -I dtb -O dts` 反编译确认；overlay 单独编译并验证 apply。
- 板级 DTS 与上游 SoC dtsi 分离；共享文件只做向后兼容纯新增；不改已有客户/其他板型。
- overlay 命名和接线以原理图/丝印/实测为准；发现丝印与实际不符时记录事实，不改硬件描述去迁就错误标注。
- 显示 clone/双路、HACK patch 默认不启用；测试启用后恢复，不默认打开。

### 3.2 defconfig / 驱动

- defconfig 用 generic defconfig + `savedefconfig` 对比，逐项确认新增/删除项。
- 驱动改动先读 probe/remove/PM/并发/错误路径；注意锁、引用计数、DMA、寄存器位；不只改 happy path。
- 涉及上游驱动（显示、UART、蓝牙、网络等）先查上游状态/版本修复；保留证据。
- 不用 `-Wno-` 掩盖新警告；保持内核编码风格，改后跑 `checkpatch.pl`。
- 内核 UAPI/ABI 变更要特别谨慎；不改无关板型。

### 3.3 编译与板端

- 编译前 `source` SDK/`environment-setup`；清理 SDK 注入的 `CFLAGS/CXXFLAGS/CPPFLAGS/LDFLAGS/KCFLAGS/PKG_CONFIG_*` 等，避免 host/target 混用；host 工具使用系统 `HOSTCC/HOSTLD/HOSTAR/HOSTCXX`。
- 确认产物是最新编译（时间戳/版本串）；`modules_install` 生成的 `build` 软链接指向源码绝对路径，拷板前删除。
- 不随意 `make clean` 或删除构建产物；板端写操作（dd/mkfs/分区/烧录）先确认+备份。
- 测试服务/看门狗/journald/重启脚本等测试改动测试后恢复；不写进发布镜像。
- 不运行会饿死 sshd 的压测；压测前确认看门狗/串口兜底。
- 串口 console 不用于业务；测试前确认 tty 映射和 getty 占用。

### 3.4 Git 与协作

- 仓库级身份按项目约定；禁止 agent 署名/Contributors；未经用户确认不 commit/push/tag/PR；push 前 `--dry-run`；不 force push、不改写已推送历史。
- 不改 U-Boot/Yocto/文档；跨仓库改动先协调。
- 构建记录写项目 `00_my_docs/build-logs/`；结论必须有实测证据。

## 4. 常见坑（Linux/板端）

### 4.1 显示 / 音频

- **HDMI 后上电停在低分辨率**：显示器未供电时 HPD 已高，connector 误判 connected，没有热插拔事件；Weston/桌面不自动换模式；connector mode list 可能缺 preferred 标志。规避：先开显示器再开板；重插/重启桌面；或固定 mode。不要默认把固定 mode 写进镜像。
- **丝印与实际接线不符**：连接器丝印可能标错（如把第二路 link 标成 LVDS0）；以原理图/实测为准，单 link 屏接错口可能不出图。overlay 命名与硬件 link 对应关系要记录。
- **双路 clone**：新内核 DRM/tidss 可能拒绝 clone（`-EOPNOTSUPP`）；需要 HACK patch + 对应 overlay 两处同时生效，默认关闭；clone 只暴露一个 DRM connector 属正常。
- **音频 codec 爆音/无声**：多路耳机/功放共用偏置或 mux 切换不当会 pop；首次播放/关机路径可能绕过 DAPM 时序；HDMI 音频需硬件音频 mux/跳线选到 HDMI bridge，并确认 I2S/MCLK 需求。音频 overlay 注意禁用不用的模拟 codec。
- **ELD/HDMI 音频**：bridge 驱动可能需读取/上报 ELD；无 UCM/profile 时桌面音频栈可能 fallback；双音频服务并发会抢单流。
- **`aplay` I/O error**：检查 DAPM mux 是否被调试留错、耳机插孔检测状态、codec 是否被其他服务占用。

### 4.2 WiFi / BT / 网络

- **固件时序**：新内核/RT 启动更快时，蓝牙/无线驱动可能在外设固件就绪前 probe，导致 `FW already running`、`Opcode ... failed`、hci DOWN。处理：blacklist 驱动 + systemd oneshot 等服务/固件就绪后再 `modprobe`/拉起；失败重试；`AutoEnable=false`；冷启动验证。
- **关机/重启驱动崩溃**：驱动 close 路径在原子上下文睡眠（如 serdev/uart runtime PM）会导致 `scheduling while atomic` + panic。不要用 `hciconfig down`/`bluetoothctl power off` 作为规避（走同一 close 路径，可能更糟）；可在 `bluetooth.service` 之前用 `ExecStop` 服务只 `modprobe -r <driver>`；不要用 `WantedBy=shutdown.target`。普通镜像与 RT 镜像分别压测。
- **RT 下驱动关闭**：PREEMPT_RT 上驱动在 RCU 读临界区睡眠会报 RCU WARNING；测试脚本不要用 `hciconfig down`，只停服务 + `modprobe -r`。
- **AP 转发不通**：默认 `rp_filter=2` 会丢从 AP 进、从其他接口出的包；需 `sysctl rp_filter=0` + FORWARD/NAT 规则；测试脚本的 clean 可能 `iptables -F` 清掉前序规则。
- **STA 起不来**：`wpa_supplicant` 前接口先 up；单射频 AP+STA 需确认 interface combinations，通常要求同 band/channel 或特定组合（如 2.4G AP + 5G STA）。
- **hostapd 80MHz**：用 `ieee80211ac=1` + `vht_oper_chwidth=1` + `vht_oper_centr_freq_seg0_idx=<idx>`；不要用 `vht_capab=[HT80]`。`country_code`/`ieee80211d` 依赖 `regulatory.db`，5GHz AP 镜像需 `wireless-regdb-static`。
- **AP 配置/脚本**：AP 与 AP+STA 配置分目录，不混用；改脚本后同步 Yocto 打包，确认文件权限。

### 4.3 RT / 延迟

- **journald 写 eMMC 导致延迟尖峰**：RT 根文件系统在 eMMC/SD 时，journald 持续写盘可造成 100us+ 停顿；可测试 `Storage=volatile`（不写盘）并停非必要服务；不要 stop journald 自身（socket 会 connection refused）。
- **RT 镜像裁剪**：RT 内核可能关闭 Docker 所需 cgroup/nftables 配置；RT 镜像通常不装 Docker/containerd；临时容器方案需另行确认。
- **低功耗**：RT 内核可能不支持 low power/suspend；`freeze + RTC` 唤醒与 `mem`/`disk` 分开验证；未实测不写支持。
- 基准测试记录命令/参数（cyclictest/stress-ng/时长/服务状态）；不同镜像/根盘介质不能直接对比。

### 4.4 CAN / 5G / RS485 / 串口

- **MCU 域外设在 A 核**：MCU 域中断可能未路由到 A53，`mcu_mcan*` 在 Linux 下只适合功能验证/轮询；不要当产品中断方案。Linux DT disabled 的 MCU 实例可能由 M4 使用，注意实例名与引脚复用不要混淆。
- **5G/USB QMI 驱动冲突**：上游 `qmi_wwan` 与厂家 `qmi_wwan_q` 可能共用 USB ID，上游先绑定但不支持 QMAP 导致 DHCP 失败；临时 modprobe 黑名单只作调试，不持久化到镜像；产品化需内核 ID 表处理。
- **SIM/热插拔**：多 SIM 槽可能只有 SIM1 必需；`QSIMDET=0` 时换卡需冷启动；SIM2 未插会 `+CPIN: NOT INSERTED`。
- **RS485**：确认 tty 映射与 getty 占用；镜像若把串口给业务，应关闭对应 getty；测试脚本参数与端口对应记录。
- **串口映射**：SoC UART 地址与 ttyS 编号不直观；console 不用于业务；测试前用 `dmesg`/DTS 确认。

### 4.5 M4F / remoteproc

- **`Boot failed: -22`**：非 IPC 的 MCU+ SDK 例程通常没有 `.resource_table`，Linux remoteproc 解析 resource table 返回 `-EINVAL`。正式做法：在固件 linker/section 中加入 `.resource_table`（16 字节空表或 SysConfig 生成表），`readelf -S` 验证；不要用 objcopy 注入空表作为发布方案。
- **不要随意启用 IPC 模块**：非 IPC 例程启用 SysConfig IPC 可能拉入 RPMsg 库，`.bss` 膨胀导致 M4 DRAM 溢出；只加 resource table 最小表。
- **非 IPC 固件无法 stop**：不响应 shutdown 通知，`echo stop` 超时/无法换固件，需重启板子；IPC 例程可正常 stop。
- **GPIO 冲突**：M4 例程要用的 LED/引脚若被 Linux gpio-leds 占用，需临时 overlay 禁用对应 LED 节点；不要长期依赖临时 overlay。
- **M4 固件/资源表**：默认 IPC RPMSG 固件与自定义例程分开记录；固件版本、输出日志、启动/停止行为写记录。

### 4.6 内核编译 / 上板

- **SDK 环境变量**：`source environment-setup` 后清理 `KCFLAGS`/`CFLAGS`/`PKG_CONFIG_*` 等；`KCFLAGS` 可能把 `--sysroot` 追加到内核编译；host 工具用系统工具。
- **`modules_install` 软链接**：`lib/modules/<ver>/build` 指向源码绝对路径，拷板前删除。
- **启动文件位置**：确认根文件系统 vs bootfs 分区；有些镜像 `/boot` 为空，Image/DTB/uEnv 在 bootfs 分区；不要按旧布局找文件。
- **test 服务/看门狗**：看门狗/持久 journal/重启循环脚本是测试手段，测试后恢复；看门狗可能掩盖 panic，需结合串口/journal。
- **BusyBox 工具差异**：BusyBox `dd` 可能不打印速率；测存储用 `time`、`conv=fsync`、真实 rootfs 路径（不是 tmpfs）。
- **板端时钟**：timesyncd 会跳时钟；看测试时长用 uptime/单调时间，不用 wall clock。

## 5. 验证清单

- [ ] 内核版本、defconfig、DTS/DTB、overlay 与目标板一致；编译无新增 warning。
- [ ] 启动日志 kernel version、machine model、DTB/overlay 生效；串口/SSH 可用。
- [ ] 显示/音频/网络/存储/CAN/5G/RS485/电源/RT/M4F 按清单逐项验证；未验证项标注。
- [ ] 驱动/固件时序冷启动、关机/重启路径验证；测试用 service/HACK 已恢复。
- [ ] 板端写操作有备份/确认；测试后无残留常驻改动。
- [ ] 构建/测试记录含命令、环境、commit、产物、退出码、日志路径。
- [ ] 未实际验证不写“已完成/已修复/测试通过”。

## 6. 参考

- 通用规则：`AGENTS.md`
- Yocto：`yocto.md`
- Bootloader：`bootloader.md`
- 项目构建记录：`00_my_docs/build-logs/`
