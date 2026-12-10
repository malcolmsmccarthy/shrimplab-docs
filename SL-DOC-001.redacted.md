**ShrimpLab**

**Wiring Schematic & Netlist**

SL-NODE-001 — ESP32-S3 In-Tank Water-Quality Monitor

------------------------------------------------------------------------

|  |  |
|:---|:---|
| **Document** | Wiring Schematic & Netlist |
| **Document number** | SL-DOC-001 |
| **Revision** | A (first issue) |
| **Date** | 2026-06-12 |
| **Product** | SL-NODE-001 |
| **Prepared by** | <AUTHOR> |
| **Status** | Released for build — Phase 1 (breadboard) |
| **Supersedes** | — (none) |
| **Related documents** | SL-DOC-002 Bill of Materials (Rev B) · SL-DOC-003 Calibration & Commissioning · SL-DOC-004 Firmware Reference |
| **Reference standard** | IEC 60617 (graphical symbols for diagrams) |

**Contents**

1 Purpose & System Overview

------------------------------------------------------------------------

This document defines the complete electrical interconnect for
**SL-NODE-001**, a continuous water-quality monitor for a Caridina
shrimp tank built around an ESP32-S3. It specifies every physical
conductor (the netlist, §3), the microcontroller pin assignment (§2),
the rationale behind the principal wiring decisions (§5), the bring-up
procedure for validating a freshly built unit (§6), and the
productization path from breadboard to sealed in-tank enclosure (§7).
Reference designators (U1–U5, R1, U4-E) are identical to those in the
Bill of Materials (SL-DOC-002) and are kept consistent across the
document set.

**Signal chain.** U1 samples three in-water sensors and one
environmental sensor, derives the engineering values in firmware, and
publishes them over Wi-Fi by MQTT to a Mosquitto broker at <EDGE_NODE>.
The node joins the LAN as <LAN_IP> and publishes under the topic
tree <TOPIC_ROOT>/<NODE_ID>/\* (full topic list in SL-DOC-004).

**Data flow.** Sensors → ESP32-S3 (1-Wire on GPIO4, two analog channels
on ADC1, I²C on GPIO8/9) → MQTT publish → Mosquitto broker (<EDGE_NODE>) →
downstream dashboards.

**Power architecture.** All sensors are powered from the regulated 3.3 V
rail and share a single common 0 V return. The 3.3 V choice is
deliberate and tied to the ADC range and the stored calibration
constants (see §5, DDR-01).

**Drawing conventions.** The §4 diagram uses IEC 60617 graphical
symbols. The 0 V symbol denotes a *functional earth* (signal reference)
— not a mains protective earth; the node is a low-voltage, USB-powered
assembly with no mains connection. Resistors use the IEC general
(rectangular) symbol, and the pH electrode interface is drawn as an IEC
plug-and-socket (BNC). Power is distributed by net name (+3V3) rather
than a single drawn rail, to keep the interconnect legible.

1.1 Sensor complement

| **Ref** | **Device** | **Measurement** | **Interface to U1** |
|:---|:---|:---|:---|
| U1 | ESP32-S3-WROOM-1U (N16R8) | Host MCU + Wi-Fi / MQTT | — |
| U2 | HiLetgo DS18B20 probe | Water temperature (also pH ATC source) | 1-Wire — GPIO4 |
| U3 | DFRobot Gravity TDS SEN0244 | TDS / EC | Analog — ADC1, GPIO5 |
| U4 | DFRobot Gravity pH SEN0161 | pH signal conditioning | Analog — ADC1, GPIO6 |
| U4-E | Apera 203DJ-C electrode | pH sensing element (12-mo consumable) | BNC → U4 |
| U5 | HiLetgo BME280 | Air temp / RH / pressure (leak warning) | I²C — GPIO8/9 |
| R1 | 4.7 kΩ ¼ W resistor | DS18B20 1-Wire pull-up | DQ ↔ +3V3 (parallel) |

2 ESP32-S3 Pin Assignment

------------------------------------------------------------------------

Every ESP32-S3 GPIO used by SL-NODE-001 is listed below. ADC channels
are called out because the analog sensors must reside on **ADC1** — ADC2
is unusable while Wi-Fi is active (see §5, DDR-02).

