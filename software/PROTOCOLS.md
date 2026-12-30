# EcoFlow Software Protocols & Communication

This document outlines the software communication layers used by EcoFlow power stations and microinverters, covering legacy Gen-1 TCP, modern Cloud MQTT (JSON & Protobuf), local interception limits, Bluetooth Low Energy (BLE), open-source tooling, and internal MCU buses.

---

## 1. Overview: Gen 1 Legacy vs. Gen 2 / Gen 3 Modern

EcoFlow's communication architecture splits cleanly into two eras:

| Era | Typical Models | Onboarding / Direct Mode | Remote / IoT Transport | Payload Format |
| :--- | :--- | :--- | :--- | :--- |
| **Gen 1 (Legacy)** | DELTA 1300, RIVER 600 / Pro, DELTA Max 1600 (early) | `EcoFlow_XXXX` Wi-Fi AP on select Gen-1 units (**proprietary raw TCP**, not a standard MQTT broker) | Proprietary raw TCP on **port `6500`** | Custom binary frames (`AA02` / proprietary) |
| **Gen 2 / Gen 3 (Modern)** | RIVER 2/3, DELTA 2 / 2 Max / 3 / 3 Plus, DELTA Pro, PowerStream, STREAM | **BLE onboarding** (no `EcoFlow_XXXX` Wi-Fi AP) | Cloud **MQTT over TLS on port `8883`** | **Mixed JSON & Google Protobuf** |

---

## 2. Cloud MQTT Protocol & Authentication (Gen 2 / Gen 3)

Modern EcoFlow devices connect over Wi-Fi to regional AWS-hosted MQTT brokers using **TLS on port `8883`**:

*   **Global**: `mqtt.ecoflow.com` (port `8883`)
*   **Europe (EU)**: `mqtt-e.ecoflow.com` (port `8883`)
*   **Americas (US)**: `mqtt-a.ecoflow.com` (port `8883`)

### Cloud Authentication Flows

There are two ways to obtain Cloud MQTT/API access:

#### 1. Consumer App Login Flow (Used by Community Integrations)
1.  **Authenticate**: Send `POST https://api.ecoflow.com/auth/login` (or regional `api-a.ecoflow.com` / `api-e.ecoflow.com`) with `email` and `base64(password)`.
    *   Returns `data.token` (bearer token) and numeric `data.user.userId`.
2.  **Fetch MQTT Credentials**: Send `GET /iot-auth/app/certification?userId={userId}` using the returned `data.token`.
    *   Returns the dynamic MQTT username (`certificateAccount`), password (`certificatePassword`), and assigned regional broker URL/port.
    *   *Warning*: Session tokens and MQTT certificates expire periodically and must be refreshed.

#### 2. Official Developer Open API (`accessKey` / `secretKey`)
*   EcoFlow's developer portal issues an `accessKey` and `secretKey` used with **HMAC-SHA256** request signing for REST and MQTT access.

> [!WARNING]
> **Public API Error `1006`:** Several popular consumer models — notably **River 2 (`R601`)** and **Delta 3 1500 (`D361`)** — frequently return error **`1006`** on the Official Developer Open API, blocking telemetry or control. For these units, use the Consumer App Login flow (`tolwi/hassio-ecoflow-cloud`) or local BLE (`rabits/ha-ef-ble`) instead.

### MQTT Topic Structure
Common topics used by modern EcoFlow stations:
*   **Status Updates (Device → Cloud/App)**: `/app/device/property/{serial_number}`
*   **Thing Property Telemetry**: `/app/{user_id}/{serial_number}/thing/property`
*   **Set Commands (App → Device)**: `/app/{user_id}/{serial_number}/thing/property/set`
*   **Get / Quota Requests (`latestQuotas`)**: `/app/{user_id}/{serial_number}/thing/property/get`

