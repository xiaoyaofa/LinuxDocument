# Yocto / Linux / Bootloader 适配 Agent 执行手册（通用版）

本项目规则的**唯一入口是本文件**，所有 Agent（Claude Code、Codex、Gemini、Cursor 等）统一以本文件为入口；`CLAUDE.md` 只是 Claude Code 的薄导入入口。

> 适用：TI Processor SDK / Yocto / U-Boot / Linux 项目，覆盖 **SDK 升级、新 SoC/新板适配、镜像与功能集成、发布维护**，不限于版本升级。
> 用法：复制整个目录到目标项目；按 `<...>` 占位符替换项目值；项目专用 commit/机器名/板级细节写到项目自己的规则文件。
> 说明：**不包含客户 Word 文档编写约束**（文档会话规则单独维护）。

## 1. 会话规则文件

| 文件 | 会话角色 | 负责范围 |
|---|---|---|
| `yocto.md` | Yocto 会话 | oe-layersetup、厂家层、镜像/recipe/bbappend、构建与发布集成 |
| `linux.md` | Linux 内核/板端会话 | 内核移植、DTS/overlay、驱动、板端外设/RT/M4F 验证 |
| `bootloader.md` | Bootloader（U-Boot）会话 | U-Boot 移植、defconfig、DTS/binman、启动介质与更新 |

目录名 `yocto-update-agents-rules` 沿用发起时的命名；内容覆盖 Yocto + Linux + Bootloader，不局限于 SDK 升级。

## 2. 适用场景

- TI SDK / Yocto 大版本升级（如 scarthgap → wrynose）；
- 新 SoC、新板型首次适配（BSP 层、machine、启动链、镜像、外设）；
- 已有项目新增镜像、外设、功能、测试脚本、packagegroup；
- 构建环境迁移、发布资产整理、SBOM/downloads/工具链打包；
- 日常维护、构建问题排查、跨会话集成确认。

## 3. 跨会话通用规则

### 3.1 仓库与身份

- 顶层项目目录通常不是 git 仓库；内核、U-Boot、oe-layersetup、厂家层各自是独立仓库。
- 仓库级身份按项目约定设置（示例：`<VENDOR_USER> <VENDOR_EMAIL>`），不改全局 git config。
- 禁止任何 agent/AI 署名或 Contributors 尾注，包括 `Co-Authored-By`、`Generated with Claude Code`。
- 未经用户明确确认，不 commit、不 push、不建 PR、不打 tag；push 前 `git push --dry-run`。
- 不改写已推送历史，不 force push，不修改 remote/SSH key。
- 通过 `git am`/merge 引入上游提交时保留原作者、日期、message、trailer。
- 不提交密钥、token、私有固件、大二进制；提交前检查 `.gitignore`。

### 3.2 分工与边界

- **一个仓库同一时间只由一个会话操作**；内核、U-Boot、Yocto 可并行，但不能两个会话改同一仓库/分支。
- Yocto 不改内核/U-Boot 仓库；Linux 不改 U-Boot/Yocto/文档；Bootloader 不改内核/Yocto/文档；客户文档与项目规则由主会话/文档会话负责。
- 跨仓库改动先通过消息/用户确认；kernel/U-Boot commit、启动偏移、更新命令由对应会话确认。
- 跨会话只传摘要和路径；详细结果写项目构建记录。
- 会话名/ref 会变化；发消息前用 `ListAgents` 当前名称。
- 不修改其他项目/其他会话的构建目录和产物；共享服务器默认只读。

### 3.3 构建与记录

- 每次构建/板端验证写项目构建记录：命令、环境、commit、产物、退出码、日志路径。
- 长任务（bitbake、整包内核/U-Boot 编译、批量下载）用可跟踪后台任务并重定向日志；未经用户明确要求不自动启动大型耗时构建。
- 不运行 bitbake/编译作为 root；不混用不同 SoC 工具链。
- 构建前检查 `free`/`df`，确认没有其他项目 Yocto 构建同时跑。
- 临时文件放项目 `00_agents_tmp/`（或项目约定目录），不要散落在源码树或交付目录；清理由用户明确指定。
- 未实际验证不得写“已完成/已修复/测试通过”；未验证项保留标记。

### 3.4 安全与硬件信息

- 原理图、网表、引脚表、BOM、客户资料不得提交到公开仓库或发到外部服务。
- 板端写操作（烧录、分区、`dd`、`mkfs`、重启循环、休眠）先确认、备份并加看门狗兜底；不要在测试后留下常驻服务/密钥/看门狗改动。
- 不凭猜测确定引脚/极性；以原理图、pin list、DTS 和实测为准。

## 4. 新 SoC / 新板适配提示

- 先确认目标 SoC 的 TI/原厂 BSP 层、machine conf、Yocto 系列、`LAYERSERIES_COMPAT`；不要套用其他 SoC 配置。
- 启动链（TF-A/OP-TEE/SYSFW/DM、U-Boot SPL/binman、boot media 分区/偏移）由 Bootloader/内核会话确认，Yocto 只做集成和打包。
- 内核/U-Boot/DTS/DDR/时钟/电源/引脚复用由 Linux/Bootloader 会话负责；Yocto 不改这些源码仓库。
- 多核工具链（A53/R5/M4 等）分别确认；工具链目标必须与 machine 匹配。
- 先跑通最小基线镜像（串口/网络/存储），再逐项加外设；每个外设单独记录“已验证/未验证”。
- 新 SoC 无旧基线时先建立干净基线并记录所有 pin，禁止凭空填 SRCREV/分支名。

## 5. 使用

1. 复制 `AGENTS.md`、`CLAUDE.md`、`yocto.md`、`linux.md`、`bootloader.md` 到目标项目，或按需只复制对应会话文件。
2. 把 `<...>` 占位符替换为项目值。
3. 项目差异（机器名、commit、板级坑）写项目自己的规则文件；本通用版只保留可复用规则。
4. 文档编写/DOCX 规则不要放进本目录；由文档会话单独维护。
