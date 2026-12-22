# Yocto / Linux / Bootloader 适配 Agent 规则（通用版）

本目录是一套可复用的 **Yocto / Linux / Bootloader** 适配规则包，来自 MYD-YM62X SDK 3.0.0 的 Yocto、内核/板端、U-Boot 会话复盘，已去除项目专用 commit、机器名和板级细节。

## 包含什么

| 文件 | 内容 |
|---|---|
| `AGENTS.md` | 通用规则、适用场景、跨会话约束、新 SoC 适配提示、会话文件索引 |
| `CLAUDE.md` | Claude Code 薄入口（`@AGENTS.md`） |
| `yocto.md` | Yocto/oe-layersetup/厂家层/镜像/构建/发布规则、常见坑、检查清单 |
| `linux.md` | Linux 内核/DTS/驱动/板端验证规则、常见坑、检查清单 |
| `bootloader.md` | U-Boot/defconfig/DTS/binman/启动介质/更新规则、常见坑、检查清单 |

## 适用场景

- TI SDK / Yocto 大版本升级；
- 新 SoC、新板型首次适配；
- 已有项目新增镜像、外设、功能、测试脚本或 packagegroup；
- 构建环境迁移、发布资产整理、SBOM/downloads/工具链打包；
- 日常 Yocto/Linux/Bootloader 维护与问题排查。

## 规则概览

- **Yocto**：不改上游 layer、定制放厂家层；config pin 实际 commit、不用 `AUTOREV`；本地 `local.conf` 覆盖只追加末尾、不提交；构建记录完整；发布资产/SBOM/downloads 按确认结构整理。
- **Linux**：只改板级 DTS/驱动，不动上游 SoC dtsi；DTS 只描述硬件、改完编译并用 `dtc` 反查；defconfig 用 `savedefconfig` 对比；板端写操作先备份；未验证不写通过。
- **Bootloader**：DTS 布局与 `CONFIG_DEFAULT_DEVICE_TREE` 一致；A53/R5、eMMC/SD defconfig 同步；binman 依赖确认；启动偏移以本版本实测为准，写前备份、写后校验。
- **跨会话**：一个仓库同一时间只由一个会话操作；不改他人仓库；Git 身份按项目约定、禁止 agent 署名、未确认不 commit/push；构建/测试记录写项目 `00_my_docs/build-logs/` 或项目约定位置。

## 使用方式

1. 将需要的文件复制到目标项目的 `agents-rules/`（或整目录复制）。
2. 把 `<...>` 占位符替换为目标项目的值。
3. 项目专用 commit、机器名、板级踩坑写到项目自己的规则文件；本目录只保留可复用规则。
4. Agent 以 `AGENTS.md` 为入口；`README.md` 仅面向人阅读，说明本包的功能和规则概览。

## 不包含

- 客户 Word/DOCX 文档编写约束（由文档会话单独维护）；
- 具体项目的 commit、机器名、IP、日志路径和板级引脚细节。
