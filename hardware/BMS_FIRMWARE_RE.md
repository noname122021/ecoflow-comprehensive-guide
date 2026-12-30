# EcoFlow BMS & Inverter Firmware Reverse Engineering

Technical reference covering firmware dumps, MCU architectures, AFE registers, memory maps, and hardware modification notes across **Delta Max 1600 (`MR310`)**, **Delta 2 (`EFD330`)**, **Delta 2 Max (`EFD350`)**, and **Delta 3 Plus**.

> [!CAUTION]
> **HIGH VOLTAGE & FIRMWARE BRICK RISK**: Working inside EcoFlow units exposes lethal AC/DC voltages (up to 60V+ DC / 400V+ DC bus / 230V AC). Always verify exact MCU part numbers and read-out protection (`RDP`) status before reading or flashing Flash memory. Incorrect firmware patches or unverified checksums can permanently brick a control board.

---

## 1. Delta Max 1600 (`MR310`) 4-MCU Architecture & `AA02` Protocol

Disassembly of real Delta Max 1600 firmware dumps reveals four independent GigaDevice ARM MCUs communicating over EcoFlow's proprietary **`AA02` UART protocol** (addressed frames with **CRC16 Modbus** and **XOR-obfuscated payload**):

```text
┌───────────────┐   UART / AA02   ┌───────────────────────────┐
│  LCD / IoT    │◄───────────────►│  Inverter / PD Board      │
│  GD32F105     │                 │  GD32F303RCT6             │
│  128 KB Flash │                 │  "MR310-INV-F303" (256KB) │
│  Wi-Fi / BLE  │                 │  PID Inv, PFC, LLC,       │
└───────────────┘                 │  ucProbe shell (DRV_UART0)│
                                  └─────────────┬─────────────┘
                                                │ UART (BMS_LINK_ID)
┌───────────────┐                 ┌─────────────▼─────────────┐
│  MPPT / DC-DC │                 │  BMS                      │
│  GD32F103     │                 │  GD32F305RBT6 (128KB)     │
│  "MR310-MPPT- │                 │  "MR310-BMS-F305"         │
│   F103" 256KB │                 │  (or GD32C103RBT6 on      │
└───────────────┘                 │   MR310-UV-BMS-V2.0.3)    │
                                  └───────────────────────────┘
```

### MCU Inventory & Board Identifiers

| Subsystem | MCU | Board ID | Flash | Verified Dump Version / Notes |
| :--- | :--- | :--- | ---: | :--- |
| **LCD / UI / IoT** | `GD32F105` | `MR310-DELTA MAX-PD` | 128 KB | `v1.1.6.21` (Aug 2022). Hosts Wi-Fi (`wifi_mod.c`, `PARSER_WIFI_AT_LINK_ID`, AT commands `AT+SETSSID=`, `AT+SETPSW=`, `AT+RST`, `AT+STAINFO`, `AT+STASTATUS`) and BLE (`BLE_LINK_ID`, `ble_dbg_mode`). Acts as UI/App Master. |
| **Inverter / PD** | `GD32F303RCT6` | `MR310-INV-F303` | 256 KB | `v1.1.3.37` (Aug 2023). Runs PID inverter, PFC, LLC converter, and `DRV_UART0` Percepio `ucProbe` debug shell. |
| **BMS** | `GD32F305RBT6` | `MR310-BMS-F305` | 128 KB | `V1.0.0.1` (Apr 22 2022) / `v1.1.4.35` (Nov 2023), 127 KB used, STM32F103RB pin/code-compatible, TI `BQ76940` AFE. |
| **BMS (Alt Rev)** | `GD32C103RBT6` | `MR310-UV-BMS-V2.0.3` | — | Hardware revision variant using `GD32C103RBT6` instead of `GD32F305`. Always inspect chip markings before flashing. |
| **MPPT / DC-DC** | `GD32F103` | `MR310-MPPT-F103` | 256 KB | `v2.0.2.31` (Feb 2023). Solar MPPT & DC-DC stage (`delta_max_dcdc.bin`). |

