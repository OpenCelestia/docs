<p align="right"><b>English</b> | <a href="README.md">中文</a></p>

# DevStudio docs

DevStudio is the local tool layer beside the customer IDE (Cursor / VS Code / Claude Code / Codex): **CLI** and **MCP** share one capability set, **Skills** constrain the agent, and root **`AGENTS.md` / `devstudio.yaml`** remember chip, product, and `release_id`. It does **not** host models.

Tool-repo install notes: workspace [`devstudio/README.md`](../../devstudio/README.md). Prefer live `devstudio --help`, `adapter list`, and `AGENTS.md`.

## Pick a guide by workspace

| Your tree | State | Read |
|:----------|:------|:-----|
| SDK + **Celestia** (`application/`, `framework/`, `hardware/`, `build.sh`) | `sdk_celestia` | [Celestia usage](celestia.en.md) |
| **SDK only**, or **SDK + customer app** (no full Celestia markers) | `sdk_only` / `sdk_customer_app` | [SDK only / SDK+customer app](sdk.en.md) |

Unsure: run `devstudio init` / `setup_*`, or check `state` in `devstudio.yaml`.

## Shared points

- **One entry**: IDE Agent → local MCP; CLI shares the schema.
- **Version-accurate**: lookups bind to `release_id`; never invent missing data.
- **Hardware numbers are not model-written**: regs / Sensor ID / VTS / fps / init seq via `devstudio-rules` only.
- **No separate workflow product**: Skill steps + CLI/MCP (plan → approve → apply → build → device).
- **Levels**: L0 plan → L1 apply → L2 static → L3 build (≠ feature done) → L4 tests → L5 on-device + human.
- **Install**: `setup_windows.cmd` / `setup_linux.sh` / `setup_macos.sh` under `devstudio/`; sanity `devstudio --version`, `adapter list`.

Typical Adapters: `AnyCloud39AV200_V1.04`, `AnyCloud39AV100_V2_V2.05`, `Sky39AV130_V1.03`, `Sky39AV130_V1.01`.

## Related

| Doc | Content |
|:----|:--------|
| [celestia.en.md](celestia.en.md) | Celestia: two-stage flow, apps/push, full Skills |
| [sdk.en.md](sdk.en.md) | SDK-only / SDK+customer: full init, HAL, knowledge |
| [`devstudio/celestia/README.md`](../../devstudio/celestia/README.md) | Celestia Skill layers |
| [`devstudio/sdk/README.md`](../../devstudio/sdk/README.md) | SDK Skills and Adapters |
| [roles](../quick-start/roles.en.md) | Missing-param prompts |
| [build](../quick-start/build.en.md) | Celestia layered build |
