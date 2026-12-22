# Yocto 升级/适配会话约束与复盘（通用版）

> 适用：TI Processor SDK / Yocto / oe-layersetup 项目的版本升级、新 SoC/新板适配、镜像与功能集成、发布维护。
> 角色：Yocto 会话负责 oe-layersetup、厂家层（`<VENDOR_LAYER>`）、镜像 recipe、bbappend、构建与发布集成。
> 说明：通用版；项目专用 commit、机器名、板级细节写项目自己的 `agents-rules/yocto.md`。客户 Word 文档规则不在本文件范围。

## 1. 角色与边界

### 1.1 负责范围

- `oe-layersetup`：配置文件、repo URL/branch/commit、层列表、sample、构建初始化。
- 厂家层（如 `<VENDOR_LAYER>`）：machine conf、镜像 recipe、packagegroup、厂家 recipe、bbappend/bbclass/inc。
- Yocto 构建：镜像、SDK/工具链、SBOM、downloads 归档、发布源码包整理。
- 构建记录：每次构建/验证写入项目 `00_my_docs/build-logs/`，含命令、环境、commit、产物、退出码、日志路径。

### 1.2 不负责 / 禁止越界

- 内核（含 DTS/DTBO/驱动）由 Linux/板端会话负责；Yocto 只读引用其 commit/产物，不改内核仓库。
- U-Boot（含 binman/defconfig/启动偏移/更新命令）由 Bootloader 会话负责；Yocto 只做 recipe 集成。
- 客户文档、项目规则文件由主会话/文档会话负责；Yocto 不直接改客户 docx。
- 旧版本项目目录只读参考，禁止修改。
- 不直接修改上游 layer（meta-ti、meta-arago、meta-tisdk、meta-qt6、meta-openembedded、meta-arm、meta-virtualization、oe-core 等）；定制统一放厂家层。
- 不同时操作多个项目/多个 Yocto 构建目录；共享服务器默认只读，写操作先确认。

## 2. 通用流程（升级 / 新 SoC / 功能集成）

1. **基线确认**：确认目标 SoC、TI SDK/Yocto 系列、内核/U-Boot 版本、GCC/glibc/Python 差异；老项目确认旧/新版本差异。
2. **oe-layersetup 基线**：从 TI 上游取目标版本 config，核对层列表、分支、commit、sample；新 SoC 先建立干净基线，不套用其他 SoC 配置。
3. **建分支**：为厂家仓库建版本分支（新分支从 TI 基线创建，不从旧版本创建）。
4. **厂家 config**：在 oe-layersetup 增加厂家 config，只把厂家层指向厂家仓库，其余层保持上游；pin 实际 commit，不用 `AUTOREV`。
5. **厂家层收敛**：只迁/建厂家自有内容；不整体复制旧版本的 meta-ti 复制层；不必要 fork 的层不 fork。
6. **配方适配**：内核/U-Boot 源码 URI、分支、SRCREV 放厂家层；machine conf、镜像/packagegroup/bbappend 适配目标 SoC/新系列。
7. **构建验证**：先构建一个基线镜像确认环境，再构建全部产品/烧录镜像，核对产物与 manifest。
8. **发布/板端验证**：配合 Linux/Bootloader 会话完成板端验证；整理工具链、SBOM、源码包、downloads 归档。
9. **收尾**：清理临时 HACK/本地 URI/本地覆盖，确认提交记录与 pin 一致，记录未验证项。

## 3. 硬约束

### 3.1 上游与厂家层

- 不改上游 layer；定制用 `<VENDOR_LAYER>` 的 bbappend / bbclass / inc。
- 不为了单个组件全局 `INHERIT` 或全局 feature 变量；先确认 bbclass 副作用。
- 不 fork 上游层，除非用户明确确认；旧版本曾 fork 的层优先改回上游 + bbappend。
- machine conf 的 DTS 名、UBOOT_MACHINE、KERNEL_DEVICETREE、FIT_CONF_DEFAULT_DTB、IMAGE_BOOT_FILES 必须与实际产物一致。

### 3.2 源码与版本 pin

