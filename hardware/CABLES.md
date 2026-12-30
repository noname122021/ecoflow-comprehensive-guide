# EcoFlow Cables & Pinouts

## XT150 Extra Battery Connector
The "Extra Battery" cable uses a modified XT150 connector with additional data pins.

### Connector Anatomy
*   **Part Number**: `XT150-EF-F-P` (Female PCB connector).
*   **Male/Female polarity**: Standard XT150 gender rules apply.
*   **Main Terminals**:
    *   **Red Housing**: Positive (+) 48V DC.
    *   **Black Housing**: Negative (-) Ground.
*   **Data Pins (Wave 2 / Extra Battery Port)**:
    The Wave 2 PCB and many Extra Battery ports use a 6-pin data configuration:
    
    | Pin | Function | 3ft Cable Color |
    | :--- | :--- | :--- |
    | **1** | **CAN-H** (1 Mbps, 120 Ω bus) | Violet |
    | **2** | **CAN-L** (1 Mbps, 120 Ω bus) | Orange |
    | 3 | Wakeup | Blue |
    | 4 | SigOut | Yellow |
    | 5 | SigIn 1 | Black |
    | 6 | SigIn 2 | Red |

    *   **Activation & Bus Notes**:
        *   **Station-Side 1 kΩ Trick**: On compatible older station ports (Delta 2 / Delta Max), bridging **Pin 4 & Pin 5** with a **1 kΩ resistor** activates the station port.
        *   **Battery-Side Direct Short**: On EcoFlow LFP packs (`ZMM100-BP2` / Delta Pro EB), waking the battery's internal MOSFETs requires a **direct short** between **Pin 4 & Pin 5** on the 8-pin pack connector (see [LFP Battery Adapter](../teardowns/LFP_ADAPTER.md)).
        *   **UART vs. CAN**: Delta Max 1600's Extra Battery port (`BMS_2_LINK_ID`) uses **3.3V TTL UART** (no CAN transceiver), whereas Delta 2 / `ZMM100-BP2` / PowerStream / Delta 3 use **1 Mbps CAN** (**Pin 1 = CAN-H**, **Pin 2 = CAN-L**, **120 Ω** termination). See [Extra Battery Port Hacking](./EXTRA_BATTERY.md) and [BMS Firmware Reverse Engineering](./BMS_FIRMWARE_RE.md).

## Solar Input (XT60)
The standard solar input uses an XT60 (yellow) connector.
*   **Input Limits**: Respect the VOC (Voltage Open Circuit) limit of your specific unit (e.g., 60V for Delta 2, 100V for Delta Max, **150V** for Delta Pro; see [Compatibility Matrix](../products/COMPATIBILITY.md)).
*   **Over-paneling**: You can exceed the *Amperage* (the MPPT will just clip it), but **never** exceed the *Voltage*.

### Optimal XT60 Charging Current for Delta 2 + External LFP (8A vs. 4A/6A)
When feeding a **Delta 2** through its XT60/XT60i input from an external 12V or 24V LFP battery (selectable `4A` / `6A` / `8A` car-charging limit):
*   **Always select `8A`** (`~100W` @ 12V, `~200W` @ 24V):
    *   An awake Delta 2 consumes a fixed **15–25W** of idle overhead (controllers, Wi-Fi/BLE, display, fans, BMS) regardless of input current.
    *   At **4A** (`~50W` @ 12V), only `~30W` reaches the battery—dropping net transfer efficiency to **~50–60%**. At **8A**, the fixed overhead becomes a much smaller fraction of total power.
    *   On proper **14 AWG or thicker (≥2.5 mm²)** XT60 wiring, resistive cable loss at 8A is only **~3.2W**—far smaller than the 15–20W overhead penalty of charging slower.
    *   A 4–8A draw is benign (`0.05–0.1C`) for a typical external LFP pack. The XT60 plug should remain cool or barely warm at 8A; noticeable heating indicates a poor solder joint or loose pin fit. Using a **24V (8S) LFP** source improves boost efficiency further (`~200W` at 8A).

## Universal Compatibility
*   **Cable Types**: EcoFlow sells different cables for Delta vs. River series. They are largely electrically compatible for power, but data capabilities (like Smart Generator auto-start) might rely on specific pinouts.
*   **Regional Variants**:
    *   **Europe (BKW)**: Offers a specialized right-angle cable ([BKW-Battery-Cable-Delta-EB](https://eu.ecoflow.com/products/bkw-battery-cable-delta-eb)) for the PowerStream/Micro-inverter setup which is much more flush against the unit.
    *   **Alternator Charger**: Also features a right-angle connector, though it is often not sold separately from the full kit.