| **GPIO** | **Function** | **Net** | **Device.terminal** | **Dir** | **Notes** |
|:---|:---|:---|:---|:---|:---|
| 3V3 | 3.3 V supply out | +3V3 | U2/U3/U4/U5 · VCC | PWR | Regulated rail — all sensor VCC |
| GND | Ground / return | GND | U1–U5 · GND | PWR | Common functional 0 V (star to U1) |
| GPIO4 | 1-Wire (bit-bang) | TEMP_DQ | U2.DQ | I/O | Requires R1 4.7 kΩ pull-up to 3V3 |
| GPIO5 | ADC1_CH4 | TDS_AO | U3.A (signal) | IN | Analog; ADC1 mandatory |
| GPIO6 | ADC1_CH5 | PH_AO | U4.Po (signal) | IN | Analog; ADC1 mandatory |
| GPIO8 | I²C SDA | I2C_SDA | U5.SDA | I/O | Open-drain; BME280 0x76/0x77 |
| GPIO9 | I²C SCL | I2C_SCL | U5.SCL | I/O | Open-drain; BME280 clock |
| GPIO19/20 | Native USB D-/D+ | — | USB-C connector | I/O | Flash + monitor; reserved |

2.1 Reserved / do-not-use pins

The following pins are unavailable on this module/firmware combination.
Per the ESP32-S3 datasheet and Espressif’s hardware-design and GPIO
guidelines:

| **Pin(s)** | **Reason** | **Disposition** |
|:---|:---|:---|
| GPIO0, 3, 45, 46 | Strapping pins — set boot mode, JTAG source, VDD_SPI voltage, and ROM-message routing at reset | Leave unloaded |
| GPIO33–GPIO37 | Carried by the WROOM-1U octal-PSRAM / SPI-flash bus; driving GPIO33 hangs the module | Do not connect |
| GPIO11–GPIO20 | ADC2 — shared with the Wi-Fi radio; conversions fail while Wi-Fi is associated | No analog here; use ADC1 (GPIO1–10) |
| GPIO19, GPIO20 | Native USB D-/D+ used for flashing and serial monitor | Reserved for USB |

3 Netlist

------------------------------------------------------------------------

One row per physical conductor, grouped by net class. Wire colours match
the §4 diagram and are a build/identification aid only — not a
manufacturing requirement. AWG values are recommendations for the
breadboard/perfboard phases.

| **Wire** | **Net** | **From** | **To** | **Class** | **Colour** | **AWG** | **Notes** |
|:---|:---|:---|:---|:---|:---|:---|:---|
| W01 | +3V3 | U1.3V3 | U2.VCC | Power | Red | 24 | 3.3 V → DS18B20 |
| W02 | +3V3 | U1.3V3 | U3.VCC | Power | Red | 24 | 3.3 V → TDS board |
| W03 | +3V3 | U1.3V3 | U4.VCC | Power | Red | 24 | 5 V board run at 3.3 V (DDR-01) |
| W04 | +3V3 | U1.3V3 | U5.VCC | Power | Red | 24 | 3.3 V → BME280 |
| W05 | GND | U1.GND | U2.GND | Ground | Black | 24 | Common 0 V |
| W06 | GND | U1.GND | U3.GND | Ground | Black | 24 | Common 0 V |
| W07 | GND | U1.GND | U4.GND | Ground | Black | 24 | Common 0 V |
| W08 | GND | U1.GND | U5.GND | Ground | Black | 24 | Common 0 V |
| W09 | TEMP_DQ | U1.GPIO4 | U2.DQ | 1-Wire | Gold | 26 | DS18B20 data |
| W10 | TEMP_DQ | U2.DQ | R1.a | Pull-up | Gold | 26 | Tap to pull-up — PARALLEL |
| W11 | +3V3 | R1.b | U1.3V3 | Pull-up | Red | 26 | R1 high side → 3.3 V |
| W12 | TDS_AO | U1.GPIO5 | U3.A | Analog | Green | 26 | TDS analog out (ADC1_CH4) |
| W13 | PH_AO | U1.GPIO6 | U4.Po | Analog | Blue | 26 | pH analog out (ADC1_CH5) |
| W14 | I2C_SDA | U1.GPIO8 | U5.SDA | I²C | Violet | 26 | BME280 data |
| W15 | I2C_SCL | U1.GPIO9 | U5.SCL | I²C | Orange | 26 | BME280 clock |
| W16 | PH_IN | U4.BNC.ctr | U4-E.ctr | Coax | — | coax | High-Z; keep short, away from power |
| W17 | PH_SHLD | U4.BNC.shld | U4-E.shld | Coax | — | coax | Electrode shield / return |
| W18 | USB | Host USB-C | U1.USB | USB | — | cable | Flash/monitor (/dev/cu.usbmodem2101) |

