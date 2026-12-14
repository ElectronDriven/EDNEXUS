# EDNEXUS
Electron Driven Nexus/JTAG debug/programing probe open source hardware/firmware.


## Hardware Modification & Wiring (ECU Retrofit)

This project implements a Nexus/JTAG debug probe using an **ESP32-S3-N16R8** module retrofitted onto an automotive ECU PCB (`PEP0435 FCS0M B V1.8`) featuring an **ST SPC56x (Power Architecture)** microcontroller.

### Target & Probe Overview

<p align="center">
  <img src="docs/images/ecu_bottom_esp32s3_jtag.jpg" alt="ESP32-S3 and Level Shifter Wiring on ECU Bottom Side" width="48%">
  <img src="docs/images/ecu_top_spc56x_mcu.jpg" alt="ECU Top Side with ST SPC56x MCU and Automotive Connectors" width="48%">
</p>
<p align="center">
  <em>Left: Bottom side showing ESP32-S3-N16R8, 8-channel level shifter breakout, and signal routing via Kapton-taped fly-wires. Right: Top side showing the target ST SPC56x MCU and JAC-8335 automotive connectors.</em>
</p>

### Connections & Signal Routing

To interface the 3.3V ESP32-S3 with the ECU JTAG/Nexus test points safely, an intermediate **8-channel level shifter breakout** (`A0`–`A8` / `B0`–`B8`) is used:

1. **ESP32-S3 to Level Shifter (`B-Side`)**:
   - Power: `3V3` and `GND` tapped from the ESP32-S3 development board.
   - JTAG/Nexus signals routed via purple fly-wires from ESP32-S3 GPIOs to the B-side inputs of the level shifter (`B0`–`B7`).

2. **Level Shifter (`A-Side`) to ECU Target**:
   - Signals routed from the A-side outputs (`A0`–`A7`) to the ECU MCU test pads/vias (`TCK`, `TMS`, `TDI`, `TDO`, `TRST`, `RESET/RSTO`, `JCOMP`, `VREF`, `GND`).
   - Kapton tape is applied along the PCB tracks to secure and insulate the fly-wires.

3. **Power & Reference Rails**:
   - Target reference voltage (`VREF` / `3V3`) and common `GND` are shared between the ECU board and the level shifter to ensure logic-level compatibility.
   - The ESP32-S3 module is powered and flashed independently via the USB-C port on the right edge.

### Pin Mapping

| ESP32-S3 GPIO | Level Shifter (B → A) | ECU / MCU Signal (Nexus/JTAG) | Notes |
| :--- | :---: | :--- | :--- |
| `GPIOxx` | `B0` → `A0` | `TCK` / `JTCK` | JTAG Clock |
| `GPIOxx` | `B1` → `A1` | `TMS` / `JTMS` | JTAG Mode Select |
| `GPIOxx` | `B2` → `A2` | `TDI` / `JTDI` | JTAG Data In |
| `GPIOxx` | `B3` → `A3` | `TDO` / `JTDO` | JTAG Data Out |
| `GPIOxx` | `B4` → `A4` | `TRST` / `JTRST` | Test Reset (Active Low) |
| `GPIOxx` | `B5` → `A5` | `RSTO` / `RESET` | Target Reset (Open-Drain) |
| `GPIOxx` | `B6` → `A6` | `JCOMP` | JTAG Compliance Enable |
| `GPIOxx` | `B7` → `A7` | `EVTI` / `VREF` | Target Reference / Optional |
| `3V3` | `VCC` / `GND` | `3V3` / `GND` | Common Ground & Logic Supply |

> **Note:** Replace `GPIOxx` with the actual ESP32-S3 GPIO numbers used in your firmware configuration.

### Safety & Precautions

- Always connect `GND` first between the ESP32-S3, level shifter, and ECU board.
- Verify the level shifter supply rails and target `VREF` voltage before enabling JTAG outputs.
- Disconnect external power when flashing the ESP32-S3 via USB-C to avoid back-feeding the target ECU.
