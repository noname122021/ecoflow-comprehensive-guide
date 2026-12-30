# Advanced EcoFlow Configuration & Hacks

This guide covers advanced usage, Home Assistant automation, external charging efficiency, generation-accurate hardware resets, BMS calibration caveats, and internal service interfaces.

---

## 🤖 Home Assistant Automation: Solar Excess Charging
Maximize your solar investment by only charging your EcoFlow when you have *excess* solar power, instead of pulling from the grid.

### The Logic
1.  **Monitor**: Read your Home Energy Meter (e.g., Shelly EM, Emporia Vue) to see "Grid Export".
2.  **Trigger**: If Export > 300W for > 1 min -> Start EcoFlow Charging.
3.  **Control**:
    *   **Method A (Smart Plug)**: Turn ON a smart plug powering the EcoFlow AC input.
    *   **Method B (Cloud MQTT via `tolwi/hassio-ecoflow-cloud`)**: Dynamically adjust the AC charging power entity (e.g., `number.ecoflow_delta_max_ac_charging_power`) using the Consumer App login flow.

        > [!WARNING]
        > **Developer Public API Error `1006`:** If you configure `tolwi/hassio-ecoflow-cloud` with Official Developer Open API keys (`accessKey`/`secretKey`), models such as **River 2 (`R601`)** and **Delta 3 1500 (`D361`)** frequently fail with API error **`1006`**. Use the Consumer App credential flow or switch to local BLE instead.
    *   **Method C (Local BLE via `rabits/ha-ef-ble`)**: Control charging power and AC/DC switches directly over Bluetooth Low Energy with **no cloud dependency** and no Developer API key limits.

### Example Automation (YAML — `tolwi/hassio-ecoflow-cloud`)
```yaml
alias: EcoFlow Solar Excess Charge
trigger:
  - platform: numeric_state
    entity_id: sensor.grid_power
    below: -300  # Negative value usually means export
    for: "00:01:00"
action:
  - service: switch.turn_on
    target:
      entity_id: switch.ecoflow_ac_input
  - service: number.set_value
    target:
      entity_id: number.ecoflow_delta_max_ac_charging_power
    data:
      value: 400
```

---

## ⚡ External LFP Charging Efficiency (8A vs 4A/6A on XT60)
When topping up a DELTA 2 (or similar EcoFlow station) from an external 12V/24V LiFePO4 battery via the XT60 solar/car port, set the car/DC input current limit to **8A** rather than 4A or 6A:
*   **Why 8A is much more efficient**: While turned on, the station's internal controllers, BMS, screen, and Wi-Fi/BLE radio consume a fixed **~15–25 W** standby overhead regardless of charge rate. At 4A on a 12V LFP (~50 W input), ~20 W is lost to overhead—leaving only ~30 W for the battery (50–60% system efficiency). At **8A** (~100 W on 12V, or ~200 W on a 24V 8S LFP), the fixed overhead becomes a much smaller fraction of input power, far outweighing the ~3.2 W of cable loss.
*   **Battery & Cable Health**: For typical external LFP packs, 4–8A is a gentle 0.05–0.1C rate. Use at least **14 AWG (2.5 mm²)** cable on the XT60 lead; a properly crimped/soldered XT60 connector should stay cool or barely warm at 8A (excessive heat indicates a poor contact). See [Cables & Pinouts](./hardware/CABLES.md) for XT60/XT60i pinout details.

---

## 🔁 Hard Resets & Key Combinations
EcoFlow devices lack a visual service menu and rely on specific button combinations—which differ significantly between generations.

> [!IMPORTANT]
> **RIVER 2 / RIVER 2 Max / RIVER 2 Pro Have NO IoT Reset Button:**
> *   There is **no `IOT RESET` button**, **no reset pinhole**, and **no `EcoFlow_XXXX` Wi-Fi hotspot mode** on the RIVER 2 series.
> *   BLE and Wi-Fi onboarding activate **automatically** whenever the station is powered on.
> *   Holding the **AC button for 10 seconds** toggles **50 Hz / 60 Hz** output frequency—it is **not** a factory or network reset.
> *   To power off or cold-restart a RIVER 2 unit, unplug all charging/output cables and **long-press the Main Power button for ~3 seconds**.