### `AA02` Inter-MCU Link Addresses
*   `PC_LINK_ID` — External debugger / PC host
*   `PD_LINK_ID` — Power distribution / inverter board
*   `BMS_LINK_ID` — Primary internal BMS
*   `BMS_2_LINK_ID` — Extra Battery port (**3.3V TTL UART** on Delta Max 1600)
*   `IOT_LINK_ID` — Wi-Fi / BLE module
*   `DBG_LINK_ID` — Debug port

> [!NOTE]
> **Master / BMS Dependency**: Although the `GD32F105` display board is the UI/mobile-app Master, without valid BMS packets (`show_info.f32_master_bms_soc`, `ef_state.stbms_info.allow_chg_flag`) it reports `0%` SoC, flags a battery error, locks out app outlet controls, and shuts the station down.

### Hybrid SoC Estimation (BMS)
The BMS uses a **coulomb counter + OCV rest correction** algorithm:
1.  **Coulomb Counter**: Integrates current via the shunt and AFE (`chg_cnt`, `SOC_DAT.full_cap`, `SOC_DAT.remain_cap`).
2.  **OCV Rest Correction**: When idle, cell voltages are compared against the OCV lookup table (`ocv_act`, `remain_cap_adj`) to trim accumulated coulomb drift.
3.  **Top/Bottom Anchors**: Reaching the upper or lower cell voltage cutoffs forces SoC to `100%` or `0%`.

---

## 2. Inverter `DRV_UART0` Percepio `ucProbe` Debug Shell

`MR310-INV-F303` (`GD32F303RCT6`) — as well as the LCD and MPPT/DC-DC binaries — embeds a Percepio **`ucProbe`** telemetry interface and text debug shell on **`DRV_UART0`**.

### Activating & Using the Shell
1.  Connect to `DRV_UART0` using Percepio `ucProbe` and set **`param_item_en_shell = 1`**.
2.  Once enabled, the UART exposes an interactive CLI:
    *   `help` — List available commands
    *   `list_links` (`ls_links`) — Show active `AA02` links
    *   `list_action` (`ls_action`) — Show registered packet/action handlers

### Key Readable / Writable Parameters

| Parameter / Symbol | Type | Purpose |
| :--- | :--- | :--- |
| `ef_state.f32bat_v` | `float32` | Battery voltage (read) |
| `ef_state.f32bat_curr` | `float32` | Battery current (read) |
| `ef_state.f32bus_volt` | `float32` | High-voltage DC bus voltage |
| `ef_state.stbms_info.allow_chg_flag` | `bool` | Charge permission flag |
| `ef_state.u8err_code` | `uint8` | Active error code |
| `INV_VOL_TAG` | `float32` | Target AC inverter output voltage |
| `LLC_VOLT_TAG` | `float32` | LLC converter voltage setpoint |
| `XCHG_MODE` | `enum` | X-Stream AC charging mode |
| `param_item_XBOOST_EN` | `bool` | X-Boost enable |
| `param_item_APP_CHG_PWR_CFG_FAST` | `float` | Fast AC charging power setpoint |
| `param_item_INV_VOL_KP/KI/KD` | `float` | Inverter voltage PID gains |
| `param_item_PFC_*` | `float` | PFC stage control parameters |
| `param_item_en_shell` | `bool` | Debug shell activation (`1` = enabled) |

