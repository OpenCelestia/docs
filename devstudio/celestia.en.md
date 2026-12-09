<p align="right"><b>English</b> | <a href="celestia.md">中文</a></p>

# DevStudio: Celestia usage (`sdk_celestia`)

For **chip SDK + Celestia** in one tree (`application/`, `framework/`, `hardware/`, `build.sh`). State: `sdk_celestia`. Index: [README.en.md](README.en.md).

---

## 1. What this state enables

| Capability | Notes |
|:-----------|:------|
| Product / AGENTS | `./build.sh` or `init --sync-product` |
| App add/modify/remove | `devstudio app …` + push |
| Preview / record / RTSP / nebula | `celestia-framework` and related Skills |
| Sensor / Flash | `knowledge` / `plan` / `rules` |
| Build / triage | `build`, `build-triage`, `celestia-scripts` |
| Device | Linux: `device` 7777; AOS: `burn` / `serial` |
| Web / tune | `devstudio web`; `tune memory\|cpu` |
| Multi-repo Git | `git-gitee` (do not push unless asked) |

MCP groups: `project`, `knowledge`, `rules`, `source`, `build`, `device`, `tune`.

Writable (summary): declared app paths, `hardware/**/hal/<SoC>/`. **No** hand-edits to Makefile / Kconfig / `config.mk` module switches.

---

## 2. First use (two stages)

| Stage | You do | Automatic |
|:------|:-------|:----------|
| **Build** | `./build.sh --product-name <product>` or `devstudio init --sync-product <product>` | Maintains product fields in `AGENTS.md` / `devstudio.yaml`; **no IDE prompt** |
| **Open IDE** | Open **workspace root** in Cursor / VS Code / Claude / Codex | Detects IDE, refreshes `devstudio/ide/` MCP; cleans leftover `devstudio-`; **no Ask, no Skill copy** |

AGENTS only: `./build.sh -d --product-name <product>`. Install `setup_*` first if needed.

---

## 3. Pick by question

| You want | Do |
|:---------|:---|
| Chip / product / form | `./build.sh` / `AGENTS.md` |
| App + push | `app` + `device` (Linux **7777**) |
| Sensor / Flash / off-table | `knowledge` / `plan` / `rules` |
| Build failed | `build --log` / `build-triage` |
| Board / log / usr / burn | `device …` / `burn` / `serial` |
| UI mockups | `celestia-ui-design` |
| Memory / CPU before-after | `capture` + `tune` |
| Unclear layer | celestia overview Skill |

---

## 4. Commands (Celestia-focused)

See `devstudio --help` for the full list. Domains: project / knowledge / rules / app / hal / build / device / web / tune / report.

---

## 5. Skills (`AGENTS.md` `id \| when`)

Open **exactly one** hit Skill. Full Celestia set includes `project-bootstrap`, `application-feature`, `celestia-ui-design`, `celestia-application`, `celestia-framework`, `celestia-hardware`, `hal-adapt`, `celestia-system-core`, `celestia-aos-port`, `celestia-project`, `celestia-scripts`, `celestia-third-party`, `celestia-studio`, `celestia-debug`, `celestia-contributing`, `git-gitee`, `celestia` overview, plus `cis-porting`, `flash-porting`, `build-triage`, `tune-*`, `anyka-dev-mcp`. Product `AGENTS.md` is authoritative.

---

## 6. Device, Web, burn

**Linux (7777):** `device connect|push|log|status|firmware …`; `devstudio web`. Apps under `/mnt/install/apps/<id>`. `firmware` does **not** write SPL/ENV/DTB.

**AOS (e.g. mira):** do **not** use `device firmware` for partitions; use `device burn` / `device serial`.

---

## 7. Talk rules and FAQ

Ask for approvals / board / CIS params; never `DEVSTUDIO_UI=desktop`. Lookups bind to `release_id`. Linux partitions → `firmware`; AOS → `burn`.

| Symptom | Fix |
|:--------|:----|
| No DevStudio tools | `AGENTS.md` present? Workspace root? Refresh MCP |
| Waiting in chat for board | Use AskQuestion |
| “Not listed” | Adapter gap; do not invent |
| AOS partition push fails | Use `burn` |

---

## 8. Related

[README.en.md](README.en.md) · [sdk.en.md](sdk.en.md) · [build](../quick-start/build.en.md) · [bsp-and-products](../quick-start/bsp-and-products.en.md) · [application](../guide/application.en.md)