|  |
|----|
| **Caution —** R1 is wired in PARALLEL — across the DS18B20 data line (DQ) and +3V3 — never in series with DQ. A series resistor floats the open-drain bus and produces a permanent −127 °C reading, which also corrupts the TDS value through temperature compensation. The DQ net therefore comprises {U1.GPIO4, U2.DQ, R1.a}, with R1.b tied to 3.3 V. |

4 Board-Level Wiring Diagram

------------------------------------------------------------------------

The board-level interconnect is shown below using IEC 60617 symbols.
Power is distributed by net name (+3V3); each device VCC and the common
0 V return are flagged rather than drawn as a single spanning rail.

*(figure omitted from redacted copy - see source document)*

*Figure 1 — SL-NODE-001 board-level interconnect (symbols per IEC
60617). 0 V is a functional reference, not protective earth. A
full-resolution vector copy (diagram.svg) is delivered alongside this
document.*

5 Design Decision Record

------------------------------------------------------------------------

Each row captures a wiring decision, why it was made, and the failure
mode if it is violated. References point to manufacturer documentation
or the governing standard.

| **ID** | **Decision** | **Rationale** | **If violated** | **Reference** |
|:---|:---|:---|:---|:---|
| **DDR-01** | Sensors powered from 3.3 V, not 5 V | ADC full-scale is ~3.3 V and every calibration constant (TDS K=0.976; pH two-point) was derived at 3.3 V. A 5 V analog output would exceed the ADC input range. | Clipped/over-range ADC; invalid pH & TDS; pin stress | SEN0161 / SEN0244 datasheets; ESP32-S3 datasheet (ADC) |
| **DDR-02** | Analog only on ADC1 (GPIO5, GPIO6) | ADC2 is shared with the Wi-Fi radio; ADC2 conversions fail whenever Wi-Fi is active, and this node is always connected. | Intermittent / garbage analog reads after Wi-Fi associates | ESP-IDF ADC documentation |
| **DDR-03** | I²C on GPIO8 / GPIO9 | Adjacent, non-strapping, ADC1-capable pins; keeps analog pins free and avoids strapping / PSRAM / USB pins. | Boot-strapping conflict or bus on a reserved pin | ESP32-S3 datasheet; ESP-IDF GPIO guide |
| **DDR-04** | R1 4.7 kΩ as a PARALLEL pull-up (DQ ↔ 3V3) | 1-Wire is open-drain and needs an idle-high bus; the pull-up must bridge data to VCC, in parallel with the device. | Series placement → permanent −127 °C fault + corrupted TDS | DS18B20 datasheet (Analog Devices / Maxim) |
| **DDR-05** | Flash & monitor over native USB (GPIO19/20) | WROOM-1U exposes native USB-CDC; firmware sets ARDUINO_USB_CDC_ON_BOOT=1, so no external UART bridge is needed. | No serial/flash path; unnecessary parts | Espressif USB-CDC docs; project platformio.ini |
| **DDR-06** | Avoid strapping (0/3/45/46) and PSRAM bus (33–37) | Strapping pins set boot mode/voltage; GPIO33–37 carry the octal PSRAM/flash bus — driving GPIO33 hangs the module. | Boot failure or module hang | ESP32-S3 & WROOM-1U datasheets |
| **DDR-07** | Single common 0 V (functional earth), star-returned to U1 | A shared reference is required for ratiometric ADC measurement and for I²C; treated as a signal reference, not mains earth. | Offset / noisy analog; I²C errors | IEC 60617 (earthing symbols); design practice |

6 Bring-Up & Verification Checklist

------------------------------------------------------------------------

Perform in order on a freshly assembled unit, before sealing. Each step
has an explicit pass criterion; do not proceed past a failed step. Full
calibration (buffers, constants, storage) is SL-DOC-003; firmware and
topics are SL-DOC-004.