> [!TIP]
> You can also control parameters live via `AA02` packets on `PC_LINK_ID` / `IOT_LINK_ID` without modifying inverter firmware: `CMD_ID_AC_OUT`, `CMD_ID_SET_AC_AUTO_ON`, `CMD_ID_SET_AC_CHG_MODE`, `CMD_ID_SET_INV_MODE`, `CMD_ID_WORK_MODE`, `CMD_ID_STAND_BY`, and `CMD_ID_WR_PARAM_ITEM` / `RD_PARAM_ITEM` (`FAN_DUTY_SET`, `FAN_COOL_ST_EN`, `APP_CHG_PWR_CFG_FAST`, `APP_CHG_PWR_CFG_SLOW`, `QUIETCHG_EN`, `XBOOST_EN`). On the LCD board (`IOT_LINK_ID` / `BLE_LINK_ID`), `DC_CONFIG`, `PD_CAR_CONFIG`, `QUIET_MODE_CONFIG`, `LCD_CONFIG`, `STAND_BY`, `SHUTDOWN_CONFIG`, `STATUS_PUSH`, and `GET_SYS_PARAMS` are exposed.

---

## 3. Delta Max BMS (`v1.1.4.35`) Reverse-Engineering Report

**Target Image:** `delta_max_bms_gd32f305_v1.1.4.35.bin` (131,072 bytes, ARM Cortex-M4 / Thumb-2, Flash base `0x08000000`, board `MR310-BMS-F305`).

### Flash Memory Map (`0x08000000 – 0x0801FFFF`)

| Flash Range | Section | Details |
| :--- | :--- | :--- |
| `0x08000000 – 0x08005FFF` | **Bootloader** | Initial SP `0x200041D8`, Reset `0x08000169` (`LD_S_CHECK` → `LD_S_UPDATE_IDLE` → `LD_S_UPDATE_TRANS` → `LD_S_GOTO_APP`) |
| `0x08006000 – 0x080063FF` | **App Header (1 KB)** | Version metadata and dual checksums |
| `0x08006400 – 0x0801D9FF` | **App Code & Rodata** | Length `0x17600` (95,744 B), SP `0x20007B68`, Reset `0x08006569` |
| `0x0801E000 – 0x0801E3FF` | **`boot_cfg`** | Pointer to app header `0x08006000` and bootloader state flags |
| `0x0801F000 – 0x0801F3FF` | **`app_cfg`** | Persisted SoC (`+0x00`: `93.571f`), `full_cap` (`+0x04`: `39200.0f` mAh), etc. |
| `0x0801FC00 – 0x0801FFFF` | **`product_info` / HW** | 8 bytes hardware metadata (`5f 2d 01 01 0d 02 01 01`) |

### Verified Dual 32-bit Additive Checksums
Any modification inside `0x08006400..0x0801D9FF` requires recalculating **two** 32-bit unsigned byte-sum checksums in the `0x08006000` header (100% verified against the stock binary):

1.  **`0x0800601C` (`app_checksum`)**:
    `sum(data[0x6400 : 0x6400 + 0x17600]) & 0xFFFFFFFF` (stock value: `0x0090C9B3`)
2.  **`0x08006000` (`hdr_checksum`)**:
    `sum(data[0x6004 : 0x6000 + 0xD8]) & 0xFFFFFFFF` (stock value: `0x00000DA9`; length `0xD8` is stored at `0x0800600C`)

### Reverse-Engineered BMS Data Structures
```c
struct BMS_BASE_DAT {
    uint16_t the_hi_cell_vol;   // Highest cell voltage (mV)
    uint16_t the_low_cell_vol;  // Lowest cell voltage (mV)
    float    bat_vol;           // Total pack voltage (V)
    float    amp_val;           // Pack current (A)
    uint8_t  chg_dsg_mos_state; // CHG/DSG MOSFET state
};

struct SOC_DAT {
    uint32_t full_cap;          // Full capacity (mAh)
    uint32_t remain_cap;        // Remaining capacity (mAh)
    uint8_t  soc;               // State of charge (%)
};

struct EMS_CHG_PTL_OUT_DAT {
    bool     charger_enable_cmd;
    uint16_t req_charger_amp;   // Requested charge current (mA)
};
```