### Cloud Telemetry Cell-Voltage Caveat
*   **Zeroed Cell Arrays When Idle**: In cloud MQTT and `latestQuotas` responses, per-cell voltage arrays return **all zeroes** unless the official EcoFlow app is actively open and the station is awake (not in a sleeping telemetry buffer).
*   **UVP-Tripped Stations Stay Offline**: On stations with severe pack imbalance (for example, a 14S DELTA Max 1600 where one parallel group drops below ~2.8 V), the BMS triggers Under-Voltage Protection (UVP) and shuts down within seconds of power-on—before the Wi-Fi module can associate with your router. Cloud queries only return the last cached status with `pd.iconWifiState: 0` and `pd.wifiRssi: 0`. You must open the pack and measure the balance header physically with a multimeter.

---

## 3. Data Payloads: Mixed JSON & Google Protobuf

Unlike uniformly JSON-based IoT ecosystems, EcoFlow uses **both JSON and Google Protobuf** depending on the hardware generation and endpoint:
*   **JSON**: Commonly used by **RIVER 2**, **DELTA 2**, and cloud REST/MQTT `latestQuotas` snapshots.
*   **Google Protobuf (Binary)**: Used by **PowerStream**, **DELTA 2 Max**, **DELTA 3 / 3 Plus**, **STREAM**, and **BLE V2–V4** packets. Binary payloads cannot be read without matching `.proto` schemas.

### Key Repositories for Protobuf Definitions
1.  **`foxthefox/ioBroker.ecoflow-mqtt`**: Extensive JavaScript/TypeScript `.proto` definitions and parameter mappings across EcoFlow generations.
2.  **`tolwi/hassio-ecoflow-cloud`**: Python Home Assistant integration containing parsers for both JSON and binary Protobuf MQTT streams.

### Common Message Domains
Decoded payloads typically group telemetry into subsystems:
*   `pd`: Power Distribution (USB, AC output, DC output states, Wi-Fi status `iconWifiState` / `wifiRssi`).
*   `bms` / `bmsMaster`: Battery Management System status (pack voltage, current, temperature, cycles, cell min/max).
*   `mppt`: Solar / DC input status (Volts, Amps, Watts).
*   `inv`: Inverter state (AC output frequency, voltage, charge mode).

