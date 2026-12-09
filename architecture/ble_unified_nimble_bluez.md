# Celestia BLE 统一流程设计

| 项 | 内容 |
|---|---|
| 状态 | **与 develop 代码对齐**（2026-11-29） |
| 范围 | HAL 统一出口 ↔ Framework `net->ble` ↔ 应用 |
| 配置 | 各产品 `project/<product>/config.mk` |

---

## 1. 结论

```text
应用（emu 配对页 / 米家 mike_cam / 后续 Muse、配网…）
        │  只调 net->ble->*   （wifi->ble 已删除）
        ▼
Framework  ble_ctrl / ble_session
        │  CONFIG_BLE_STACK = nimble | bluez | none
        ▼
HAL  ble_hw  （wifi_hw.ble_* 仅内部转发）
        ├── atbm_ble          ATBM6162 combo → /dev/atbm_ioctl
        ├── atbm_ble_legacy   独立 atbm_ble.ko（米家等）
        ├── hci_kernel        标准 hci0（BlueZ）
        └── none              start → NOT_SUPPORTED
```

应用**不得**再使用 `net->wifi->ble`。唯一入口：`network_open()` 后 `net->ble`。

---

## 2. 标准时序

```text
①  net->ble->init()
②  net->ble->start()           → HAL ble_hw_start()
③  net->ble->is_ready(&ready)
④  应用启动业务 host
      emu     → nimble_hogp（pair_start.sh）
      米家    → miio_client（自带栈）
      Muse/配网 → 各自 host（尚未实现）
⑤  停 host
⑥  net->ble->stop()            → HAL 清竞争 host；combo 不卸 WiFi ko
```

可选互斥：`acquire(role)` / `release(role)`（射频占用，不是公开能力目录）。

---

## 3. 分层（与仓库路径一致）

### 3.1 HAL

| 文件 | 角色 |
|---|---|
| `hardware/network/wifi/ble_hw.c` | 统一出口：`ble_hw_start/stop/is_ready` |
| `hardware/network/wifi/wifi_hw.c` | `wifi_hw_device.ble_*` **仅转发** ble_hw（不给应用） |
| `hardware/include/wifi.h` | HAL 设备上的 ble 函数指针（Framework 打开 WiFi 模块后使用） |

| `CONFIG_BLE_TRANSPORT` | 行为 |
|---|---|
| `atbm_ble` | combo `wifi_bt_comb=1` → `/dev/atbm_ioctl` |
| `atbm_ble_legacy` | `atbm_ble.ko`；有 `miio_client` 时不启第二 NimBLE |
| `hci_kernel` | `hci0` UP |
| `none` 或 `CONFIG_BLE_STACK=none` | NOT_SUPPORTED |

**禁止** HAL `start` 拉起 `nimble_hogp` / Muse 等业务进程。

### 3.2 Framework（应用唯一 API）

`network_t.ble`（`framework/services/network/include/network.h`）：

`init` / `deinit` / `start` / `stop` / `is_ready` / `get_stack` / `get_transport` / `acquire` / `release` / `current_role`

实现：`framework/services/network/ble/ble_ctrl.c`、`ble_session.c`。

**已删除：** `network_wifi_ops_t.ble`、`wifi_ble.c` / `wifi_ble.h`。

### 3.3 应用（上层核对）

| 模块 | 是否改完 | 调用 |
|---|---|---|
| **米家** `mike_cam_porting.c` | **是** | 直接 `net->ble->init/start/is_ready/stop` |
| **emu 配对页** `em_page_pair.c` | **是** | 直接 `net->ble->init/start`，退出 `stop`；无中间转发函数 |
| emu `pair_start.sh` | 业务 host | HAL 已 start 后拉 `nimble_hogp` |
| emu `nes/menu/menu_pair.c` | **否** | 仍只 `system(pair_start.sh)`，Nova 主路径不用此页 |
| emu `gba/menu/menu_pair.c` | **否** | 同上 |
| Muse / 通用配网 | **无代码** | 应按同一 `net->ble` 时序补 host |

其它 tablet/wearable 应用无 BLE 调用，无需改。

---

## 4. 产品 `config.mk`（已全部填写）

| 产品 | STACK | TRANSPORT |
|---|---|---|
| anypi_nova | nimble | atbm_ble |
| anypi_nova_dev | （勿设 none） | atbm_ble_legacy |
| anypi_luna_mi | （勿设 none，miio 自带栈） | atbm_ble_legacy |
| anypi_luna_dev | （勿设 none） | atbm_ble_legacy |
| anypi_luna | none | none |
| anypi_mira_dev | none | none |

板级 `board/*/config.mk` 只配 `CONFIG_WIFI_TYPE`。  
`CONFIG_BLE_STACK=none` 会禁用 HAL `start`，米家产品禁止这样配。

---

