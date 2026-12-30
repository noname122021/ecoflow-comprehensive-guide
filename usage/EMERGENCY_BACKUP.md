# 🌑 Emergency Power & Blackout Strategy

This guide details how different EcoFlow ecosystems behave when the grid goes down. Not all "backup" devices share the same transfer speed or grid-forming behavior.

---

## 🧭 Which System Are You Using?

EcoFlow products fall into four distinct "Emergency Tiers".

### Tier 1: Portable Grab-and-Go (RIVER Series)
*   **Behavior**: Manual or small-appliance backup. When power drops, you power routers, laptops, or phones directly from the unit.
*   **Transfer Speed**:
    *   **RIVER 2 / RIVER 2 Max / RIVER 2 Pro**: **~30ms EPS** (Emergency Power Supply — **NOT** a true UPS). Desktop PCs and sensitive networking gear may reboot during transfer; fridges, lights, and laptops with batteries stay up.
    *   **RIVER 3**: **10ms UPS** switchover (suitable for most PCs, NAS units, and routers).
*   **Blackout Strategy**: Keep a **80–90% standby charge limit** for long-term battery health, and run a periodic **100% charge calibration** every few months so SoC remains accurate. Use **DC ports (USB-C / 12V)** whenever possible to avoid the ~7W AC inverter idle draw.

### Tier 2: Home Backup (DELTA Series)
*   **Behavior**: High-capacity units that can sit inline between wall AC and critical appliances.
*   **Transfer Speed**:
    *   **DELTA 2 / DELTA 2 Max / DELTA Pro**: **~30ms EPS** (NOT 10ms UPS). Many desktop PSUs with small hold-up capacitors can still reboot on a 30ms transfer—test before trusting it with a server.
    *   **DELTA 3 / DELTA 3 Plus**: **10ms UPS** switchover. Safe for gaming PCs, iMacs, and home servers.
*   **Blackout Strategy**: Enable **AC Always-On** in the app for critical loads (such as a CPAP), keeping in mind that leaving the AC inverter active burns ~15W/hour even with no load. Pair a **80–90% standby limit** with periodic 100% top-offs, and **recharge promptly after any blackout that drains the station to 0%** (the BMS draws a continuous **10–30 mA** vampire current even when turned off, which can over-discharge empty cells—especially NCM packs—if left at 0%).

