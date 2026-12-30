# EcoFlow Extra Battery Port Hacking

> [!WARNING]
> **HIGH VOLTAGE DANGER**: This guide involves working with high-voltage DC electricity (up to 60V+ and 100A+). 
> *   **Risk of severe injury or death.**
> *   **Risk of fire.**
> *   **Voiding of warranty.**
> Proceed only if you are a qualified electrician or expert in DC power systems. You accept full responsibility for any damage.

## The Goal
To connect generic 3rd-party batteries (typically 48V LiFePO4 server rack batteries) to the "Extra Battery" port of EcoFlow Delta 2, Delta Max, and Delta 2 Max units, expanding capacity at a fraction of the cost of official EcoFlow batteries.

## The Problem
EcoFlow's Extra Battery port is not just a power input; it's a smart port. When you plug in a cable, the BMS (Battery Management System) expects to talk to a slave BMS in the extra battery. If it doesn't receive the correct data signal, the port remains inactive (relay open), and no power flows.

## The Solution: "The Resistor Hack"
The community has discovered that on many models (Delta 2, Delta Max), the activation signal is relatively simple. The system detects a battery presence by checking for resistance on specific data pins.

### Principle
By bridging the "Enable" or "Sense" pin to Ground (or sometimes a logic 3.3V rail, depending on revision) with a specific resistor, we can trick the main unit's BMS into closing the relay and accepting power from the port.

> [!IMPORTANT]
> **UART vs. CAN Bus Differences**:
> *   **Delta Max 1600 (`MR310`)**: The Extra Battery port (`BMS_2_LINK_ID`) uses **3.3V TTL UART** (`AA02` protocol) and has **no CAN transceiver** on the BMS PCB—it cannot talk directly to CAN-based LFP packs (`ZMM100-BP2`, Delta 2 EB). See [BMS Firmware Reverse Engineering](./BMS_FIRMWARE_RE.md) for the 14S2P NCM buffer + `ZMM100-BP2` hybrid workaround and firmware patch addresses.
> *   **Delta 2 / Delta 2 Max / ZMM100-BP2 / PowerStream / Delta Pro**: Newer LFP stations and packs use **1 Mbps CAN bus** (**Pin 1 = CAN-H**, **Pin 2 = CAN-L**, **120 Ω** termination) and often require active CAN heartbeat frames instead of a passive resistor trick.

### Required Components
- **XT150 Connectors** (or Amass XT150): The main power connectors used by EcoFlow.
- **1k Ohm Resistor** (1/4 watt is fine).
- **8 AWG Silicone Wire**: For the main +/- power lines.
- **Smaller gauge wire (22-24 AWG)**: For the resistor bridge.
- **Connectors**: Bullet connectors or soldering equipment.

### Pinout Analysis (General)
The Extra Battery port typically has 2 large pins (Power) and smaller pins (Data) in the middle or side.

**XT150 Connector Layout:**
- **Positive (+)**: Red housing.
- **Negative (-)**: Black housing.
- **Data Pins**: Located between or integrated into the connector housing.

> [!NOTE]
> Precise pin mapping differs slightly between Delta 2 and Delta 2 Max. 

**The Hack Logic (Station-Side vs. Battery-Side):**
1.  **Identify the Signal Pins**: There are usually 4–6 small pins on the XT150 housing (or 8 pins on the `ZMM100-BP2` / Delta Pro EB port).
2.  **Station-Side 1 kΩ Bridge**: On compatible older station ports (e.g., Delta 2 / Delta Max), bridging **Pin 4** (Enable) and **Pin 5** (Ground) through a **1 kΩ resistor** tricks the station port into closing its relay.
3.  **Battery-Side Direct Short**: On EcoFlow LFP packs (`ZMM100-BP2` / Delta Pro EB), waking the *battery's* internal MOSFETs requires a **direct short** (via switch or jumper) between **Pin 4 and Pin 5** on the battery's 8-pin connector—see [LFP Battery Adapter](../teardowns/LFP_ADAPTER.md).
    *   *Note: Pin numbering varies by connector orientation. Always verify continuity and resistance with a multimeter on a known cable before powering up.*

