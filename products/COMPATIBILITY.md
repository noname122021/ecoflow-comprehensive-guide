# EcoFlow Compatibility & Interoperability Matrix

This document defines what connects to what within the EcoFlow ecosystem.

## 🔋 Extra Battery (EB) Compatibility

Can I plug a battery from `Model X` into `Model Y`?

| Main Unit | Compatible Extra Batteries | Notes |
| :--- | :--- | :--- |
| **Delta 2** | Delta 2 EB, Delta 2 Max EB | Can technically use Delta Max EB (Capacity display might be buggy). |
| **Delta 2 Max** | Delta 2 Max EB, Delta 2 EB, Delta Max EB | Highly versatile. Treats Delta 2 EB as a generic expansion. |
| **Delta Max** | Delta Max EB, Delta 2 Max EB (Limited support) | **Delta Max 1600** is incompatible with Delta 2 EB due to discharge rate (1C) risks. |
| **Delta Pro** | Delta Pro EB | **Proprietary Voltage**. Cannot use generic Delta batteries. |
| **Delta Pro 3** | Delta Pro 3 EB, Delta Pro EB (with adapter) | Backwards compatible with original Pro batteries. |
| **Delta 3 / Delta 3 Plus** | Delta 3 EB, Delta 2 EB, Delta 2 Max EB, **Delta 3 Max Plus EB¹ / Pro 3 EB¹** | ¹ *Standard Delta 3 / 3 Plus use a 2-pin XT150 port; 4-pin EBs require the ~$250+ adapter chain. See [Delta 3 Incompatibility Trap](../hardware/DELTA3_MAX_PLUS_TRAP.md).* |
| **Delta 3 Max / Max Plus** | Delta 3 Max / Max Plus EB (4-pin), Delta Pro 3 EB | Uses the newer 4-pin EB interface; see [Delta 3 Incompatibility Trap](../hardware/DELTA3_MAX_PLUS_TRAP.md). |
| **River 2 Series**| NONE | River 2 series units are **not** expandable (sealed). |
| **River Pro (Old)**| River Pro EB | Dedicated cable required. |

> **Hack Note**: See the [Extra Battery Guide](../hardware/EXTRA_BATTERY.md) for how to bypass these limits using the "Resistor Hack" to connect generic 48V batteries to **Delta 2 / Delta Max** ports.
>
> **The "Bridge" Solution (2-Pin vs. 4-Pin Trap)**: **DELTA 3 / DELTA 3 Plus** stations use a 2-pin XT150 Extra Battery port, whereas the **DELTA 3 Max Plus EB** and **DELTA Pro 3 EB** use a 4-pin connector. To connect a **4-pin Extra Battery** to a 2-pin **Delta 3 / Delta 3 Plus** (or Delta 2/Max), you need the ~$250+ adapter chain:
> `4-pin EB (DP3 / D3 Max Plus)` -> `EB Cable` -> `Smart Generator Adapter` -> `XT150 Cable` -> `Main Unit`.
> See [Delta 3 Incompatibility Trap](../hardware/DELTA3_MAX_PLUS_TRAP.md) for full details and DIY activation options.
>
> **Power Kit Batteries (2kWh / 5kWh)**: These are **NOT** directly compatible with Delta/River units via a simple cable. They require the **Power Hub** OR the **LFP Battery Polarity Adapter** (making them a generic 48V source, which then requires the Resistor Hack to feed a Delta unit).

## ☀️ Solar Panel Compatibility

Can I use Solar Panel X with Power Station Y?

**Rule of Thumb:**
1.  **Voltage (Voc)**: Must be **BELOW** the Power Station's limit. (Exceeding Voc = Instant Damage).
2.  **Amperage (Imp)**: Can be higher (Station will just clip it).
3.  **Connector**: Most Panels are MC4. EcoFlow is XT60/XT60i. Use an adapter.

### Input Limits Table