- config 中每层 pin 到实际 commit；禁止 `AUTOREV`。
- 厂家源码（内核/U-Boot）在厂家层 recipe 中写 GitHub URI、分支、实际 SRCREV；本地 `git:///绝对路径` + `protocol=file` 仅临时验证，不提交。
- 开发期本地 `file://` 验证后，推送前改为远端 URL + 实际 SRCREV；`.bb` 本地路径不得进 commit。
- 推送顺序：先推厂家源码/层仓库，再推带新 pin 的 oe-layersetup。

### 3.3 构建环境

- `local.conf` 的代理、线程数、镜像源等本地改动只追加到文件末尾的覆盖块（如 `# <VENDOR> local overrides`），不写进项目文档、不提交。
- 不删除 `DL_DIR` / `SSTATE_DIR`；`bitbake -c cleanall`、删 downloads/sstate 前必须确认。
- 构建前确认没有其他项目 Yocto 构建同时跑；监控 `free`/`df`；并发数按机器资源设置，避免 OOM。
- 不把 `RuntimeWatchdogSec`、测试用服务、测试用 `local.conf` 写进发布镜像。
- 编译/构建长任务用可跟踪后台任务并重定向日志；不运行 bitbake 作为 root；不混用不同 SoC 工具链。

### 3.4 Git 与边界

- 仓库级身份按项目约定；禁止 agent 署名/Contributors；未经用户确认不 commit/push/tag/PR；push 前 `--dry-run`；不 force push、不改写已推送历史。
- Yocto 不改内核/U-Boot 仓库；kernel/U-Boot commit、启动偏移、更新命令由对应会话确认。
- 跨会话只传摘要和路径；详细结果写构建记录。
- 不修改其他项目/其他会话的构建目录和产物。

## 4. 常见坑（Yocto 侧）

### 4.1 版本与 sstate

- **镜像版本回退 QA**（`version-going-backwards`、版本串出现 `_xxx_0.2_xxx_0.1`）：临时 PR override 或旧 pkgdata/sstate 残留导致。处理：删除临时 PR override；清理对应 machine 旧 pkgdata；恢复默认版本策略；不要用 PR override 掩盖。
- **清理旧 pkgdata 后 license 阶段 `FileNotFoundError`**：删掉了 `pkgdata/<machine>/runtime-reverse/<pkg>` 符号链接。处理：`bitbake -c packagedata -f <pkg>` 重新生成，再构建。
- **只强跑 `do_package` 仍打进旧文件**：`do_install` 从 sstate 恢复了旧结果；权限/内容不变。处理：`bitbake -c clean <recipe>` 后重新构建，检查 IPK 内容与权限。

### 4.2 recipe 与文件

- `FILES` 不要包含整个 `/etc/` 等大目录；只列具体路径，避免包范围膨胀和覆盖系统默认文件。
- 系统默认配置不要删除或覆盖，除非明确替换。
- 配置文件 644、脚本 755；测试脚本和配置分开评审。
- recipe 目录内文件放 `recipes-<...>/<recipe>/<PN>/` 子目录，或显式 `FILESEXTRAPATHS`；否则 BitBake 找不到文件校验和。
- 新增/修改 test/tool recipe 后，清理旧 work/sstate 再验证包内容。

### 4.3 构建资源

- 多个项目 Yocto 同时构建会 OOM（`cc1plus` 被杀、系统卡死）；构建前检查其他 bitbake 进程、内存、磁盘。
- 构建脚本设置内存/磁盘阈值保护；并发数按资源调整；不要用后台轮询。
- 大 downloads 打包前确认磁盘空间；避免“先落地完整 tar.gz 再 split”造成双倍空间。

### 4.4 镜像功能与测试

- 固件/驱动启动时序：新内核/RT 启动更快时，蓝牙/无线驱动可能在外设固件就绪前 probe；由 Linux 会话确认驱动/固件方案，Yocto 负责把服务、blacklist/init 脚本、firmware 正确进镜像。
- 关机/重启驱动崩溃：由 Linux 会话确认规避方式，Yocto 负责把对应 service/脚本打包；不要把测试用 watchdog/服务写进发布镜像。
- 5GHz AP 需要 `regulatory.db`：镜像应带 `wireless-regdb-static`；hostapd 80MHz 用 `ieee80211ac=1` + `vht_oper_chwidth=1` + `vht_oper_centr_freq_seg0_idx=<idx>`，不要用 `vht_capab=[HT80]`。
- 显示 clone HACK 默认关闭；启用必须同时改内核 bbappend 的 `SRC_URI` 和 `uEnv.txt` 的 `name_overlays`；测试后恢复。
- 测试镜像不要污染发布：临时 HACK、测试服务、测试 machine、测试 overlay 构建后必须恢复工作区。

