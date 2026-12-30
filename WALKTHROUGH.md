# EcoFlow Hacking Guide - Summary & Walkthrough

This repository contains a comprehensive guide for advanced EcoFlow usage, hardware hacking, compatibility verification, and maintenance.

## 📁 Repository Map

### 🛠 Hardware, Cables & Firmware
1.  **[Hardware Hacks: Extra Battery](hardware/EXTRA_BATTERY.md)**
    *   Deep dive into the **"Resistor Hack"** for connecting 48V server rack LiFePO4 batteries to Delta 2 / Max / Pro.
    *   Pinouts for XT150 and data lines, plus CAN bus heartbeat notes.
2.  **[Cables & Pinouts](hardware/CABLES.md)**
    *   XT150 Extra Battery 6-pin data wire colors and resistor activation notes.
    *   XT60/XT60i solar input rules and regional right-angle cable variants.
3.  **[Delta 3 Incompatibility Trap](hardware/DELTA3_MAX_PLUS_TRAP.md)**
    *   Explains the 2-pin XT150 vs. 4-pin connector conflict between standard Delta 3 stations and Delta 3 Max Plus / Pro 3 Extra Batteries.
    *   Documents the ~$250+ official adapter chain and DIY activation/charging workarounds.
4.  **[Repair & Teardowns](hardware/REPAIR_TEARDOWN.md)**
    *   Detailed list of **ICs and Semiconductors** (GD32, ESP32, GaN/IGBT power stages, MOSFET types).
    *   Step-by-step **Overvoltage Repair Sequence** for 110V units plugged into 220V.
    *   PowerStream failure analysis (cooling, potting, fuses).
5.  **[BMS & Firmware Reverse Engineering](hardware/BMS_FIRMWARE_RE.md)**
    *   Delta Max 4-MCU architecture, `ucProbe` debug shell, `BQ76940`, 16S LFP patching, factory LFP OCV table, and Delta 3 Plus internals.
6.  **[Teardowns & Disassembly: LFP Battery Adapter](teardowns/LFP_ADAPTER.md)**
    *   Specific steps for disassembling and probing the EcoFlow LFP Battery Adapter.
    *   **LFP Adapter activation hack** (shorting Pins 4 & 5) and RJ45 CAN Bus termination.

### 📊 Product Database & Compatibility
7.  **[Master Combination Matrix](products/MASTER_MATRIX.md)**
    *   Systematic table of RIVER, DELTA, and infrastructure devices with release dates, capacities, battery chemistry (LFP vs. NCM), pricing, and expansion combos.
8.  **[Extra Battery Compatibility Matrix](products/BATTERY_COMPATIBILITY.md)**
    *   Cross-generation compatibility for V1, V2, and V3 Extra Batteries, including the 4-pin adapter chain rules.
9.  **[Compatibility & Interoperability Matrix](products/COMPATIBILITY.md)**
    *   Extra battery pairing, solar Voc/W/connector limits, PowerStream/Alternator Charger support, and protocol support.
10. **[Device History & Specifications](products/DEVICE_LIST.md)**
    *   Detailed generational breakdown of DELTA, RIVER, microinverters, smart devices, generators, Power Kits, and battery chemistry.
11. **[Ecosystem: Accessories & Solar](products/ECOSYSTEM.md)**
    *   Technical details on **PowerStream**, **STREAM Series**, **Alternator Charger**, **Smart Devices**, **Dual-Fuel Generators**, and **Standalone LFP Batteries**.
    *   **LFP Polarity Adapter (`AB-CONV-PLUG`)** pinouts, CAN Bus logic, and the XT60/XT60i 3rd-pin hack.
12. **[Device Image Gallery](products/GALLERY.md)**
    *   Curated visual gallery of product photos, adapter hardware, and compatibility/pinout diagrams.

### ⚡ Usage & Emergency Backup
13. **[Emergency Usage & Blackout Guide](usage/EMERGENCY_BACKUP.md)**
    *   Blackout tiers across RIVER, DELTA, STREAM Ultra, and DELTA Pro Ultra.
    *   Switchover times, STREAM Ultra anti-islanding/bypass limits, inverter idle drain, and cold-weather charging limits.

### 💻 Software & Automation
14. **[Software & Protocols](software/PROTOCOLS.md)**
    *   Gen-1 legacy TCP (port `6500`), Gen-2/3 Cloud MQTT over TLS (port `8883`), and mixed JSON / Google Protobuf payloads.
    *   Local access limits (no local MQTT at `192.168.4.1` on Gen 2/3), DNS-redirect MITM caveats, and local BLE protocol/tooling (Type 1 & Type 7, Home Assistant, NUTd, `ipa2mac`).
15. **[Advanced Automation & Resets](ADVANCED.md)**
    *   Home Assistant YAML example for **Solar Excess Charging**.
    *   Button combinations for device hard resets, IoT resets, and BMS calibration.

## 🎯 Project Goals Achieved
*   [x] Gathered community hardware, firmware, and protocol findings across EcoFlow generations.
*   [x] Documented the Resistor Hack, XT150/XT60i pinouts, and 2-pin vs. 4-pin Delta 3 compatibility traps.
*   [x] Created cross-referenced product, battery, and accessory compatibility matrices.
*   [x] Documented specific microchips, BMS internals, and 110V/220V overvoltage repair sequences.
*   [x] Documented blackout strategies, inverter efficiency math, and local/cloud automation workflows.
