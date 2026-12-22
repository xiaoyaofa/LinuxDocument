# Bootloader（U-Boot）会话约束与复盘（通用版）

> 适用：TI Processor SDK / U-Boot 项目的版本升级、新 SoC/新板适配、binman/启动介质/更新调试。
> 角色：Bootloader（U-Boot）会话负责 U-Boot 仓库、defconfig、DTS/binman、启动介质与 U-Boot 更新；具体板级细节写项目自己的 `agents-rules/<uboot>.md`。
> 说明：通用版；客户 Word 文档规则不在本文件范围。

## 1. 角色与边界

### 1.1 负责范围

- U-Boot 仓库：版本升级/移植、board 目录、defconfig、A53/R5 DTS、binman、env。
- 启动介质：eMMC/SD 启动布局、U-Boot 单独更新命令与验证。
- 配合 Yocto（binman 依赖、bootfs 文件、镜像 recipe）和 Linux（内核 DTS/启动链）确认集成。

### 1.2 不负责 / 禁止越界

- 不改内核仓库（DTS 在 `arch/arm64/boot/dts/<vendor>/`，由 Linux 会话负责）。
- 不改 Yocto 仓库（recipe/bbappend/镜像由 Yocto 会话负责）。
- 不改项目通用规则/客户文档；旧版本项目只读参考。
- 不凭猜测写启动偏移、分区或更新命令；以板端实测/对端确认命令为准。

## 2. 工作流程

1. **基线确认**：TI U-Boot 分支/tag、目标 SoC、defconfig、DTS/binman、启动介质（eMMC/SD/其他）。
2. **建分支**：从 TI 基线创建厂家分支；不把旧版本 U-Boot 直接当新基线。
3. **迁移改动**：盘点旧版 board/DTS/defconfig/env/binman；逐项重放，删除旧版本残留。
4. **defconfig**：用 `make savedefconfig` 校正；A53/R5、eMMC/SD 配置保持同步。
5. **DTS/binman**：确认 DTS 目录布局与 `CONFIG_DEFAULT_DEVICE_TREE` 一致；先 R5 再 A53；确认 binman 依赖。
6. **编译**：生成 `tiboot3.bin` / `tispl.bin` / `u-boot.img`；核对版本串、大小、offset。
7. **上板**：串口启动日志、env、bootfs 路径、DTB/overlay 加载、外设（PMIC/触摸/I2C）初始化。
8. **更新验证**：需要单独更新 U-Boot 时先备份 boot0/boot 分区，按实测偏移写入并回读校验。
9. **交接**：commit、编译命令、偏移、验证结论、未验证项写构建记录；同步 Yocto/Linux/文档会话。

## 3. 硬约束

### 3.1 仓库与身份

- 只有 Bootloader 会话改 U-Boot 仓库；不从 Yocto/Linux 会话直接改。
- 仓库级身份按项目约定；禁止 agent 署名/Contributors；未经用户确认不 commit/push/tag/PR；push 前 `--dry-run`；不 force push、不改写已推送历史。
- 上游基线提交保留原作者/信息；`git am` 引入的上游补丁不重写。
- 不改其他项目/旧版本目录；不提交密钥/签名固件/私有二进制。

### 3.2 DTS / defconfig / binman

- DTS 布局必须匹配新版本配置：
  - 若 `CONFIG_OF_UPSTREAM=y`，A53 板级 DTS 放 `dts/upstream/src/arm64/<vendor>/`，`CONFIG_DEFAULT_DEVICE_TREE="<vendor>/<board>"` 必须与路径一致；
  - R5/binman DTS 通常仍在 `arch/arm/dts/`，并在对应 Makefile 登记；
  - 不要沿用旧版本残留的 `*-u-boot.dtsi`/节点，除非已确认新版本仍适用。
- 设备树名与内核/Yocto/machine conf 保持一致，不随意改名。
- A53/R5、eMMC/SD 多套 defconfig 保持同步；`SYS_MMCSD_RAW_MODE_U_BOOT_SECTOR` 等偏移变更必须同步 Yocto 烧录脚本和文档。
- 12.x/新版本用 binman：确认 `python3-pyelftools`、`python3-yaml`、`python3-jsonschema` 等宿主依赖；不再引入旧打包工具，除非版本仍要求。
- 先编 R5 再编 A53；`BL31`/`TEE`/`TI_DM`/`BINMAN_INDIRS` 等输入来自 Yocto deploy 或厂家 bootloader source，路径要确认。

### 3.3 启动介质与更新

- 不凭旧文档/旧记录写 eMMC/SD 偏移；以本版本板端实测和 Yocto 烧录脚本为准。
- 更新 boot 分区前：确认目标分区（eMMC boot0/boot1 还是 SD raw）、备份、确认 `force_ro`；写完 `sync` 并回读/`cmp` 校验。
- 不写未启用的 boot 分区；不假设 `boot1` 可用；SD 无 boot0 分区时按 raw 设备处理。
- 测试/更新脚本不要留下未恢复的 env、分区或 boot 配置改动。
- 不擅自改分区表/烧录；涉及块设备写操作先确认并备份。

### 3.4 跨仓库

- 不改内核/Yocto/文档；kernel DTS、启动偏移、U-Boot 更新命令由对应会话确认。
- 构建记录写项目 `00_my_docs/build-logs/`；未实测不写“已验证/已修复”。

## 4. 常见坑（Bootloader）