### Tier 3: Solar-First / Balcony (PowerStream & STREAM Ultra)
*   **Behavior**: Grid-following systems. They **STOP** feeding your house wall wiring during a blackout due to mandatory anti-islanding safety rules.
*   **The Paradox**: You may have 2–10 kWh stored, yet your home wall outlets are dead.
*   **Blackout Strategy**: You MUST plug appliances directly into the AC outlets **on the device itself**.
    *   *STREAM Ultra Link*: **[Detailed STREAM Ultra Blackout Guide](#stream-ultra-specifics)**

### Tier 4: Whole-Home Infallible (DELTA Pro Ultra / Power Kits)
*   **Behavior**: Professional installation paired with a **Smart Home Panel 2**.
*   **Switch Time**: 20ms (via Smart Home Panel 2) or **0ms (Online UPS)** when configured directly.
*   **Blackout Strategy**: Automatic transfer keeps selected home circuits powered seamlessly.

---

## ⚡ Comparison Matrix: Blackout Performance

| Feature | RIVER 2 | RIVER 3 | DELTA 2 / 2 Max / Pro | DELTA 3 / 3 Plus | STREAM Ultra | DELTA Pro Ultra |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Switch Time** | ~30ms (EPS) | **10ms (UPS)** | ~30ms (EPS) | **10ms (UPS)** | **~3 seconds** | **0ms – 20ms** |
| **Whole House?** | No | No | Manual Transfer | Manual Transfer | No | ✅ Yes (Auto) |
| **Idle Drain** | ~7W | ~7W | ~15W | ~15W (lower in ECO) | ~30–40W | ~12W (Standby) |
| **Pass-through** | 300W–800W | 300W–600W | 1200W–3600W *(model/voltage dependent)* | 1800W | 2300W | 7200W |
| **Battery Type** | LFP | LFP | LFP *(Gen-1 DELTA Max / RIVER 1 are **NCM**)* | LFP | LFP | LFP |

---

## STREAM Ultra Specifics
Since the STREAM Ultra is often misunderstood as a "Whole Home UPS", remember these three rules:
1.  **Anti-Islanding**: It will not power your home wall circuit during a grid outage.
2.  **Manual Intervention**: You must physically move critical plugs to the Ultra's own AC outlets.
3.  **Power Drop**: In grid-on bypass, you get up to 2300W. Off-grid on battery, output may be limited to **~800W** per unit.

---

## 📡 Offline Blackout Monitoring & UPS Automation
During a real grid outage, your ISP connection—or your router—often goes down. Any cloud-dependent monitoring (`tolwi/hassio-ecoflow-cloud` or the EcoFlow app over WAN) will lose connectivity right when you need telemetry most.

To keep local monitoring and graceful server shutdown working completely offline over **Bluetooth Low Energy (BLE)**:
*   **`xKhronoz/Ecoflow-BLE-NUTd`**: A Go daemon that bridges EcoFlow BLE telemetry into a standard **Network UPS Tools (NUT)** server, allowing TrueNAS, Synology, Proxmox, or Linux servers to trigger automatic clean shutdowns when battery SoC drops below a threshold—with zero internet required.
*   **`rabits/ha-ef-ble`**: Local BLE integration for Home Assistant, enabling offline dashboards, battery alerts, and load-shedding automations during extended outages.

*(Note: EcoFlow stations allow only **one active BLE connection** at a time—close the phone app if a dedicated BLE bridge or NUT daemon is polling the station.)*

---

## 📉 Efficiency & Runtime during Blackouts
In a prolonged outage, **inverter idle consumption** is your biggest enemy.

### The "Vampire" Inverter Cost
Even with zero load attached, leaving the AC inverter enabled continuously drains the battery:
*   **RIVER 2**: Drains ~5–10% capacity overnight just staying "on".
*   **STREAM Ultra**: Drains **~24–30% of its battery in 24 hours** sitting idle with AC enabled.
*   **DELTA 3 Plus Pulsed AC ECO Mode**: Newer DELTA 3 Plus inverter firmware introduces a pulsed ECO mode (`DBG_ACOUT_ECO_ONOFF_CMD`) that drops inverter duty cycle during no-load periods to curb idle losses on intermittent loads, then exits immediately when current/power demand rises.

**Pro Hack**: Use **USB-C to DC** or **USB-C PD** cables for laptops, routers, and ONTs instead of wall bricks plugged into AC outlets. Bypassing the AC inverter extends effective runtime by **25–40%**.

### Post-Blackout Recharge Urgency
> [!WARNING]
> **Do Not Leave a Station at 0% After an Outage:**
> Even when powered off, the BMS standby circuit pulls **10–30 mA** continuously from the battery pack. Leaving an empty station sitting at 0% after a multi-day blackout can pull cells below safe recovery thresholds (especially fatal on **Gen-1 NCM** packs such as DELTA Max 1600 / RIVER 1). Recharge as soon as grid or generator power returns.

### Runtime Calculation
`Hours = (Capacity Wh * 0.85) / (Appliance Watts + Inverter Idle Watts)`

*Example: 50W Fridge on DELTA 2 (1024Wh):*
`1024 * 0.85 / (50 + 15) = 13.3 Hours`
*(Ignoring the 15W inverter idle drain would misleadingly suggest ~17 hours).*

---

## 🔋 Cold Weather Warning
If your EcoFlow is stored in an unheated garage or on a balcony:
*   **LFP batteries cannot CHARGE below 0°C (32°F).**
*   They can *discharge* down to -20°C, but will block solar or AC charging until cell temperature rises above freezing.
*   **Tech Tip**: Most DELTA and STREAM Ultra units include **auto-heating**—they draw a small amount of power to warm the cells when a charge source is connected, though heating takes time before full-rate charging begins.