### Protobuf Tooling
*   **[Protobuf Decoder (Online)](https://protobuf-decoder.netlify.app/)**: Useful for inspecting raw base64/hex Protobuf wire fields without a `.proto` file.
*   **[local-powerstream (tomvd)](https://github.com/tomvd/local-powerstream)**: Java implementation for constructing and decoding PowerStream Protobuf control messages.

---

## 4. Local Access & Interception Limits

### Reality Check on Gen 2 / Gen 3 Local LAN Access
*   **No Local MQTT Broker at `192.168.4.1`**: Gen 2 and Gen 3 stations do **not** run an accessible local MQTT broker at `192.168.4.1` over an open Wi-Fi AP. Direct local setup on modern stations uses **BLE**, not an `EcoFlow_XXXX` Wi-Fi hotspot.
*   **No Official Consumer LAN Unlock**: EcoFlow Support does **not** unlock a secret local LAN MQTT/REST API for consumer Gen 2/3 stations.
*   **Gen-1 Legacy Integration (`vwt12eh8/hassio-ecoflow`)**: **[vwt12eh8/hassio-ecoflow](https://github.com/vwt12eh8/hassio-ecoflow)** is **Archived / Gen-1 only** (built around Gen-1 TCP port `6500` local communication). Do not use it for Gen 2/3 hardware.

### DNS-Redirect MITM (Local MQTT Interception)
Projects like **[tomvd/local-powerstream](https://github.com/tomvd/local-powerstream)** intercept cloud MQTT traffic on your LAN by combining DNS rewriting with a local Mosquitto broker:
1.  **DNS Rewrite**: Use Pi-hole or AdGuard Home to point `mqtt-e.ecoflow.com` (or your regional broker) to a local Mosquitto IP.
2.  **TLS Termination**: Present a self-signed certificate on port `8883` for the spoofed hostname.
3.  **TLS Certificate-Pinning Caveat**: Newer EcoFlow devices and firmware builds enforce strict TLS certificate validation or **certificate pinning**, which causes the station to reject self-signed local certificates and refuse to connect. On modern firmware, **BLE** is the reliable local control path.

---

## 5. Bluetooth Low Energy (BLE)

Modern EcoFlow stations expose full local telemetry and control over BLE.

### GATT Services & Advertising
*   **Primary EcoFlow GATT Service**: `00000001-0000-1000-8000-00805f9b34fb`
    *   **Write Characteristic**: `00000002-0000-1000-8000-00805f9b34fb`
    *   **Notify Characteristic**: `00000003-0000-1000-8000-00805f9b34fb`
*   **Nordic UART Variant**: Select models/revisions expose the standard Nordic UART Service (NUS) UUIDs instead of `00000001-...`.
*   **Single Active Connection Limit**: EcoFlow stations accept **only one active BLE connection** at a time. Disconnect the official mobile app (or disable Bluetooth on your phone) before connecting with a desktop script, ESP32 bridge, or Home Assistant.
*   **Manufacturer Data (`0xB5B5`)**: BLE advertisements carry company/manufacturer data ID `0xB5B5`, where bytes **`[1:17]`** contain the station's 16-character ASCII **Serial Number (`SN`)**.

### Frame Structure & Session Encryption
BLE traffic uses a two-layer framing protocol:
1.  **Outer `0x5A5A` Frame**: AES-128-CBC encrypted transport wrapper (`0x5A5A` header + length + encrypted payload + CRC).
2.  **Inner `0xAA` Packet**: Decrypted EcoFlow command/telemetry packet (`V2`, `V3`, `V19`, or `V4` packet headers; modern V2–V4 payloads encapsulate Protobuf).

Two key-exchange / encryption schemes are used across generations:

| Scheme | Typical Models | Key Derivation | Offline Capability |
| :--- | :--- | :--- | :--- |
| **Type 1** | **RIVER 2**, **DELTA 2** | `Key = MD5(SN)`<br>`IV = MD5(reverse(SN))` | Works **100% offline** using only the advertised `SN`—no cloud keys required. |
| **Type 7** | **RIVER 3**, **DELTA 3**, newer firmware | **`SECP160r1` ECDH** key exchange + session key derivation | Local handshake derives a session key; requires proper ECDH client key material. |

### Key BLE Commands (`src=0x21, dst=0x35, cmdSet=0x35`)
For Wi-Fi provisioning and pairing (`cmdSet = 0x35`):
*   **`0x85` — Local Bind**: Associates/binds the client session locally.
*   **`0x86` — Authenticate**: Authenticates using `MD5(userId + SN)`.
*   **`0x84` — Unbind**: Clears the local/session binding.
*   **`0x0B` — `SetWifiInfo`**: Configures station Wi-Fi credentials with payload format `[len(ssid)] + ssid + [len(pass)] + pass + cert_url`.
    *   *MTU Requirement*: Requires negotiated **BLE MTU >= 136** bytes to transmit the full credential + certificate URL payload.

### macOS 12 (Intel) CoreBluetooth / `bleak` Caveats
When running Python (`bleak`) or Go BLE tools on older Intel Macs running macOS 12 Monterey:
*   **macOS `12.0–12.2` Scanner Bug**: CoreBluetooth advertisement discovery has a known OS regression that drops or stalls BLE scans; upgrade to **macOS `12.3+`** for reliable scanning.
*   **TCC Bluetooth Permission Crash (`SIGABRT`)**: Running an unbundled CLI binary without `NSBluetoothAlwaysUsageDescription` in the calling app's `Info.plist` causes macOS TCC to abort the process with `SIGABRT`. Run from a terminal/host app that holds granted Bluetooth TCC permissions.
*   **UUID Abstraction**: CoreBluetooth does **not** expose raw Bluetooth MAC addresses; it maps each peripheral to a host-local UUID. Always identify devices by parsing Manufacturer Data `0xB5B5` (`[1:17]` ASCII `SN`) rather than hardcoding MAC addresses.

---

## 6. Open-Source Ecosystem (2025–2026) & macOS Desktop Workarounds

### Community Integrations & Tools
*   **`rabits/ha-ef-ble`**: The premier local **BLE Home Assistant integration** (no cloud required; supports Type 1 and Type 7 devices). *Status note: entered maintenance-only mode in October 2026.*
*   **`arselzer/ecoflow-bluetooth`**: Browser-based Web Bluetooth client that performs local `0x35:0x85` binding.

    > [!WARNING]
    > Binding a station with a dummy `userId` in third-party BLE tools overwrites the device's paired owner ID and **breaks control in the official EcoFlow mobile app** until you unbind or re-pair with your real `userId`.
*   **`xKhronoz/Ecoflow-BLE-NUTd`**: Go daemon exposing EcoFlow stations as a standard **Network UPS Tools (NUT)** server over BLE—ideal for automated NAS/server shutdowns during grid blackouts when internet access is down.
*   **`tolwi/hassio-ecoflow-cloud`**: Most widely used **Cloud MQTT/REST** Home Assistant integration (uses Consumer App login or Developer API).
*   **`Just-Zuul/Local-MQTT-EcoFlow-PowerStream-BLE-Bridge`**: Lightweight **ESP32 BLE-to-MQTT** bridge for bringing local PowerStream/station telemetry onto your LAN MQTT broker.
*   **`foxthefox/ioBroker.ecoflow-mqtt`**: Mature ioBroker adapter and primary community reference for EcoFlow Protobuf schemas.
*   **Archived References**: `vwt12eh8/hassio-ecoflow` (Gen-1 local TCP only) and `rabits/ef-ble-reverse` (Android APK BLE reverse-engineering notes).

### Running the iOS App on Apple Silicon macOS (`ipa2mac`)
There is no native macOS desktop client from EcoFlow, but the iOS app (`com.ef.EcoFlow` v6.11.0, build 92, minimum iOS 15.1, built on Swift/ObjC + React Native + Hermes) can run locally on Apple Silicon Macs via `ipa2mac` Mac Catalyst conversion:
1.  **Mach-O Re-Targeting**: Re-tag **all** 194 Mach-O binaries inside the `.ipa` (including embedded frameworks that lack `+x` permissions) using `vtool -set-build-version maccatalyst 14.0 14.0 -replace`, update `Info.plist` (`DTPlatformName=macosx`, `LSMinimumSystemVersion=14.0`, remove `UIRequiredDeviceCapabilities`), and ad-hoc sign.
2.  **Runtime Shims**: Inject Objective-C runtime shims for an in-memory Keychain stub, `NSApplicationActivationPolicyRegular`, and two critical UI fixes:
    *   Swizzle `[UIDevice userInterfaceIdiom]` to return **`UIUserInterfaceIdiomPad` (`1`)**—without this, Catalyst reports `UIUserInterfaceIdiomMac` (`5`), causing React Native to fall back to a clipped phone layout.
    *   Bind `[UIScreen mainScreen].bounds` to the window's content rect at **`768×1024` (`3:4` tablet layout, `resizable = false`, `scale_mode = aspect_fit`)**. Attempting native portrait phone dimensions fails because macOS `NSWindowStyleMaskTitled` enforces a ~500–515 pt minimum width via WindowServer.

---

## 7. Internal MCU Buses

Internally, multi-board EcoFlow stations (e.g., LCD/PD, Inverter, MPPT, BMS) communicate across three main hardware interfaces:
*   **`AA02` Internal UART Bus**: Addressed packet protocol (`PC_LINK_ID`, `PD_LINK_ID`, `BMS_LINK_ID`, `IOT_LINK_ID`, `DBG_LINK_ID`) protected by CRC16-Modbus and XOR payload obfuscation.
*   **`ucProbe` Debug Shell (`DRV_UART0`)**: Embedded Percepio `ucProbe` / command shell found on inverter and control MCUs (`GD32F303`), allowing live parameter inspection when `param_item_en_shell = 1`.
*   **CAN Bus (1 Mbps)**: Used on modern LFP Extra Battery ports (`CAN-H` / `CAN-L`, 120 Ω termination) for BMS-to-station telemetry and battery wake/authentication.

For firmware memory maps, AFE register details, and internal bus reverse engineering, see **[BMS & Firmware Reverse Engineering](../hardware/BMS_FIRMWARE_RE.md)**.