| **\#** | **Step** | **Action** | **Pass criterion** |
|:---|:---|:---|:---|
| 1 | Power-off short check | USB disconnected — ohm 3V3 ↔ GND | No short (≫ kΩ); no dead short to 0 Ω |
| 2 | R1 placement | Confirm R1 bridges DQ ↔ 3V3 (parallel), not in series with DQ | DQ continuous to U2; one R1 leg on DQ, other on 3V3 |
| 3 | USB enumeration | Connect USB-C; check host device list | Port /dev/cu.usbmodem2101 enumerates |
| 4 | Rail voltage | Measure 3V3 → GND with meter | 3.25 – 3.35 V |
| 7 | DS18B20 presence | Read temperature once | Plausible tank temp; NOT −127 °C (−127 °C ⇒ recheck R1 / bus) |
| 8 | I²C scan | Run i2cdetect on the GPIO8/9 bus | BME280 ACKs at 0x76 or 0x77 |
| 9 | TDS sanity | Probe in tank water | ≈150 ppm / ≈290 µS (K=0.976; EC = ppm/0.5) |
| 10 | pH raw sanity | Read raw ADC in pH 7.00 then 4.00 buffer | ≈1510 at 7.00, ≈1241 at 4.00 (~0.011 pH/count) |
| 11 | MQTT publish | Subscribe on broker <EDGE_NODE> | <TOPIC_ROOT>/<NODE_ID>/{temp,tds_raw,tds_ppm,ec_us,ph_raw,ph} update |

|  |
|----|
| **Critical — step 5 —** Before any pH reading, unscrew and remove the storage-solution cap/bottle from the U4-E glass bulb. A capped probe reads ~1260 in every buffer and silently defeats calibration (an hour was lost to this). The bulb must be exposed and wetted. |

|  |
|----|
| **Required — step 6 —** Pre-soak the U4-E electrode in tank water for 1–2 hours before its first calibration, per the Apera specification. Do not chase tenths afterward: ±0.1 pH is the ceiling of this signal chain. |

7 Enclosure & Productization Roadmap

------------------------------------------------------------------------

Three maturity phases carry the design from bench to a sealed in-tank
device. The phases map onto the lifecycle “Phase” column of the Bill of
Materials (SL-DOC-002).

7.1 Phase 1 — Breadboard (current, validated)

Solderless breadboard wired exactly to the §3 netlist. The goal of this
phase is electrical correctness and first calibration. The BOM “In
Production” parts (U1, U2, R1, U3, U4) are proven in this configuration.

7.2 Phase 2 — Soldered prototype → custom carrier PCB

Migrate to perfboard, then to the custom carrier PCB (PCB-SL-001, the
BOM Phase-2 / Unreleased deliverable). The carrier hosts the U1 module
headers, the R1 pull-up, the TDS and pH analog front-ends, the I²C
header for U5, and a single panel-mount BNC footprint for the electrode.
U4-E and U5 are BOM “In Design” pending integration on this board.

7.3 Phase 3 — Sealed in-tank enclosure

A gasketed/potted enclosure rated for continuous immersion. The
controlling constraint is service access: because the pH electrode
(U4-E) is a 12-month consumable, the enclosure must provide a
**serviceable gland/port** that lets the BNC electrode be replaced
without opening the sealed electronics cavity or breaking the potting.
The BME280 (U5) doubles as a leak early-warning — a sudden rise in
interior humidity indicates a seal breach.

| **Roadmap phase** | **BOM lifecycle phase** | **Representative items** |
|:---|:---|:---|
| Phase 1 — Breadboard | In Production | U1, U2, R1, U3, U4 (proven) |
| Phase 2 — Proto / PCB | In Design → Unreleased | PCB-SL-001; integrate U4-E, U5 |
| Phase 3 — Sealed enclosure | Future | Enclosure, serviceable electrode gland, potting, BME280 leak watch |

|  |
|----|
| **Service note —** Size the electrode gland around the Apera 203DJ-C BNC body and budget annual replacement into the enclosure from the start. Store the electrode in 3 M KCl (Apera AI1107) — never DI/pure water; a dried junction is unrecoverable. |
