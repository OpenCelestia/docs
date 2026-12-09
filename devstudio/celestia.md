<p align="right"><a href="celestia.en.md">English</a> | <b>中文</b></p>

# DevStudio：基于 Celestia 使用（`sdk_celestia`）

适用：**芯片 SDK + Celestia** 同树（含 `application/`、`framework/`、`hardware/`、`build.sh`）。状态名 `sdk_celestia`。总览与选文档见 [README.md](README.md)。

---

## 1. 本状态能做什么

| 能力 | 说明 |
|:-----|:-----|
| 产品 / AGENTS | `./build.sh` 或 `init --sync-product` 维护产品与 `AGENTS.md` |
| 应用增删改 | `devstudio app …` + 推板 |
| 预览 / 录像 / RTSP / nebula 等 | Skill：`celestia-framework` 等 |
| Sensor / Flash | `knowledge` / `plan` / `rules`；`cis-porting` / `flash-porting` |
| 构建与排错 | `build`、`build-triage`、`celestia-scripts` |
| 设备 | Linux：`device` 7777；AOS：`burn` / `serial` |
| Web / 调优 | `devstudio web`；`tune memory\|cpu` |
| 多仓 Git | `git-gitee`（未要求勿 push） |

MCP 常见七组：`project`、`knowledge`、`rules`、`source`、`build`、`device`、`tune`。

可写范围（摘要）：声明过的应用路径、`hardware/**/hal/<SoC>/`。**禁止** Agent 手改 Makefile / Kconfig / `config.mk` 模块开关。

---

## 2. 第一次怎么用（两段式）

| 段 | 你做什么 | 自动发生什么 |
|:---|:---------|:-------------|
| **第一段（构建）** | 工程根 `./build.sh --product-name <产品>`，或 `devstudio init --sync-product <产品>` | 维护 `AGENTS.md` / `devstudio.yaml` 产品字段；**不问 IDE** |
| **第二段（开 IDE）** | 用 Cursor / VS Code / Claude / Codex **打开工程根** | 检测当前 IDE，静默刷新 `devstudio/ide/` MCP；清理遗留 `devstudio-`；**无 Ask、不复制 Skill** |

强制只重写 AGENTS：`./build.sh -d --product-name <产品>`。

未装 DevStudio 时先在 `devstudio/` 跑对应平台的 `setup_*`。

| 情况 | 命令 |
|:-----|:-----|
| 编译主机不对 | `devstudio doctor`；Ask 后 `--set-host …` |
| 切产品 | `devstudio switch` |
| MCP 坏了 | 重跑 `setup_*`；刷新 IDE MCP |
| 仅同步 AGENTS | `./build.sh -d --product-name <产品>` |

---

## 3. 按问题选能力

| 你问 / 你要做 | 做法 |
|:--------------|:-----|
| 当前芯片 / 产品 / 形态 | `./build.sh` / `AGENTS.md` |
| 加 / 改 / 删应用并推板 | `app` + `device`（Linux **7777**） |
| Sensor / Flash 是否支持、表外方案 | `knowledge` / `plan` / `rules` |
| 编译失败 | `build --log` / `build-triage` |
| 连板、log、状态、usr、烧录 | `device …` / `burn` / `serial` |
| UI 排版 | `celestia-ui-design` |
| 内存 / CPU 前后对比 | `capture` + `tune` |
| 跨层不知落哪 | `celestia` 总览 Skill |
| 多仓提交 | `git-gitee` |

---

## 4. 命令族（Celestia 常用）

完整以 `devstudio --help` 为准。

| 域 | 命令 | 说明 |
|:---|:-----|:-----|
| 工程 | `switch` / `doctor` / `project info` / `adapter` | 产品、主机、Adapter |
| 知识 | `knowledge` / `driver` / `sensor` | 绑定 `release_id` |
| 规则 | `rules` / `plan` / `apply` | 批准后写入 |
| 应用 | `app add\|modify\|remove\|check\|verify\|recipe\|apply` | tablet/cloud |
| HAL | `hal plan\|apply` | 公开头适配 |
| 构建 | `build --run\|--log`、`verify` | |
| 设备 | 见 §6 | |
| Web / 调优 / 报告 | `web`、`tune`、`report export` | |