### `BQ76940` AFE Driver (`I2C0`, CRC8 Enabled)
Disassembly of `I2C0` (`0x40005400`) identifies a Texas Instruments **`BQ76940`** AFE with **CRC8 enabled** (`BQ7694003` / `BQ7694006`):
*   `0x08006E60` (`i2c_read_retry`) / `0x08006E90` (`i2c_write_retry`) — up to 3 retries (`0x08009580` / `0x08009724`).
*   `0x08017DE4` (`bq76940_read`) / `0x08017E68` (`bq76940_write`) — **8-bit I2C address `0x10` (7-bit `0x08`)**, verifying/generating per-byte CRC8 (`0x08008A58`).

| `BQ76940` Reg | Name | Firmware Address | Function & Verified Values |
| :--- | :--- | :--- | :--- |
| `0x00` | `SYS_STAT` | `0x0800C7A0..0x0800C832` | Clears fault latches (`0xFF`, `0x01` OCD, `0x02` SCD, `0x04` OV, `0x08` UV) |
| `0x01..0x03` | `CELLBAL1..3` | `0x0801A1EE..0x0801A206` | Passive cell balancing switches |
| `0x04` | `SYS_CTRL1` | `0x08017644` | `SHIP` mode sequence (`0x18` → `0x19` → `0x1A`) |
| `0x05` | `SYS_CTRL2` | `0x0800C844`, `0x08014604` | Controls `CHG_ON` / `DSG_ON` MOSFETs (`SYS_CTRL2 & 0x03`) |
| `0x09` | `OV_TRIP` | `0x0800A664` (`0x0800A678`) | Programs hardware OV trip to **`4225 mV`** (`movw r3, #4225` / `0x1081`), sanity-checked (`abs(0xb1 - reg) < 16`) |
| `0x0A` | `UV_TRIP` | `0x0800A6DA` (`0x0800A6EE`) | Programs hardware UV trip to **`2950 mV`** (`movw r3, #2950` / `0x0b86`), sanity-checked (`abs(0xe5 - reg) < 16`) |
| `0x2A` | `BAT_HI/LO` | `0x08014470` | Reads total pack voltage |
| `0x50, 0x51, 0x59` | `ADCGAIN1/OFFSET/GAIN2` | `0x08014394..0x080143CA` | Factory ADC calibration (`365 + gain`) |

### Why a 14× Resistor Divider + 10 kΩ NTC Dummies Are Required
Testing or running the Delta Max BMS without a physical 14S cell harness produces `0V` on power terminals (and a brief `0.6V` pulse across MOSFET body diodes when pressing Reset):
1.  **Hardware `UVP` Comparator**: The `BQ76940` has an un-bypassable hardware UV comparator (minimum possible `UV_TRIP = 0x00` ≈ `1.58V`/channel). With `0V` on `VC1..VC15`, the AFE reports `UVP` + `Cell Open-Wire` and **hardware-resets `DSG_ON`**, regardless of MCU firmware.
2.  **Internal Group Power Rails**: The AFE's three internal sub-blocks (`VC5X`, `VC10X`, `BAT`) draw operating power directly from sense taps `VC5`, `VC10`, and `VC15`.
3.  **Bench Test Rig**: Wire **14 equal resistors** (`500 Ω – 1 kΩ`, `0.25–0.5W`) in series across a `50–51V` bench supply (`~200 mA` current limit) to feed 15 taps (`~3.6V`/channel), plus **`10 kΩ` resistors** on the NTC pins (simulating `25 °C`). This brings up the `13.7V / 5V / 3.3V` rails, clears LED fault blinking, and allows SWD inspection (MOSFETs still require `BMS_KEY` and display/inverter bus comms to latch on).
4.  **16S LFP Conversion Divider**: Use `14 × 10 kΩ` (`0805`/`0603`) across `BATT+`/`BATT-` (`~0.36 mA` draw at `51.2V`, `< 0.02W`) plus `10 kΩ` NTC dummies (or a real NTC mounted to the external LFP pack).