### 4.1 DTS 布局与启动

- **SD 启动 `rproc -ENODEV` / SPL 找不到 DTS**：新版本切换到 `CONFIG_OF_UPSTREAM=y` 后，A53 DTS 必须放 `dts/upstream/src/arm64/<vendor>/`，且 `CONFIG_DEFAULT_DEVICE_TREE` 与路径一致；R5/binman 仍在 `arch/arm/dts/` 并登记。旧版本 `*-u-boot.dtsi` 残留可能引用已不存在的节点，需按新版本重排。
- **不要额外加厂家 Makefile**：若 `scripts/Makefile.dts` 由 `CONFIG_DEFAULT_DEVICE_TREE` 生成 `dtb-y`，不要重复加 `vendor/Makefile`，否则可能冲突/找不到。
- **R5 SPL early malloc 耗尽**：板级设备比 EVM 多（mailbox/驱动）时，SPL early malloc 池可能不够；可增大 `CONFIG_SPL_SYS_MALLOC_F_LEN`（确认不是 `CONFIG_SPL_STACK_R_MALLOC_SIMPLE_LEN` 或 A53 的 `CONFIG_SYS_MALLOC_F_LEN`）。
- **DRAM 大小自动识别**：若 board 代码按 SoC ID 识别 DRAM，DTS memory 节点需保留 `auto-size` 标记；新板型/新 ID 要补 switch，不要写死内存大小。
- **bootdir 双斜杠 / bootfs 布局**：`bootdir=/` 可能拼出 `//dtb/...`；更常见真因是 bootfs 分区里没有 `dtb/<vendor>/`（Yocto `IMAGE_BOOT_FILES` 未按目录放）。先核对 bootfs 实际目录，再改 env。
- **uEnv 注释**：uEnv 变量值/行尾带 `# 注释` 可能被当成 overlay 文件名，导致 load 失败；uEnv 只写实际值。
- **boot_fit / FIT vs Image**：确认当前启动路径（bootm FIT 还是加载 Image/DTB）；uEnv overlay 与 `fdtfile` 路径要和 bootfs 一致。

### 4.2 外设初始化 / 冷启动

- **I2C 触摸/IO 扩展冷启动失败**：触摸控制器与 IO 扩展共用 I2C 时，冷启动可能互相占用/拉住总线；需在 board_late_init 中按顺序释放触摸复位、等待稳定，再访问 IO 扩展；不要用盲目地址扫描（失败探测会留下坏总线状态）。
- **I2C 地址固定**：确认外设固定地址后直接访问，不扫描；不要重复添加已废弃的 skip/reset 补丁。
- **PMIC 告警不是错误**：有 PMIC 但未启用 regulator child 时可能打印 `no child found`；如果 board 代码直接写 PMIC 寄存器且内核负责 regulator，不要为此往 U-Boot DTS 加 PMIC 节点/regulator 配置。
- **触摸/LVDS 相关**：确认复位 GPIO、pinctrl、延时与内核驱动 `RESET_DELAY_MS` 匹配；内核/显示侧问题交 Linux 会话确认。

### 4.3 binman / 编译

- binman 报 Python 模块缺失：安装宿主 `python3-pyelftools`、`python3-yaml`、`python3-jsonschema` 等；确认 `BL31`/`TEE`/`TI_DM`/`BINMAN_INDIRS` 路径。
- 先 R5 再 A53；`savedefconfig` 校正后再编译；核对 `tiboot3.bin`/`tispl.bin`/`u-boot.img` 版本串与大小。
- 历史补全/推送：浅克隆 push 可能被拒（`shallow update not allowed`）；先补全上游历史，再 fetch tag；push 前 dry-run；不要往归档仓库 push。

### 4.4 eMMC/SD 更新

- **写错偏移会刷坏板子**：eMMC boot0 布局（如 0 / 0x80000 / 0x280000）必须按本版本实测确认；旧记录/旧文档的偏移可能已作废。写前备份 boot0，写后回读/`cmp` 校验 + 版本串。
- 只写启用的 boot 分区；`force_ro` 写前解开、写完恢复；`dd` 用 `bs=512`、`conv=fsync`，写完 `sync`。
- 需要启用 boot 分区/设置 bootbus 时，确认当前 extcsd 状态，不重复执行；只在启动配置丢失时操作。
- SD 更新按 raw 设备同偏移，无 boot0/`force_ro`；确认块设备路径，避免写错盘。

## 5. 验证清单

- [ ] 编译通过，生成 `tiboot3.bin`/`tispl.bin`/`u-boot.img`，版本串/大小/offset 正确。
- [ ] A53/R5、eMMC/SD 各 defconfig 同步；`savedefconfig` 无意外差异。
- [ ] DTS 布局与 `CONFIG_DEFAULT_DEVICE_TREE` 一致；DTB/overlay 能加载。
- [ ] 串口启动日志正常；env/bootfs/rootfs 路径正确；PMIC/触摸/I2C 冷启动正常。
- [ ] 单独更新 U-Boot 前已备份，写后回读校验，偏移与 Yocto 脚本一致。
- [ ] 测试后 env/分区/启动配置恢复；构建记录完整；未验证项标注。
- [ ] 未实际验证不写“已完成/已修复/测试通过”。

## 6. 参考

- 通用规则：`AGENTS.md`
- Yocto：`yocto.md`
- Linux：`linux.md`
- 项目构建记录：`00_my_docs/build-logs/`