---

## 5. Skill（`AGENTS.md` 的 `id \| when`）

Agent **只打开命中的一条**；以当前产品 `AGENTS.md` 为准（`config.mk` 关掉的能力不进 when）。

| id | 何时用（摘要） |
|:---|:---------------|
| `celestia/project/project-bootstrap` | 首次接入、AGENTS 缺失 |
| `celestia/application/application-feature` | 增删改应用 |
| `celestia/application/celestia-ui-design` | UI 出稿 |
| `celestia/application/celestia-application` | 应用层 C、IPCAMERA 主程序 |
| `celestia/framework/celestia-framework` | 预览/录像/RTSP/nebula 等 |
| `celestia/hardware/celestia-hardware` | sensor 无帧、`hw_get_module` 等 |
| `celestia/hardware/hal-adapt` | 公开头 HAL 适配 |
| `celestia/system/celestia-system-core` | log/线程/锁/INI 等 |
| `celestia/system/celestia-aos-port` | AOS（如 mira）移植上板 |
| `celestia/project/celestia-project` | config.mk/板级/DTS |
| `celestia/build/celestia-scripts` | 怎么编、编不过 |
| `celestia/build/celestia-third-party` | 第三方库 |
| `celestia/device/celestia-studio` | 推 app / usr / image |
| `celestia/device/celestia-debug` | 日志 / OOM / 起不来 |
| `celestia/repo/celestia-contributing` | 命名与错误码 |
| `celestia/repo/git-gitee` | 提交 / sync |
| `celestia/overview/celestia` | 不确定哪一层 |
| `sdk/peripherals/cis/cis-porting` | Camera Sensor |
| `sdk/peripherals/flash/flash-porting` | Flash |
| `sdk/build/build-triage` | 编译失败归类 |
| `sdk/tune/tune-memory` / `tune-cpu` | 调优对比 |
| `sdk/device/anyka-dev-mcp` | USB 烧录 / 串口进烧录 |

---

## 6. 设备、Web、烧录

### 6.1 Linux（Studio TCP 7777）

```bash
devstudio device connect --board <IP>
devstudio device push <app_id> --board <IP>
devstudio device log --board <IP> --seconds 10
devstudio device status --board <IP>
devstudio device firmware --board <IP> --kind usr --file usr.sqsh4
devstudio device firmware --board <IP> --kind image --dir <镜像目录> [--yes]
devstudio web [--port 8081] [--product anypi_nova]
```

一般应用：`/mnt/install/apps/<id>`。`firmware` **不写** SPL/ENV/DTB。板上：`application/services/studio`（**7777**）。

### 6.2 AOS（如 anypi_mira_dev）

- 7777 通常仅 `file`，**不要**用 `device firmware` 做分区升级。
- `devstudio device burn --product <产品> --kind full|part|app`
- `devstudio device serial --serial COMx [--cmd reboot]`

---

## 7. 对话约定与 FAQ

1. 入口是 IDE Agent；批准 / 板号 / CIS 参数走运行中 Ask；禁止 `DEVSTUDIO_UI=desktop`。
2. 先计划再写入；检索只认当前 `release_id`。
3. Linux 分区用 `firmware`；AOS 用 `burn`，勿混用。

| 现象 | 处理 |
|:-----|:-----|
| 调不到工具 | 有 `AGENTS.md`？打开工程根？刷新 MCP |
| 聊天干等板号 | 用 AskQuestion |
| 「未收录」 | Adapter 无数据，勿换版本凑 |
| 编译过功能不对 | 推板 / 日志；人确认才算 L5 |
| AOS 推分区失败 | 用 `burn` |

---

## 8. 相关

| 文档 | 内容 |
|:-----|:-----|
| [README.md](README.md) | 文档索引与公共架构 |
| [sdk.md](sdk.md) | 仅 SDK / SDK+客户应用 |
| [build](../quick-start/build.md) | Celestia 分层编译 |
| [bsp-and-products](../quick-start/bsp-and-products.md) | 产品与 SoC |
| [application](../guide/application.md) | 应用层与 studio |