### The 10 Permanent Fault Lockouts (`FUN_08008af8`)
Ghidra 12.2 decompilation of `FUN_08008af8` identifies 10 Permanent Fault conditions (each with a **10-second** persistence timer) that permanently lock the BMS:
*   **#1**: `max_cell >= 4300 mV`
*   **#2**: `min_cell <= 2000 mV` (primary cause of "bricked" BMS after deep discharge)
*   **#3 / #4**: `cell_temp >= 90 °C` / `<= -40 °C`
*   **#5 / #6**: `mos_temp >= 120 °C` / `<= -40 °C`
*   **#7**: `max_cell - min_cell >= 2000 mV`
*   **#8 / #9 / #10**: Current flowing while MOSFETs are open (`MOS == 0` and `|I| > 4..10 A` — detects welded/shorted FETs)

On a `14 × 10 kΩ` divider + `10 kΩ` NTCs with a `ZMM100-BP2` (`40.0–57.6V`), none of these 10 lockouts trigger.

### Verified 16S LFP (`ZMM100-BP2`) Patch Addresses (`v1.1.4.35`)
On a 14-resistor divider across a 16S LFP pack (`40.0–57.6V`), each virtual `BQ76940` channel sees `57.0V / 14 = 4071 mV` (top), `51.2V / 14 = 3657 mV` (nominal), and `41.6V / 14 = 2971 mV` (2.60V/cell LFP cutoff):

| Flash Address | Original Instruction / Data | Purpose | Recommended 16S LFP (`ZMM100-BP2`) Patch |
| :--- | :--- | :--- | :--- |
| `0x0800FCAC` | `movw r0, #58500` (`f24e 4084`) | `FUN_0800fc98` (`set_inv_chg_vol`) target charge voltage | **`56800` or `57000` mV** (headroom below 57.6V OVP) |
| `0x08010010` | `movw r2, #58800` (`f24e 52b0`) | `get_bat_vol_clamped()` upper clamp | Keep `58800` or lower to `57600` |
| `0x08010058` | `movw r1, #58800` (`f24e 51b0`) | `FUN_08010044` (`get_req_chg_vol`, `clamp(bat_vol + 3500, 42000, 58800)`) | **`56800` or `57000` mV** |
| `0x0801819E`, `0x08018636`, `0x08018DD2` | `movw r1, #4140` (`f241 012c`) | `FUN_080180fc` / `FUN_08018584` 100% CV reset threshold (`4140 × 14 = 57.96V`) | **`4050` mV** (`4050 × 14 = 56.70V`) |
| `0x0800A678` | `movw r3, #4225` (`f241 0381`) | Hardware `BQ76940 OV_TRIP` (`FUN_0800a664`) | Leave at `4225` (`4071 mV < 4225 mV`, sanity-checked) |
| `0x0800A6EE` | `movw r3, #2950` (`f640 3386`) | Hardware `BQ76940 UV_TRIP` (`FUN_0800a6da`) | Leave at `2950` (`2950 × 14 = 41.3V` = 2.58V/cell LFP) |
| `0x0800AC9A` / `0x0800ACA4` | `movw r1, #43400` / `#58800` | `EMS_PARA_DATA.para_vol_min` / `para_vol_max` | `42000` / `57600` (if using Extra Battery port) |
| `0x08012EF0` | `movs r0, #1` | `ef_cell_wear_out` (`0x20002274`) setter called from `0x08012EDA` (`set_wear_out_disable_chg_flag` @ `0x080178B8`) | 2-byte patch to `movs r0, #0` (disables wear-out charge lock) |
| `0x0801AA38 – 0x0801AD57` | 100 pairs `(float mv, float soc)` (`3150.0f` 1% to `4145.0f` 100%) | Main cell OCV lookup table | Linearly interpolate from EcoFlow's factory 21-point LFP OCV table divided by `14` (`V_pack_16S_OCV / 14`) |
| `0x0801F004` | `39200.0f` (`app_cfg`) | Stored `full_cap` (mAh) | **`40000.0f`** (40 Ah for `ZMM100-BP2`) |