| Unit | Max Voltage (Voc) | Max Input (W) | Connector |
| :--- | :--- | :--- | :--- |
| **River 2** | 30V | 110W | XT60 |
| **River 2 Max** | 50V | 220W | XT60 |
| **River 2 Pro** | 50V | 220W | XT60 |
| **Delta Mini** | 75V | 300W | XT60 |
| **Delta (OG)** | 65V | 400W | XT60 |
| **Delta 2** | 60V | 500W | XT60i |
| **Delta Max** | 100V | 800W (Dual Port) | XT60i |
| **Delta 2 Max** | 60V (x2 Ports) | 1000W (500W x2) | XT60i |
| **Delta Pro** | 150V | 1600W | XT60i (High Voltage) |

## 🔌 Charging & Grid-Tie Accessories

| Main Unit | **PowerStream** (Microinverter) | **Alternator Charger** (800W) | Notes |
| :--- | :--- | :--- | :--- |
| **Delta Pro 3** | ✅ | ✅ | Alt Charger needs adapter. |
| **Delta 3 / Delta 3 Plus** | ✅ | ✅ | Direct XT150 connection. |
| **Delta 3 Max / Max Plus** | ✅ | ✅ | 4-pin EB port (verify cable/adapter). |
| **Delta Pro** | ✅ | ✅ (Needs Adapter) | PowerStream needs BKW-DeltaPro cable. STREAM Micro connects via standard MC4/Grid. |
| **Delta 2 Max** | ✅ | ✅ (Direct XT150) | Best match for Alternator Charger (Fast charge). |
| **Delta 2** | ✅ | ✅ (Direct XT150) | |
| **Delta Max** | ✅ | ✅ (Direct XT150) | |
| **River 2 Series**| ✅ | ✅ (Via XT60 adapter) | Alt Charger output (800W) might exceed River input limits! Check specs. |
| **STREAM Ultra** | ✅ (Integrated)| ❌ | All-in-one unit. Can connect to additional DELTA batteries. |

## ⚙️ Smart Generator Compatibility

*   **Smart Generator (Dual Fuel)**:
    *   **Direct Connect**: Works efficiently with Delta Pro & Delta Max / 2 Max via the Extra Battery Port.
    *   **Auto-Start**: Only works if connected via the dedicated cable which passes data.
    *   **Generic Use**: Can charge ANY station via the AC outlet on the generator (inefficient conversion).

---

## 💻 Software / Protocol Compatibility

| Device | Bluetooth | Wi-Fi | Matter/HomeKit | Cloud / Local Transport |
| :--- | :--- | :--- | :--- | :--- |
| **Delta (OG)** | ❌ | ❌ | ❌ | None (Offline only) |
| **River (OG)** | ❌ | ✅ | ❌ | Legacy Gen-1 TCP (`6500`) |
| **Delta 2 / Max** | ✅ | ✅ | ❌ | Cloud MQTT (`8883`) + Local BLE |
| **Delta Pro** | ✅ | ✅ | ❌ | Cloud MQTT (`8883`) + Local BLE |
| **River 2 (All)** | ✅ | ✅ | ❌ | Cloud MQTT (`8883`) + Local BLE |
| **Delta 3 / River 3** | ✅ | ✅ | ❌ | Cloud MQTT (`8883`) + Local BLE |
| **Delta Pro 3** | ✅ | ✅ | ✅ (Some regions) | Cloud MQTT (`8883`) + Local BLE (Type 7) |
| **PowerStream** | ✅ | ✅ | ✅ (Plug Integration) | Cloud MQTT (`8883`) + Local BLE |
| **STREAM Micro** | ✅ | ✅ | ✅ (OASIS AI) | Cloud MQTT (`8883`) + Local BLE |
| **STREAM Ultra** | ✅ | ✅ | ✅ (OASIS AI) | Cloud MQTT (`8883`) + Local BLE |
| **Alternator Chg** | ✅ | ✅ | ❌ | Cloud MQTT (`8883`) + Local BLE |

> **Home Assistant & Protocol Integrations**: For cloud/MQTT integration across EcoFlow devices, use [`tolwi/hassio-ecoflow-cloud`](https://github.com/tolwi/hassio-ecoflow-cloud) (Cloud). For local Bluetooth Low Energy control on supported models, see [`rabits/ha-ef-ble`](https://github.com/rabits/ha-ef-ble) (BLE). For packet/protocol internals, see [Software Protocols](../software/PROTOCOLS.md).

