<p align="right"><a href="sdk.en.md">English</a> | <b>中文</b></p>

# DevStudio：SDK only / SDK+客户应用（`sdk_only` · `sdk_customer_app`）

适用：

| 状态 | 工程形态 |
|:-----|:---------|
| `sdk_only` | 只有芯片 SDK 版本目录（如 `os/`、`platform/`、`tools/`） |
| `sdk_customer_app` | 芯片 SDK + **客户自有应用**（`--app-root` 指定；**没有**完整 Celestia 四标志） |

基于 Celestia 全栈请读 [celestia.md](celestia.md)。总览见 [README.md](README.md)。

---

## 1. 本状态能做什么 / 不能做什么

| 能力 | `sdk_only` | `sdk_customer_app` |
|:-----|:-----------|:-------------------|
| 知识检索（文档 / API / 外设列表） | ✓ | ✓ |
| CIS / Flash 方案与规则生成 | ✓ | ✓ |
| Adapter / `release_id` | ✓ | ✓ |
| SDK 声明构建命令 | ✓ | ✓ |
| 写 SDK 源码树 | ✗ | ✗ |
| 生成 Celestia 应用 / `app add` | ✗ | ✗（无 Celestia 应用骨架流程） |
| HAL 按公开头适配 | — | ✓（`hal-adapt`） |
| 客户工程编译 | — | ✓（yaml 中的客户命令） |
| 设备 7777 推送 | — | 有 studio 代理时可启用 `device` |
| 产物落点 | `.devstudio/tasks/<id>/` | 客户 HAL / 声明可写目录 |

MCP 常见：

- `sdk_only`：`project`、`knowledge`、`rules`、`build`（一般无 `device` / `tune`）
- `sdk_customer_app`：另加 `source`；有 studio 时可加 `device`

Skill 主用：`cis-porting`、`flash-porting`、`build-triage`、`hal-adapt`（客户应用）、以及 `AGENTS.md` 列出的其它允许项。**不**加载完整 `celestia-*` 应用/框架层 Skill 集（除非 AGENTS 显式写入）。

---

## 2. 第一次怎么用（完整 init）

与 Celestia **两段式不同**：本状态走完整 `devstudio init` / `setup_*`，可确认状态、客户五问、再写 MCP。

### 2.1 安装

在含 DevStudio 的目录（或已安装的全局 `devstudio`）按平台跑 `setup_windows.cmd` / `setup_linux.sh` / `setup_macos.sh`。自检：`devstudio --version`、`devstudio adapter list`。

### 2.2 仅 SDK（`sdk_only`）

1. 进入 **SDK 版本根**（能看到 `os/`、`platform/`、`tools/` 等）。
2. `devstudio init` → 确认状态为 `sdk_only`。
3. 用 IDE 打开该根；按提示加载 MCP。
4. 对话示例：「查当前版本支持的 MIPI Sensor」「按参考型号出 GC5603 初始化方案（批准前不写文件）」。

产物与方案包默认进 `.devstudio/tasks/<id>/`，**不要**让 Agent 改 SDK 树。

### 2.3 SDK + 客户应用（`sdk_customer_app`）

1. `devstudio init`（或 `setup_*`）→ 确认 `sdk_customer_app`。
2. 提供 **应用根** / HAL 输出目录 / 编译命令（Ask 或参数）。
3. IDE 打开客户工程（或约定工作区）；MCP 按状态写出。
4. 典型任务：`hal plan --module … --header …` → 批准 → `hal apply`；CIS 表外走 `plan` / `rules`。

可写：客户 HAL 目录及声明路径。向下调用的 SDK 符号须在当前 Adapter 索引中。

### 2.4 何时再跑

| 情况 | 命令 |
|:-----|:-----|
| 换 SDK 版本 / 重新登记 | `devstudio switch sdk <SDK目录>` / `adapter generate` |
| 编译主机不对 | `devstudio doctor` → `--set-host …` |
| MCP 未加载 | 重跑 `setup_*` / `init`；刷新 IDE MCP |
| 重新初始化 | `devstudio init --force`（会覆盖 MCP；任务目录策略见工具提示） |

---

## 3. 按问题选能力

| 你问 / 你要做 | 做法 |
|:--------------|:-----|
| 当前芯片 / SDK / `release_id` | `project info` / `AGENTS.md` |
| Sensor / Flash 支不支持 | `knowledge` / `driver` / `sensor` |
| 表外 CIS、寄存器序列 | `plan sensor` / `rules generate` → 批准 → `apply` |
| HAL 怎么按公开头做 | `hal plan` / `hal apply`（仅客户应用状态） |
| 编译失败怎么归类 | `build --log` / `build-triage` |
| 生成 Adapter | `adapter generate --sdk <目录>` |
| 板上验证（若有 studio） | `device connect` / `log` / `status`（需板号 Ask） |

**不要**在本状态期望完整的 Celestia `app add` / 桌面应用推送流程；那是 [celestia.md](celestia.md)。

---

## 4. 命令族（本状态常用）

| 域 | 命令 | 说明 |
|:---|:-----|:-----|
| 工程 | `init` / `switch` / `doctor` / `project info` / `adapter list\|generate` | 状态与 Adapter |
| 知识 | `knowledge …` / `driver …` / `sensor …` | 未收录即停 |
| 规则与计划 | `rules generate` / `plan …` / `apply` | 批准后写入 |
| HAL | `hal plan\|apply` | `sdk_customer_app` |
| 构建 | `build --run\|--log`、`verify` | 命令来自 `devstudio.yaml` |
| 设备 | `device …`（可选） | 仅当启用 device 组 |
| 报告 | `report export` | 任务报告 |

---

## 5. 对话约定与红线

1. 批准 / 缺参 / 板号走运行中 Ask；禁止 `DEVSTUDIO_UI=desktop`。
2. 检索只认当前 `release_id`；未收录就说未收录。
3. **不写 SDK 树**；`sdk_only` 产物只放任务目录。
4. 寄存器等数字字段只经 `devstudio-rules`，模型不填。
5. L3 编译通过 ≠ 功能完成；实机需人确认（L5）。

| 现象 | 处理 |
|:-----|:-----|
| 状态识别成 Celestia | 检查是否误开了 Celestia 四标志目录；重新 `init` 确认 |
| 想加 Celestia 应用 | 换用 Celestia 工程，或读 [celestia.md](celestia.md) |
| 「未收录」 | 核对 Adapter / `adapter generate`；勿编造 |
| HAL 写入被拒 | 确认可写目录与 `sdk_customer_app` 状态 |

---

## 6. 相关

| 文档 | 内容 |
|:-----|:-----|
| [README.md](README.md) | 文档索引与公共架构 |
| [celestia.md](celestia.md) | SDK + Celestia 全栈用法 |
| [`devstudio/sdk/README.md`](../../devstudio/sdk/README.md) | SDK Skill 与 Adapter |
| [`devstudio/celestia/hardware/hal-adapt/SKILL.md`](../../devstudio/celestia/hardware/hal-adapt/SKILL.md) | HAL 适配 Skill |