> [!TIP]
> Always check `RDP` status with an **ST-Link V2** (*Connect Under Reset* in `STM32CubeProgrammer`) and back up the original Flash image if `RDP == 0` before patching. Remember to update both `0x0800601C` and `0x08006000` checksums after any binary edit.

---

## 4. Practical Hybrid Path: 14S2P NCM Buffer + External `ZMM100-BP2` (16S2P LFP)

### Why Delta Max 1600 Blocks Native LFP Extra Batteries
Connecting a `ZMM100-BP2` (16S2P LFP, 2048 Wh) or Delta 2 EB directly to the Delta Max 1600 Extra Battery port fails for three reasons:
1.  **UART vs. CAN Physical Layer**: Delta Max `BMS_2_LINK_ID` is **3.3V TTL UART** (no CAN transceiver populated on the BMS PCB), whereas `ZMM100-BP2` and Delta 2 EB speak **1 Mbps CAN** (`Pin 1 = CAN-H`, `Pin 2 = CAN-L`, `120 Ω` termination).
2.  **Model Validation**: Firmware handlers (`rev_sub_bms_dat_act`, `app_log_bms_model`, `rev_is_ecological_bat_act`, `EMS_PARA_DATA.open_bms_idx`, `para_vol_min/max`) reject non-matching pack IDs and mismatched bus voltages.
3.  **Hardware Wakeup**: `ZMM100-BP2` terminals sit at `0V` until **Pin 4 and Pin 5** on its 8-pin signal connector are shorted (see [LFP Battery Adapter](../teardowns/LFP_ADAPTER.md)).

### The 14S2P NCM Buffer + External LFP Workaround (No Firmware Patching)
Because **14S NCM (`42.0–58.8V`)** closely overlaps **16S LFP (`40.0–57.6V`)**, you can keep the stock BMS happy without flashing firmware:
1.  **Screen & Build Internal 14S2P Buffer**: Select 28 surviving 18650 cells (even aged cells with `Ri = 60–70 mΩ` work, as ~98% of load current will come from the low-`Ri` external `ZMM100-BP2`). Charge candidates to `4.10–4.15V`, rest **2–5 days**, and reject any cell that drops `> 0.02–0.05V`. Balance all 14 groups within `≤ 0.01V` and connect to the stock BMS + NTCs.
2.  **Voltage Match & Precharge**: Match the `ZMM100-BP2` and internal buffer within **`ΔV ≤ 0.5–1.0V`** (or bridge initially through a **`10–50 Ω` precharge resistor**) before tying power leads onto the DC bus / Extra Battery port.
3.  **Pin 4–5 Wake Switch Sequencing**: Seat all high-current power cables **first**, then close a toggle switch across **Pin 4 and Pin 5** on the `ZMM100-BP2` 8-pin connector to enable output without connector arcing.
4.  **95% App Charge Cap**: Set the EcoFlow app max charge limit to **95%** (`~56.5–57.0V` cutoff) so the charger stops before tripping the `ZMM100-BP2` `57.6V` (`3.60V`/cell) OVP.

> [!NOTE]
> **Other Conversion Paths**:
> *   **14S LFP Internal Patch**: Replacing NCM cells with 14S LFP (`51.1V` max) requires patching BMS thresholds and OCV tables, and **cannot be paralleled** with a 16S `ZMM100-BP2` (`57.6V`).
> *   **ESP32 CAN-to-AA02 Bridge**: Replace the stock BMS entirely with an `ESP32` + `SN65HVD230` CAN transceiver translating `ZMM100` telemetry into `AA02` packets for the `GD32F105` LCD controller.

---

## 5. Vampire Standby Drain, Kill-Switch, XT30 Port & 14S Cell Recovery