### 4.5 发布与 SBOM

- 镜像 deploy 目录的 `*.rootfs.spdx.json` 只是镜像级单文件，不是完整 Yocto SBOM。
- 完整 SBOM 在 `build/.../deploy/spdx/<version>/<machine>/`；按用户要求保留指定 machine，目录/压缩包命名一致。
- 发布源码包（Distribution/Linux/Bootloader/downloads/toolchain）按用户确认的命名和结构整理；记录 commit、pin、MD5。
- 工具链：A53/普通 SDK 用目标镜像 `-c populate_sdk`；R5/多核工具链走 `mc:<variant>:meta-toolchain-*`，不要用错 machine 直接构建。
- `downloads` 大包按 4GiB 分包时保留完整包、分包和 `README`（分包数、MD5、合并命令、合并后 MD5）。

## 5. 验证清单

- [ ] `oe-layersetup` config 能被 `oe-layertool-setup.sh -f` 正常解析；`sources` 层数与 config 一致。
- [ ] 每层 commit 与 config pin 一致；没有 `AUTOREV`；厂家层 URL/pin 正确。
- [ ] 普通/RT/烧录镜像构建 `rc=0`；无新增 QA Issue；manifest 包含预期服务/包。
- [ ] 镜像内无临时 HACK、本地路径、测试服务、未确认 `local.conf` 设置。
- [ ] 发布资产（源码包、工具链、SBOM、downloads、镜像）齐全，命名/结构经用户确认。
- [ ] 构建记录写明命令、环境、commit、产物、退出码、日志路径。
- [ ] 未验证项保留“未验证”，未写成通过。

## 6. 交付模板

### 6.1 oe-layersetup 配置行模板

```text
bitbake,<BITBAKE_URI>,<BITBAKE_BRANCH>,<BITBAKE_COMMIT>
meta-tisdk,<TISDK_URI>,<SDK_BRANCH>,<TISDK_COMMIT>,layers=<...>
meta-arago,<ARAGO_URI>,<ARAGO_BRANCH>,<ARAGO_COMMIT>,layers=<...>
meta-ti,<META_TI_URI>,<META_TI_BRANCH>,<META_TI_COMMIT>,layers=<...>
<VENDOR_LAYER>,<VENDOR_LAYER_URI>,<VENDOR_BRANCH>,<VENDOR_COMMIT>,layers=<...>
oe-core,<OE_CORE_URI>,<OE_BRANCH>,<OE_CORE_COMMIT>,layers=meta
```

只把厂家层指向厂家仓库，其余层保持上游；commit 必须是实际值。

### 6.2 bbappend 模板

```bitbake
# 上游 layer 不改，定制统一放 <VENDOR_LAYER>
FILESEXTRAPATHS:prepend := "${THISDIR}/files:"
SRC_URI:append = " file://<patch>.patch"
```

### 6.3 local.conf 本地覆盖模板（只放本地、不提交）

```bitbake
# <VENDOR> local overrides（追加到 local.conf 末尾）
BB_NUMBER_THREADS = "<N>"
PARALLEL_MAKE = "-j<N>"
# 本地代理/镜像源/测试覆盖写这里，不写入项目文档
```

### 6.4 构建记录最小字段

```text
日期 / 操作人 / 仓库分支与 commit / MACHINE / 镜像 recipe /
命令（逐字）/ 退出码 / 日志路径 / 产物与 SHA256 /
失败与重试 / 未验证项
```

## 7. 参考

- 通用规则：`AGENTS.md`
- Linux 内核/板端：`linux.md`
- Bootloader：`bootloader.md`
- 项目构建记录：`00_my_docs/build-logs/`
