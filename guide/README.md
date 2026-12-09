<p align="right"><a href="README.en.md">English</a> | <b>中文</b></p>

# Guide 文档索引

分层概念与 API 速查。约定放在本目录。DevStudio 工具说明见 [`docs/devstudio/`](../devstudio/README.md)。

## 分层（主文档）

| 层 | 概念 | API |
|:---|:-----|:----|
| Application | [application.md](application.md) | — |
| Framework | [framework.md](framework.md) | [framework-api.md](framework-api.md) |
| Hardware / HAL | [hardware-hal.md](hardware-hal.md) | [hardware-api.md](hardware-api.md) |
| System Core | [system-core.md](system-core.md) | [system-core-api.md](system-core-api.md) |

## 其他专题

| 文档 | 内容 |
|:-----|:-----|
| [api-index.md](api-index.md) | 公开头与 API 导航 |
| [conventions.md](conventions.md) | 文档与代码约定 |
| [DevStudio](../devstudio/README.md) | 索引；[Celestia](../devstudio/celestia.md) / [SDK only·客户应用](../devstudio/sdk.md) |

Skill 正文在工程根 `devstudio/celestia/`、`devstudio/sdk/`，由 **`AGENTS.md`** 引用（`./build.sh` / `devstudio init` 生成）。**不要**复制到 `.cursor` / `.claude` / `.vscode`。