### 10–30 mA Vampire Standby Drain & Brownout Bricks
EcoFlow Delta Max units have no physical high-voltage disconnect on the `51V` pack. The BMS standby buck stage (**`Q34` → `MP9487` → `13.7V` → `5V/3.3V` LDO**) stays wired across the battery continuously, drawing **10–30 mA** even when powered off.
*   If stored for 2–4 months after hitting `0%` SoC (`~3.0V`/cell), this standby draw drains NCM cells below `1.5V`, causing copper anode dissolution/dendrites and triggering `GD32` brownout Flash corruption or Permanent Fault `#2` (`<= 2000 mV`).
*   **Recommended Hardware Mods**:
    1.  **Kill-Switch (`2A / 100V DC` toggle)**: Splice in series with the `Q34` / `MP9487` standby input to cut storage leakage to `0 µA`.
    2.  **XT30 Service Port + External Reset**: Wire an `XT30` directly to `BATT+`/`BATT-` (bypassing BMS MOSFETs, properly fused) for safe low-current recovery charging if the pack drops below BMS startup voltage.
    3.  **App Limits**: Set `minDsgSoc` to **10–15%** and `Standby` auto-off to **30 min**.

### 14S Cell Imbalance Diagnosis & Physical Recovery
Cloud telemetry (`api.ecoflow.com` → `mqtt-e.ecoflow.com:8883`, `/app/device/property/<SN>`) cannot diagnose a tripped 14S pack: when one group drops below `~2.8V`, BMS `UVP` cuts power within seconds of boot before Wi-Fi associates (`pd.iconWifiState: 0`, `pd.wifiRssi: 0`), and even healthy units often return zeroed cell arrays unless actively polled while awake.
*   **Physical Diagnosis**: Open the unit and measure each pair across the **15-pin balance header** (Pins `1–2` = Cell 1, `2–3` = Cell 2, ..., `14–15` = Cell 14). Typically 12–13 groups sit at `4.05–4.10V` while one has sagged to `2.7–2.9V`.
*   **Recovery**: If the low group is still `≥ 2.5–3.0V`, bring it up to `~4.05V` directly at the balance header using a current-limited bench PSU or `TP4056`, then install a Wi-Fi active balancer (e.g., `JK` / `NEEY`) to prevent recurrence.

---

## 6. Factory 21-Point LFP OCV Table (Delta 2 / Delta 2 Max / Delta 3 Plus)

Analysis of Gen-2 and Gen-3 LFP BMS dumps reveals an **identical, byte-for-byte** 21-point OCV table (`uint16_t`, mV/cell, 5% SoC steps) at:
*   **Delta 2 BMS** (`delta2_bms_mr330_v2.11.2.37.bin`, `MR330-UV-BMS-V1.0.3`, 256 KB) `@ 0x0801F878`
*   **Delta 2 Max BMS** (`delta2max_bms_v2.1.1.34.bin`, `DELTA_PRO_BMS` base, 256 KB) `@ 0x080304E8`
*   **Delta 3 Plus BMS** (`delta3plus_bms_v2.1.1.60.bin`, 256 KB) `@ 0x08029630`

Factory hardware LFP cell limits in Delta 2 Max and Delta 3 Plus BMS: **`OV = 3750 mV`**, **`UV = 2500 mV`**.