| Action | Target Models | Key Combination / Procedure | Effect |
| :--- | :--- | :--- | :--- |
| **Cold Reboot / BMS-LCD Reset** | DELTA Max, DELTA 2, DELTA Pro (Gen 1/2) | Unplug **all** inputs/outputs; hold **Main Power button for 10–15 s** | Cold reboot of BMS and LCD communication |
| **Power Off / Restart** | RIVER 2 / 2 Max / 2 Pro | Unplug charging cables; hold **Main Power button for ~3 s** | Clean power-down / restart; BLE & Wi-Fi re-enable on boot |
| **IoT / Network Reset** | DELTA 2, DELTA Max, DELTA Pro (units with dedicated IoT button) | Hold **IoT / Pair button for 3–10 s** until Wi-Fi icon flashes | Clears Wi-Fi pairing state and re-enters onboarding |
| **AC Frequency Toggle (50/60 Hz)** | RIVER 2 series (and select DELTA models) | Hold **AC Power button for 10 s** | Switches inverter between 50 Hz and 60 Hz (**not a reset**) |
| **Gen-1 River Pro Reset** | **Gen-1 RIVER Pro only** | Unplug unit; hold **LED Light button + DC button** simultaneously for **10 s** | Hard reset on legacy Gen-1 RIVER Pro |

> [!CAUTION]
> **1-to-1 Cloud & BLE Account Binding:**
> Hardware button resets and power cycles **do NOT unbind** a station from an existing EcoFlow account. EcoFlow enforces strict 1-to-1 cloud/BLE ownership binding—if you bought a used unit that is still linked, the previous owner must **Unlink** it in the EcoFlow app (or you must provide proof of purchase to EcoFlow Support).

---

## 🔋 BMS Calibration & Cell Imbalance Warning

### Standard SoC Calibration ("Drain & Fill")
If your station's State of Charge (SoC) percentage drifts gradually over many partial cycles:
1.  Charge to **100%** uninterrupted until input power drops to `0 W`.
2.  Discharge to **0%** until the station shuts off.
3.  Wait **~2 hours** for thermal and voltage normalization.
4.  Charge uninterrupted back to **100%**.

### Critical Warnings
> [!CAUTION]
> **0% Vampire-Draw Warning (`10–30 mA` Standby Drain):**
> EcoFlow stations have no physical main battery disconnect switch; the BMS standby regulator continuously draws **10–30 mA** directly from the battery pack even when powered "off". Leaving a station sitting at **0%** after a calibration run or blackout can drain cells below **`2000 mV`**, triggering a **Permanent Fault** in the BMS and causing irreversible copper dissolution/dendrites in **NCM** packs (turning the unit into a brick). **Always recharge promptly after hitting 0%**, and set a `10–15%` minimum discharge reserve (`minDsgSoc`) for storage.

*   **Do Not Confuse 14S Cell Imbalance with SoC Drift**: On aging 14S NCM packs (such as DELTA Max 1600), if the screen still shows ~80–85% and the station shuts down instantly under load or refuses to charge, recalibrating SoC will **not** fix it. One parallel cell group has dropped below the ~2.8 V UVP threshold and requires physical balance-header measurement and manual cell recovery. See [BMS & Firmware Reverse Engineering](./hardware/BMS_FIRMWARE_RE.md) for details on the `2000 mV` permanent fault lockouts, standby power architecture, and AFE diagnostics.

---

## 🔒 Service Ports & Internal Debug Interfaces
*   **External USB-C / Micro-USB Service Port**: Most units include a recessed USB-C or Micro-USB port behind a plastic flap (often near the handle or under a top cover on older units) used for factory firmware flashing with proprietary tools.
*   **Internal Board SWD Headers**: Main BMS and control PCBs expose standard 4-pin **SWD (`3V3 / SWDIO / SWCLK / GND`)** programming/debug pads (on GD32/STM32-based boards such as `MR310` and `MR330`) for direct J-Link / ST-Link readout when RDP is disabled.
*   **Internal `DRV_UART0` (`ucProbe` Debug Shell)**: Inverter and PD control boards (e.g., `GD32F303`) expose an internal UART (`DRV_UART0`) hosting an embedded **Percepio `ucProbe` + command shell** (activated via `param_item_en_shell = 1`) alongside the inter-board `AA02` UART bus. See [BMS & Firmware Reverse Engineering](./hardware/BMS_FIRMWARE_RE.md) for pinouts and memory maps.
