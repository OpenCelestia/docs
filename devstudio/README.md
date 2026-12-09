<p align="right"><a href="README.en.md">English</a> | <b>中文</b></p>

# DevStudio 文档

DevStudio 是装在客户 IDE（Cursor / VS Code / Claude Code / Codex）旁的本机工具层：用 **CLI** 与 **MCP** 提供同一套能力，用 **Skill** 约束 Agent，用工程根 **`AGENTS.md` / `devstudio.yaml`** 记住芯片、产品与 `release_id`。**不配置、不托管大模型**。

工具仓安装摘要：工程根 [`devstudio/README.md`](../../devstudio/README.md)。以本机 `devstudio --help`、`adapter list` 与 `AGENTS.md` 为准。

## 按工程选文档

| 你的工程 | 状态 | 读哪一份 |
|:---------|:-----|:---------|
| SDK + **Celestia**（有 `application/`、`framework/`、`hardware/`、`build.sh`） | `sdk_celestia` | [基于 Celestia 使用](celestia.md) |
| **仅 SDK**，或 **SDK + 客户自有应用**（无完整 Celestia 四标志） | `sdk_only` / `sdk_customer_app` | [SDK only / SDK+客户应用](sdk.md) |

不确定状态时：在工程根跑 `devstudio init` / `setup_*`，按提示确认；或看根目录 `devstudio.yaml` 的 `state`。

## 公共要点（两份正文共用）

- **一个入口**：IDE Agent → 本机 MCP；CLI 与 MCP 同一 schema。
- **版本准确**：检索绑定当前 `release_id`；未收录不编造。
- **硬件数字不由模型写**：寄存器 / Sensor ID / VTS / fps / init 序列只走 `devstudio-rules`。
- **无独立 workflow 产品**：多步闭环 = Skill 步骤 + CLI/MCP（计划 → 批准 → apply → build → device）。
- **完成等级**：L0 计划 → L1 apply → L2 静态检查 → L3 编译通过（≠ 功能完成）→ L4 测试 → L5 实机+人确认。
- **安装**：在工程 `devstudio/` 跑 `setup_windows.cmd` / `setup_linux.sh` / `setup_macos.sh`；自检 `devstudio --version`、`devstudio adapter list`。

### 运行分层（摘要）

```text
客户 IDE Agent
      │ MCP / CLI
      ▼
L5 出口 → L4 编排(AGENTS/Skill) → L3 运行时 → L2 工具组 → L1 Adapter → L0 本机/WSL/SSH/板
```

常见 Adapter：`AnyCloud39AV200_V1.04`、`AnyCloud39AV100_V2_V2.05`、`Sky39AV130_V1.03`、`Sky39AV130_V1.01`。

## 相关入口

| 文档 | 内容 |
|:-----|:-----|
| [celestia.md](celestia.md) | Celestia 工程：两段式、应用/推板、完整 Skill |
| [sdk.md](sdk.md) | 仅 SDK / SDK+客户应用：完整 init、HAL、检索与规则 |
| [`devstudio/celestia/README.md`](../../devstudio/celestia/README.md) | Celestia Skill 分层 |
| [`devstudio/sdk/README.md`](../../devstudio/sdk/README.md) | SDK Skill 与 Adapter |
| [roles](../quick-start/roles.md) | 场景缺参追问 |
| [build](../quick-start/build.md) | 分层编译（Celestia） |