| SoC | EcoFlow LFP OCV (mV/cell) | 16S Pack Voltage (V) | Equivalent on 14S Delta Max Divider (mV/ch) |
| ---: | ---: | ---: | ---: |
| 0% | 2779 | 44.46 | 3176.0 |
| 5% | 3199 | 51.18 | 3656.0 |
| 10% | 3208 | 51.33 | 3666.3 |
| 15% | 3233 | 51.73 | 3694.9 |
| 20% | 3258 | 52.13 | 3723.4 |
| 25% | 3273 | 52.37 | 3740.6 |
| 30% | 3285 | 52.56 | 3754.3 |
| 35% | 3289 | 52.62 | 3758.9 |
| 40% | 3290 | 52.64 | 3760.0 |
| 45% | 3291 | 52.66 | 3761.1 |
| 50% | 3293 | 52.69 | 3763.4 |
| 55% | 3296 | 52.74 | 3766.9 |
| 60% | 3310 | 52.96 | 3782.9 |
| 65% | 3326 | 53.22 | 3801.1 |
| 70% | 3329 | 53.26 | 3804.6 |
| 75% | 3330 | 53.28 | 3805.7 |
| 80% | 3331 | 53.30 | 3806.9 |
| 85% | 3332 | 53.31 | 3808.0 |
| 90% | 3333 | 53.33 | 3809.1 |
| 95% | 3334 | 53.34 | 3810.3 |
| 100% | 3384 | 54.14 | 3867.4 |

---

## 7. Delta 3 Plus Firmware Architecture Highlights (2025–2026)

Inspection of the Delta 3 Plus dump set (`delta3plus_bms_v2.1.1.60.bin` 256 KB, `delta3plus_inv_v1.2.1.39.bin` 256 KB, and `delta3plus_pd_ctrl_gd32f303_v1.2.2.61.bin` 512 KB) highlights major architectural upgrades over Gen-1/Gen-2:

1.  **`GD32F303` 512 KB PD Controller, DAB & 3-Domain Soft-Start** (`delta3plus_pd_ctrl_gd32f303_v1.2.2.61.bin`):
    *   Replaces the LLC stage with a **DAB (Dual Active Bridge)** (`g_DabPwmEnableFlg`).
    *   Implements three independent soft-start domains (`BAT_SOFTSTARTD3_TAG`, `BUS_SOFTSTARTD2_TAG`, `EXPS_SOFTSTARTD1_TAG`) and dual independent solar inputs (`PV1_DISABLE_FLAG`, `PV2_DISABLE_FLAG`).
2.  **Pulsed AC Inverter ECO Mode** (`delta3plus_inv_v1.2.1.39.bin`):
    *   Exposes `DBG_ACOUT_ECO_ONOFF_CMD`, `DBG_INV_ECO_Duty`, `DBG_INV_ECO_MODE_EXIT_CURR`, `DBG_INV_ECO_MODE_EXIT_POWER`, and `DBG_INV_ECO_MODE_EXIT_VOL_HV/LV`.
    *   At idle, the inverter enters a low-duty pulsed sleep mode and wakes immediately when load current or power crosses the exit threshold. *(On Delta Max 1600, a similar cyclic load saver for fridges can be emulated externally via `CMD_ID_AC_OUT`.)*
3.  **Dual-Loop X-Boost** (`delta3plus_inv_v1.2.1.39.bin`):
    *   Fast and standard power loops plus inner current control (`XBOOST_POWER_FAST_KP/KI`, `XBOOST_POWER_KP/KI`, `XBOOST_CURR_KP/KI`).
4.  **LFP BMS Enhancements** (`delta3plus_bms_v2.1.1.60.bin`):
    *   `SOC_DAT.low_amp_mode_flag` — dedicated SoC calculation path at low currents to curb coulomb drift on LFP's flat voltage plateau.
    *   **Dual CAN (`DRV_CAN0` / `DRV_CAN1`)**: `TASK_can_s_task_DRV_CAN0/1` and bus silent mode (`SSM_COMM_BUS_SILENT`).
    *   **A/B OTA & Event Black Box**: `SYS_APL_BACKUP_PART` redundant OTA partition and `bbox_record` fault event logger.

---

## Related Hardware Guides
*   [Extra Battery Port Hacking](./EXTRA_BATTERY.md)
*   [Cables & Pinouts](./CABLES.md)
*   [Internal Repair & Teardown Analysis](./REPAIR_TEARDOWN.md)
*   [LFP Battery Adapter & Termination](../teardowns/LFP_ADAPTER.md)
*   [Compatibility Matrix](../products/COMPATIBILITY.md)