### Step-by-Step Implementation

1.  **Prepare the Cable**: Solder your XT150+ and XT150- connectors to your 8 AWG wire.
2.  **Install the Resistor**:
    *   Locate the data pins.
    *   Solder the 1k Ohm resistor between the two activation pins.
    *   Insulate heavily!
3.  **Connection Sequence & Precharge (CRITICAL)**:
    *   **Voltage Match**: Measure both packs before connecting and ensure **`ΔV ≤ 0.5–1.0V`**.
        *   *If the EcoFlow is at 100% (~57–58V) and your external battery is at 50% (~52V or lower), connecting them directly will cause massive inrush current, welding relays or blowing fuses.*
    *   **Precharge (`10–50 Ω`)**: Before making a solid parallel connection, bridge the positive path briefly through a **10–50 Ω power resistor** (several seconds) to equalize DC bus capacitors and pack voltages safely.
    *   **Switch Sequencing**: Seat the main XT150/bus power cables **firmly first**, and only **then** close the Pin 4–5 wake switch (or resistor enable bridge). Opening/closing the wake switch *after* power leads are seated prevents contact arcing.
    *   **Verify**: Look for the "Extra Battery" icon on the EcoFlow screen. It may show a generic bar or simple connected status.

## Limitations & Risks
1.  **No Data Reading**: The EcoFlow will NOT know the precise percentage of your external battery. It will just see voltage.
2.  **Charging**: The EcoFlow *might* try to charge the external battery if the internal voltage is higher. This can be dangerous if the external battery doesn't have its own high-quality BMS to handle the current.
3.  **Inaccurate State of Charge (SoC)**: The main unit's remaining time/percentage calculation will be wrong because it doesn't account for the extra capacity correctly.

## Advanced: CAN Bus Activation
If the resistor trick fails (or when bridging a CAN-only pack like `ZMM100-BP2` to a UART-only Delta Max 1600), you need a microcontroller (like an `ESP32` with an `SN65HVD230` CAN transceiver) to exchange **1 Mbps CAN** frames (**Pin 1 = CAN-H**, **Pin 2 = CAN-L**, **120 Ω** terminator) or translate telemetry to `AA02` UART. See [BMS Firmware Reverse Engineering](./BMS_FIRMWARE_RE.md) for Delta Max `BMS_2_LINK_ID` details.

### The "Golden Message"
Research from the community (`bulldog5046/EcoFlow-CanBus-Reverse-Engineering`) has identified specific CAN messages (Type `3C`) required to wake up the battery port on PowerStream devices.

*   **CAN ID**: `10003001` (and subsequent response IDs).
*   **Payload Example**: `AA0384003C2EAC04` (See reference repo for full 18-message handshake).
*   **Purpose**: These messages mimic the BMS of an official Smart Extra Battery, reporting voltage, temperature, and cell balance data.

### Repositories for CAN Hacking:
- [EcoFlow-CanBus-Reverse-Engineering (bulldog5046)](https://github.com/bulldog5046/EcoFlow-CanBus-Reverse-Engineering)
- [wattzup (stewartoallen)](https://github.com/GridSpace/wattzup)

## Compatible Batteries
*   **Use 16S LiFePO4 (LFP) only** (nominal **51.2V**, operating **40.0–57.6V**), **capped at ~56.5–57.0V** (set a **95% charge limit** in the EcoFlow app so the charger stops before tripping the ~57.6V / 3.60V-per-cell OVP of EcoFlow 16S LFP packs).

> [!CAUTION]
> **DO NOT PARALLEL 15S LFP**: A **15S LFP** pack peaks at **~54.0–54.75V** (`3.60–3.65V`/cell) and **must NOT be paralleled** with EcoFlow **16S LFP** (`57.6V`) or **14S NCM** (`58.8V`) packs. Connecting a 15S pack to a 57–58.8V EcoFlow bus will severely overcharge the 15S cells, trigger instant BMS OVP, or create hazardous equalization currents.