## 5. 应用调用示例（与代码一致）

```c
network_t *net = (network_t *)app_main_get_network(); /* 或 network_open(&net) */

if (net && net->ble) {
    if (net->ble->init)
        (void)net->ble->init();
    if (net->ble->start)
        (void)net->ble->start();
    /* 再启 nimble_hogp / miio / 其它 host */
}

if (net && net->ble && net->ble->stop)
    (void)net->ble->stop();
```

---

## 6. Nova 应用层 Muse 调用说明

Nova 产品配置（已在 `project/anypi_nova/config.mk`）：

```makefile
CONFIG_WIFI_TYPE      = atbm6162
CONFIG_BLE_STACK      = nimble
CONFIG_BLE_TRANSPORT  = atbm_ble
```

HCI 由 HAL `atbm_ble` 备好（`/dev/atbm_ioctl`）。Muse **协议/GATT host 是应用自己的进程或库**（开源 Muse Gadget pairing v5），**不要**走 `wifi->ble`，**不要**复用 emu 的 `atbm_ble` 源码树当公共层。栈用 NimBLE（Nova 默认）；不要配 BlueZ（无标准 `hci0`）。

### 6.1 头文件与入口

```c
#include "app_main.h"   /* 或 network_open */
#include "network.h"

network_t *net = (network_t *)app_main_get_network();
if (!net || !net->ble)
    return;   /* BLE ops 未注册 */
```

### 6.2 进入 Muse 配对（推荐）

与 emu/米家同一条 Framework 流程；第 ④ 步换成 Muse host。

```c
int ready = 0;

(void)net->ble->init();
if (net->ble->start() != 0)
    return;                          /* HAL 未就绪 */

(void)net->ble->is_ready(&ready);
if (!ready)
    return;                          /* 无 /dev/atbm_ioctl */

/* 可选：与 emu 手柄互斥 */
if (net->ble->acquire)
    (void)net->ble->acquire(BLE_ROLE_MUSE, 5000);

/*
 * 在此启动 Nova 的 Muse 应用 host：
 *  - 链接 third_party NimBLE（libnimble）
 *  - 使用 HAL 已打开的 ATBM combo HCI（ioctl）
 *  - 实现 Muse pairing v5 GATT（见 facebookincubator/muse-gadget-sdk）
 * 不要再 insmod ATBM，不要再调 net->wifi->ble
 */
muse_app_host_start();   /* 应用自实现 */

/* 配对窗口内：手机 Muse App 搜 MuseGadget* */
```

### 6.3 退出配对

```c
muse_app_host_stop();    /* 先停应用 host */

if (net->ble->release)
    (void)net->ble->release(BLE_ROLE_MUSE);

(void)net->ble->stop();  /* HAL 清场；不卸 WiFi ko */
```

配对成功后的 **Noise / WSS / fetch_vms** 走 Wi‑Fi，**不再占 BLE**。日常对话不要长时间 `start` 占用 HCI，以免挡住 emu 手柄。

### 6.4 与 emu 互斥

| 占用方 | 进入前 |
|---|---|
| Muse | 停 `nimble_hogp` / 退出 emu 配对页 |
| emu 手柄 | 停 Muse host，再 `net->ble->start` |

HAL `stop` 会 kill 约定进程名（含 `nimble_hogp`、建议 Muse 进程名如 `muse_pair` 加入同一列表）。

### 6.5 不要做的

- 调用已删除的 `net->wifi->ble`
- `CONFIG_BLE_STACK=bluez` 或 `CONFIG_BLE_TRANSPORT=hci_kernel`（Nova 无此 HCI）
- 在 HAL/`ble_start` 里拉起 Muse 进程
- 与 emu 同时打开 `/dev/atbm_ioctl`

### 6.6 落地缺口（应用仍需实现）

当前仓库 **没有** Nova Muse 应用包；本文只规定调用形状。实现时建议独立目录（例如 `application/packages/tablet/muse/`），链接 `libnimble`，进程名纳入 HAL kill 列表。

---

## 7. 未做（非上层入口）

| 项 | 说明 |
|---|---|
| `emu/atbm_ble` ioctl 实现 | 仍在应用目录；目标迁入 HAL |
| nes/gba `menu_pair.c` | 非 Nova 主 UI |
| Muse / 配网 host | **未实现**；Nova 调用形状见 §6 |
| 其它厂 `vendor_*` backend | 未实现 |
| 独立 `hardware/ble` 模块 | 现实现挂在 `network/wifi/ble_hw.c` |

---

## 8. 互斥

同一控制器同一时刻一个 host。`ble->stop` 可 kill 约定进程名，**不** `rmmod` combo WiFi ko。

---

**一句话：** 上层只认 `net->ble`；米家与 Nova emu 配对页已直接调用；`wifi->ble` 已从 Framework 和应用删除。
