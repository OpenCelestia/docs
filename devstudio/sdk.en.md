<p align="right"><b>English</b> | <a href="sdk.md">中文</a></p>

# DevStudio: SDK only / SDK+customer app (`sdk_only` · `sdk_customer_app`)

| State | Tree |
|:------|:-----|
| `sdk_only` | Chip SDK version directory only (`os/`, `platform/`, `tools/`, …) |
| `sdk_customer_app` | Chip SDK + **customer-owned app** (`--app-root`; **no** full Celestia four markers) |

For Celestia full stack, read [celestia.en.md](celestia.en.md). Index: [README.en.md](README.en.md).

---

## 1. Can / cannot

| Capability | `sdk_only` | `sdk_customer_app` |
|:-----------|:-----------|:-------------------|
| Knowledge (docs / API / peripherals) | ✓ | ✓ |
| CIS / Flash plans and rules | ✓ | ✓ |
| Adapter / `release_id` | ✓ | ✓ |
| Declared SDK build commands | ✓ | ✓ |
| Write SDK source tree | ✗ | ✗ |
| Celestia `app add` flow | ✗ | ✗ |
| HAL from public headers | — | ✓ (`hal-adapt`) |
| Customer build | — | ✓ |
| Device 7777 | — | optional if studio present |
| Output location | `.devstudio/tasks/<id>/` | customer HAL / declared paths |

MCP: `sdk_only` typically `project` / `knowledge` / `rules` / `build`. `sdk_customer_app` adds `source` (and optionally `device`). Primary Skills: `cis-porting`, `flash-porting`, `build-triage`, `hal-adapt` — not the full `celestia-*` app/framework set unless listed in `AGENTS.md`.

---

## 2. First use (full init)

Unlike Celestia’s **two-stage** flow, these states use full `devstudio init` / `setup_*` (confirm state, customer questions, then MCP).

**`sdk_only`:** at SDK root → `devstudio init` → confirm `sdk_only` → open IDE. Outputs go under `.devstudio/tasks/`; do not modify the SDK tree.

**`sdk_customer_app`:** `init` → confirm state → provide app root / HAL out / build command → `hal plan` / `apply`, CIS via `plan` / `rules`.

Re-run: `switch sdk`, `doctor --set-host`, `setup_*` / `init --force` as needed.

---

## 3. Pick by question

| You want | Do |
|:---------|:---|
| Chip / SDK / `release_id` | `project info` / `AGENTS.md` |
| Sensor / Flash support | `knowledge` / `driver` / `sensor` |
| Off-table CIS / sequences | `plan` / `rules` → approve → `apply` |
| HAL from headers | `hal plan` / `apply` (customer-app only) |
| Build log triage | `build --log` / `build-triage` |
| Generate Adapter | `adapter generate --sdk <dir>` |

Do **not** expect full Celestia `app add` / desktop push here — see [celestia.en.md](celestia.en.md).

---

## 4. Commands

project / knowledge / rules / `hal` (customer-app) / build / optional device / `report export`. Full list: `devstudio --help`.

---

## 5. Talk rules and red lines

Ask for approvals / missing params / board id. Never write the SDK tree. Numeric fields only via `devstudio-rules`. L3 ≠ feature complete.

| Symptom | Fix |
|:--------|:----|
| Detected as Celestia by mistake | Re-`init`; check four markers |
| Want Celestia apps | Use a Celestia tree / [celestia.en.md](celestia.en.md) |
| “Not listed” | Check Adapter / `adapter generate` |
| HAL write rejected | Confirm writable dirs and `sdk_customer_app` |

---

## 6. Related

[README.en.md](README.en.md) · [celestia.en.md](celestia.en.md) · [`devstudio/sdk/README.md`](../../devstudio/sdk/README.md) · [hal-adapt Skill](../../devstudio/celestia/hardware/hal-adapt/SKILL.md)
