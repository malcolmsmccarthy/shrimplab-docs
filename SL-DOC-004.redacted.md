**ShrimpLab**

**Firmware Reference**

SL-NODE-001 — ESP32-S3 In-Tank Water-Quality Monitor

| **Document** | Firmware Reference |
|----|----|
| **Document number** | SL-DOC-004 |
| **Revision** | F |
| **Date** | 2026-06-23 |
| **Product** | SL-NODE-001 |
| **Prepared by** | <AUTHOR> |
| **Firmware** | main.cpp — single Arduino sketch (PlatformIO), fleet-parameterized |
| **Status** | Released for build — Phase 1 (breadboard); <NODE_ID> cut over to the production TLS broker 2026-06-18 and publishing live |
| **Supersedes** | Rev E (2026-06-18) |
| **Rev F changes** | §5 / §6.2 / §7 updated for the firmware-audit changes verified on hardware (2026-06-22 to 23). Reconnect is now non-blocking: connectWiFi() and connectMQTT() were rewritten as millis()-gated state machines (FW-06), so sampling holds its 5-second cadence while either link is down — verified across a 70-second broker outage with clean auto-recovery. NTP is now polled without blocking, and MQTT is held until time resolves. A sustained failure still triggers a recovery reboot (Wi-Fi after 5 consecutive failed attempts, MQTT after a sustained streak); the reboot escalation is implemented but not yet bench-fired. §6.2: the /state JSON now omits the water_temp_c and ph fields entirely on an invalid read (a disconnected probe yields no water_temp_c rather than a −127 sentinel), and every field append is bounded against a state\[\] buffer overrun. The water-temperature JSON key was renamed temp_c to water_temp_c for end-to-end consistency with the ingest bridge and the database column (firmware, bridge, and column now share the name). Startup now sets WiFi.mode(WIFI_STA) and setSleep(false), and the BME280 is read once per cycle. Sensor acquisition, conversion, and the pH/TDS calibration constants are unchanged. |
| **Rev E changes** | §5 Network & Connectivity rewritten for the broker cutover (2026-06-18). The node now connects to the new production broker by hostname over mutual TLS instead of the Pi by IP in plaintext: MQTT_SERVER <EDGE_NODE> → <BROKER_HOST>.<INTERNAL_DOMAIN>, MQTT_PORT 1883 → 8883, transport WiFiClient → WiFiClientSecure with CA + client certificate verification (§5.2, §5.3). §5.1 gained a mandatory NTP-sync gate: WiFiClientSecure verifies the broker certificate’s validity dates, which fails on a pre-NTP 1970 clock, so connectMQTT() is held until configTzTime() yields a real epoch. secrets.h gained three PEM credentials (CA_CERT, CLIENT_CERT, CLIENT_KEY) as raw-string literals, kept out of VCS alongside the Wi-Fi macros; setup() installs them via setCACert/setCertificate/setPrivateKey and raises the TLS buffer with setBufferSize(1024) before the first connect. New design note FW-11 records the cutover and the clock dependency. The broker enforces per-node ACLs keyed on the certificate CN (<NODE_CN>), so each node may publish only its own <TOPIC_ROOT>/\<TANK_ID\>/ subtree. Sensor acquisition, conversion, calibration constants, the topic contract (§6), and all other firmware are unchanged. |
| **Rev D changes** | pH re-calibrated on the conditioned junction (2026-06-17): PH_RAW_AT_7 / PH_RAW_AT_4 updated 1492 / 1224 → 1505 / 1246 (§4.1, §4.5), slope updated 90.4 → 86.3 ct/pH (99.6% → 96.4% Nernstian), pH/count slope 0.01119 → 0.01158. FW-04 buffer counts updated. Both points re-verified on-target with the TDS energized; full procedure and the conditioned-junction slope shift in SL-DOC-003 (Rev D). Same-day addition (2026-06-17): two node-state fields — boot_id (esp_random() per boot) and uptime_s (millis()/1000) — added to the JSON state payload (§6.2), enabling downstream reboot-vs-network-loss classification (SL-DOC-006 §5); the state\[384\] buffer was re-checked and retains headroom. FW-07 note amended accordingly. The pH calibration constants and all other firmware are otherwise unchanged. |
| **Related documents** | SL-DOC-001 Wiring Schematic · SL-DOC-002 Bill of Materials (Rev B) · SL-DOC-003 Calibration & Commissioning · SL-DOC-006 Data Pipeline & Logging · SL-DOC-007 Backend & Infrastructure Architecture |
| **Reference standards** | OASIS MQTT v3.1.1 (29 Oct 2014) · Arduino-ESP32 framework |

# 1 Purpose & Firmware Overview

This document describes the firmware running on SL-NODE-001 — a single
Arduino-framework sketch (main.cpp) on the ESP32-S3. The firmware
samples four sensors (three in-tank: temperature, TDS, pH; one
environmental: a BME280), converts each raw reading to an engineering
value in-place, and publishes the results over Wi-Fi by MQTT to a
Mosquitto broker. It is the software counterpart to the wiring in
SL-DOC-001 and the calibration in SL-DOC-003; pin assignments, net
names, and calibration constants are kept identical across all three.

**Control flow.** setup() initialises the serial console, the 1-Wire and
I²C buses, and the network, then connects Wi-Fi and MQTT. loop() first
re-establishes either link if it has dropped and services the MQTT
client, then — on a fixed 5-second cadence — reads all sensors, converts
them, publishes each value to its topic, and prints a formatted
diagnostic line to the serial console.

**Power and ADC.** The board runs at 3.3 V, so every analog conversion
uses a 3.3 V reference over the ESP32-S3 12-bit ADC (raw × 3.3 / 4095).
This is the software side of the 3.3 V hardware decision recorded in
SL-DOC-001 (DDR-01) and is the reason the calibration constants are
valid (see §4 and §7, FW-01).

**Credentials.** Wi-Fi SSID and password are not in the firmware or the
repository; they live in a separate secrets.h header, referenced through
SECRET_WIFI_SSID / SECRET_WIFI_PASS macros and excluded from version
control.

## 1.1 Sensor complement and primary topics

| **Ref** | **Quantity** | **Acquisition** | **Primary topic(s)** |
|----|----|----|----|
| U2 | Tank temperature | 1-Wire (DallasTemperature) | \<id\>/temp |
| U3 | TDS / conductivity | ADC1 → rawToTDS() | \<id\>/tds_ppm, ec_us |
| U4 | Water pH | ADC1 → rawToPH() | \<id\>/ph |
| U5 | Air temp / RH / pressure | I²C (Adafruit_BME280) | \<id\>/ambient_temp, humidity, pressure |

Topics are shown as \<id\>/…; the full base is <TOPIC_ROOT>/\<TANK_ID\>/,
where TANK_ID is set per node at build time (<NODE_ID>, <NODE_ID2>, …). A
combined JSON state topic mirrors these for storage — full contract and
schema in §6.

# 2 Build Configuration & Toolchain

The firmware is a PlatformIO project built for a fleet. A shared \[env\]
base holds the platform, board, framework, memory layout, USB behaviour,
and library versions; one \[env:tankN\] section per node adds a
compile-time TANK_ID and that board’s USB port, so a single codebase
flashes every tank and reproduces each validated binary.

## 2.1 Build settings (platformio.ini)

| **Setting** | **Value** | **Notes** |
|----|----|----|
| platform | espressif32 | Espressif 32-bit Arduino platform |
| board | esp32-s3-devkitc-1 | ESP32-S3 target (WROOM-1U module per SL-DOC-001) |
| framework | arduino | Arduino-ESP32 core |
| board_build.flash_size | 16MB | Matches the 16 MB module |
| …arduino.memory_type | qio_opi | QIO flash + octal PSRAM (occupies GPIO33–37) |
| build_flags (base) | ARDUINO_USB_CDC_ON_BOOT=1, ARDUINO_USB_MODE=1 | Native USB-CDC console + flashing on boot |
| build_flags (per tank) | -D TANK_ID=\\"tankN\\" | Node identity → topic prefix, client ID, JSON tank field |
| monitor_speed | 115200 | Serial console baud (shared) |
| upload / monitor_port | /dev/cu.usbmodem2101 | Per-tank env (this node = <NODE_ID>) |

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr>
<th><p><strong>Why the USB-CDC flags</strong></p>
<p>ARDUINO_USB_CDC_ON_BOOT=1 and ARDUINO_USB_MODE=1 route the serial
console and flashing through the ESP32-S3 native USB (GPIO19/20) instead
of a UART bridge. Without them, Serial does not enumerate over USB on
boot and the /dev/cu.usbmodem port will not appear. This is the firmware
half of the native-USB decision in SL-DOC-001 (DDR-05).</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr>
<th><p><strong>Fleet build &amp; flash</strong></p>
<p>One codebase serves every tank. Add an [env:tankN] block per node —
build_flags = ${env.build_flags} -D TANK_ID=\"tankN\" plus that board’s
upload_port — and flash a specific node with pio run -e tankN -t upload.
Because each environment compiles its own TANK_ID, two boards cannot
share an MQTT client ID (which would make Mosquitto disconnect them in a
loop).</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

## 2.2 Library dependencies (lib_deps)

| **Library** | **Version** | **Purpose** |
|----|----|----|
| milesburton/DallasTemperature | ^4.0.6 | DS18B20 temperature, over OneWire |
| paulstoffregen/OneWire | ^2.3.8 | 1-Wire bus driver for the DS18B20 |
| knolleary/PubSubClient | ^2.8.0 | MQTT client — implements MQTT 3.1.1 (fixes §6 to that version) |
| adafruit/Adafruit BME280 Library | ^2.3.0 | BME280 air temp / humidity / pressure (I²C) |

PubSubClient speaks MQTT 3.1.1 only; this is what fixes the message
contract in §6 to the OASIS 3.1.1 standard rather than 5.0.

# 3 Pin & Peripheral Map

GPIO assignments are defined at the top of main.cpp and are identical to
the netlist in SL-DOC-001. All analog channels are on ADC1, which is
mandatory while Wi-Fi is active (ADC2 is unavailable — SL-DOC-001
DDR-02).

| **GPIO** | **Firmware symbol** | **Peripheral** | **Device** | **Notes** |
|----|----|----|----|----|
| 4 | ONE_WIRE_BUS | 1-Wire (open-drain) | U2 DS18B20 | Needs R1 4.7 kΩ pull-up to 3V3 |
| 5 | TDS_PIN | ADC1 (analog in) | U3 TDS | ADC1_CH4; read by readADC() |
| 6 | PH_PIN | ADC1 (analog in) | U4 pH | ADC1_CH5; read by readADC() |
| 8 | Wire SDA | I²C data | U5 BME280 | Set by Wire.begin(8, 9) |
| 9 | Wire SCL | I²C clock | U5 BME280 | BME280 ACKs at 0x76 or 0x77 |
| (10–13) | TDS_PWR_PIN (opt.) | Digital out (gate) | TDS power-gate MOSFET | Unused on breadboard (−1); see FW-10 |

I²C uses non-default pins: Wire.begin(8, 9) explicitly remaps SDA→GPIO8
and SCL→GPIO9 before the BME280 is probed.

# 4 Sensor Acquisition & Conversion

Each measurement is acquired raw, then converted to an engineering value
by a dedicated function. The calibration constants below are
compile-time \#defines; the procedures that produced them are documented
in SL-DOC-003.

## 4.1 Calibration constants

<table>
<colgroup>
<col style="width: 23%" />
<col style="width: 16%" />
<col style="width: 30%" />
<col style="width: 29%" />
</colgroup>
<thead>
<tr>
<th><p><strong>Constant</strong></p></th>
<th><p><strong>Value</strong></p></th>
<th><p><strong>Meaning</strong></p></th>
<th><p><strong>Source (SL-DOC-003)</strong></p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>TDS_K</p></td>
<td><p>0.976</p></td>
<td><p>TDS probe scale factor</p></td>
<td><p>Handheld TDS-3 cross-check @ ~140 ppm</p></td>
</tr>
<tr>
<td><p>PH_RAW_AT_7</p></td>
<td><p>1505.0</p></td>
<td><p>Raw ADC count in pH 7.00 buffer</p></td>
<td><p>Two-point re-cal, conditioned junction (2026-06-17)</p></td>
</tr>
<tr>
<td><p>PH_RAW_AT_4</p></td>
<td><p>1246.0</p></td>
<td><p>Raw ADC count in pH 4.00 buffer</p></td>
<td><p>Two-point re-cal, conditioned junction (2026-06-17)</p></td>
</tr>
<tr>
<td><p>READ_INTERVAL</p></td>
<td><p>5000</p></td>
<td><p>Sample/publish cadence (ms)</p></td>
<td><p>Design choice</p></td>
</tr>
<tr>
<td colspan="4"><p><strong>Calibration superseded this
revision</strong></p>
<p>PH_RAW_AT_7 and PH_RAW_AT_4 changed from 1492 / 1224 (Rev C,
production electrode at first cal) to 1505 / 1246 following
re-calibration of the now-conditioned Apera 203DJ-C junction on
2026-06-17. The full procedure, electrode health (slope 86.3 ct/pH =
96.4% Nernstian), and the conditioned-junction slope shift are in
SL-DOC-003 (Rev D). The pH conversion math (§4.5) is unchanged; only the
two anchor counts moved. (Rev C had previously moved them from 1510 /
1241 on the original electrode.)</p></td>
</tr>
</tbody>
</table>

## 4.2 ADC sampling — readADC()

Both analog channels share one sampler. It takes 64 reads 500 µs apart
(~32 ms total), discards any value ≤ 10 (a disconnected or floored
input), and returns the integer mean of the survivors — or 0 if none
qualified. The 64-sample mean is deliberate and is the firmware
mitigation for TDS→pH coupling: see FW-10 and the note below.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr>
<th><p>int readADC(int pin) {</p>
<p>// 64-sample MEAN. The SEN0244 TDS board's CD4060 excitation</p>
<p>// couples into the high-Z pH input as a SYMMETRIC square wave</p>
<p>// (~+/-35 counts about the true value). A mean averages that</p>
<p>// square wave back to its true midline; a median cannot (it</p>
<p>// lands on whichever half wins a batch -&gt; bimodal hopping).</p>
<p>// In clean water (no coupling) mean == reading, so the</p>
<p>// calibration in 4.1 is unaffected.</p>
<p>const int N = 64;</p>
<p>long sum = 0; int n = 0;</p>
<p>for (int i = 0; i &lt; N; i++) {</p>
<p>int val = analogRead(pin);</p>
<p>if (val &gt; 10) { sum += val; n++; }</p>
<p>delayMicroseconds(500);</p>
<p>}</p>
<p>if (n == 0) return 0;</p>
<p>return (int)(sum / n);</p>
<p>}</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr>
<th><p><strong>Why a mean, not a median</strong></p>
<p>Rev B used a 15-sample median to fight the coupling. Characterization
on 2026-06-14 (60-sample raw capture) showed the coupling is a
continuous, symmetric square wave that swings equally above and below
the true pH. A median of such a signal selects whichever half won that
batch and so hops between two clusters; a mean cancels the two halves
and converges on the true midline. With the 64-sample mean, in-tank pH
with the TDS energized in the same water holds ±≈0.02 pH (vs ±≈0.4 with
the median). Full investigation in SL-DOC-003 §4–5 and FW-10.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

## 4.3 Temperature — DS18B20

Read through DallasTemperature over OneWire:
sensors.requestTemperatures() then getTempCByIndex(0). A reading of −127
°C is the library bus-fault sentinel; the firmware guards against it
(temperature is only published when it exceeds −100 °C, and TDS
compensation falls back to 25 °C). This probe is also the temperature
source for TDS compensation.

## 4.4 TDS / conductivity — rawToTDS()

The raw count is converted to voltage at 3.3 V / 12-bit,
temperature-compensated, passed through the DFRobot conductivity
polynomial, scaled by the TDS factor (0.5), and multiplied by the
calibrated TDS_K. The conductivity topic ec_us is published as tds_ppm /
0.5.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr>
<th><p>float rawToTDS(int raw, float tempC) {</p>
<p>if (tempC &lt; -100) tempC = 25.0;</p>
<p>float voltage = raw * 3.3 / 4095.0;</p>
<p>float comp = 1.0 + 0.02 * (tempC - 25.0);</p>
<p>float v = voltage / comp;</p>
<p>float ppm = (133.42*v*v*v - 255.86*v*v + 857.39*v) * 0.5;</p>
<p>return ppm * TDS_K; // TDS_K = 0.976</p>
<p>}</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr>
<th><p><strong>TDS calibration — as built</strong></p>
<p>TDS_K = 0.976 was set by matching a handheld TDS-3 meter at ~140 ppm
in tank water at 22 °C (validated 6/12) — not by the GravityTDS 707 ppm
serial calibration. The polynomial originates in DFRobot’s GravityTDS
library, but the library itself is not a dependency; the math is inlined
here and scaled by the handheld-derived K. Note: temperature
compensation is applied to the voltage before the polynomial; the
upstream library applies it to EC after. The two are identical at 25 °C
and differ slightly away from it, but K was calibrated at tank
temperature, so the in-tank reading is correct where it
matters.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

## 4.5 pH — rawToPH()

A straight two-point linear interpolation in raw ADC counts between the
pH 7.00 and pH 4.00 calibration points. The slope is (7−4)/(1505−1246) ≈
0.01158 pH/count; an unset low point (PH_RAW_AT_4 \< 0) returns −1 as an
“uncalibrated” sentinel, which suppresses the pH publish.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr>
<th><p>float rawToPH(int raw) {</p>
<p>if (PH_RAW_AT_4 &lt; 0) return -1.0;</p>
<p>float slope = (7.0 - 4.0) / (PH_RAW_AT_7 - PH_RAW_AT_4);</p>
<p>return 7.0 + slope * (raw - PH_RAW_AT_7);</p>
<p>}</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr>
<th><p><strong>pH calibration — as built</strong></p>
<p>PH_RAW_AT_7 = 1505 and PH_RAW_AT_4 = 1246 were taken on the
conditioned Apera 203DJ-C junction (2026-06-17), on fully-settled/parked
readings with TDS de-energized during the buffer dips, then re-verified
on-target with TDS re-energized in the same buffers. ±0.1 pH is the
ceiling of this signal chain; do not chase tenths. Full procedure, the
conditioned-junction slope shift, and the storage-cap caution are in
SL-DOC-003 (Rev D).</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

# 5 Network & Connectivity

The node is a Wi-Fi station that publishes to a fixed broker on the LAN
over a mutually-authenticated TLS connection. Both links reconnect
without blocking the main loop (millis()-gated), so sampling continues
at its normal 5-second cadence while either is down; a sustained outage
triggers a recovery reboot (see §7, FW-06).

## 5.1 Wi-Fi and time

connectWiFi() is a non-blocking state machine: it opens a WiFi.begin()
association window and polls for WL_CONNECTED without stalling the loop,
rebooting after five consecutive failed attempts to recover a wedged
radio. On the up edge it prints the assigned IP and configures time from
NTP: configTzTime("CST6CDT,M3.2.0,M11.1.0", "pool.ntp.org",
"time.nist.gov"). The POSIX TZ string sets US Central time for the
serial console; the JSON state record carries a separate UTC
epoch-seconds timestamp (§6). Time sync is now a hard prerequisite, not
just a console nicety: connectWiFi() blocks after configTzTime() until
time(nullptr) returns a real epoch (guarded against the pre-sync 1970
value), because the TLS handshake in §5.2 validates the broker
certificate’s notBefore/notAfter dates and a 1970 clock makes every
certificate appear not-yet-valid. The node will not attempt MQTT until
the clock is set.

## 5.2 MQTT client

A PubSubClient runs over a WiFiClientSecure carrying
client-authenticated TLS. The client ID is "<DATABASE>-" TANK_ID — unique
per node, which matters because two clients sharing an ID make the
broker disconnect them in a loop. connectMQTT() retries every 2 seconds
until connected, printing the client state code on failure; mqtt.loop()
is serviced every iteration to keep the connection alive. Before the
first connect, setup() installs the trust material on the secure client
— espClient.setCACert(CA_CERT) to verify the broker,
espClient.setCertificate(CLIENT_CERT) and
espClient.setPrivateKey(CLIENT_KEY) to present this node’s identity, and
espClient.setBufferSize(1024) to give the handshake room for the
certificate chain. The three PEM credentials live in secrets.h as
raw-string literals, out of version control alongside the Wi-Fi macros
(§5.3).

| **Network parameter** | **Value** | **Notes** |
|----|----|----|
| Broker host | <BROKER_HOST>.<INTERNAL_DOMAIN> | Mosquitto on <BROKER_HOST> (<BROKER_CT>, <BROKER_HOST>); resolved by DNS |
| Broker port | 8883 | MQTT over TLS (MQTTS) |
| Client ID | <DATABASE>-\<TANK_ID\> | Per node — unique, prevents broker kicks |
| Transport | Mutual TLS | TLS 1.2+, CA-verified broker, client-cert auth; CN-based ACL |
| Wi-Fi credentials | secrets.h | SECRET_WIFI_SSID / \_PASS, not in VCS |
| Time | NTP + CST6CDT | Console timestamps only |

Node IP is DHCP-assigned (<LAN_IP> in the reference build). There
is no last-will and no retained message — see §6.

## 5.3 TLS credentials & broker trust

The secure connection is mutually authenticated: the node verifies the
broker, and the broker verifies the node. Three PEM credentials carry
this, all issued from the ShrimpLab private CA and stored in secrets.h
as raw-string (R"EOF(...)EOF") literals, excluded from version control
alongside the Wi-Fi macros. CA_CERT is the CA certificate the node
trusts; the broker’s server certificate must chain to it or the
handshake fails (mbedTLS error ‑0x2700, surfaced as ‑9984). CLIENT_CERT
and CLIENT_KEY are this node’s own certificate and private key (subject
CN node-\<TANK_ID\>, e.g. <NODE_CN>), presented to the broker on
connect.

Broker-side enforcement. The Mosquitto broker runs with allow_anonymous
false and require_certificate true, and maps the certificate CN to the
MQTT username (use_identity_as_username). An ACL then restricts each
node’s CN to its own topic subtree, so <NODE_CN> may publish only under
<TOPIC_ROOT>/<NODE_ID>/ and is denied any other tank’s topics at the broker
regardless of what TANK_ID the firmware was built with. Identity is
therefore enforced by the certificate, not by the self-declared client
ID. Certificate provisioning, the CA, and the broker configuration are
documented in the backend architecture reference (SL-DOC-007).

# 6 MQTT Topic Contract

The node is publish-only. Every topic sits under the base
<TOPIC_ROOT>/\<TANK_ID\>/ (e.g. <TOPIC_ROOT>/<NODE_ID>/). It publishes twice per
reading: individual scalar topics for live dashboards, and one combined
JSON state object for storage. All publishes are QoS 0, not retained,
with no last-will, per the OASIS MQTT v3.1.1 standard that PubSubClient
implements.

## 6.1 Scalar topics (one value per topic)

Each payload is an ASCII decimal string (String(value).c_str()).
Sub-topics below sit under the <TOPIC_ROOT>/\<TANK_ID\>/ base.

| **Sub-topic** | **Payload** | **Unit** | **Source**    | **Published when**         |
|---------------|-------------|----------|---------------|----------------------------|
| temp          | float       | °C       | DS18B20       | tempC \> −100 (valid read) |
| tds_raw       | int         | count    | readADC(TDS)  | Always                     |
| tds_ppm       | float       | ppm      | rawToTDS()    | Always                     |
| ec_us         | float       | µS/cm    | tds_ppm / 0.5 | Always                     |
| ph_raw        | int         | count    | readADC(PH)   | Always                     |
| ph            | float       | pH       | rawToPH()     | ph ≥ 0 (calibrated)        |
| ambient_temp  | float       | °C       | BME280        | BME present                |
| humidity      | float       | %RH      | BME280        | BME present                |
| pressure      | float       | hPa      | BME280        | BME present                |

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr>
<th><p><strong>Subscriber expectations</strong></p>
<p>Three topics are conditional: temp drops out on an invalid −127 °C
read, ph drops out if uncalibrated, and the three BME280 topics are
absent if the sensor is not detected. Subscribers must tolerate missing
topics rather than assume a fixed set every cycle. Because publishes are
QoS 0 and not retained, a late-joining subscriber sees nothing until the
next 5-second cycle and the broker holds no last value. Humidity is also
the enclosure leak early-warning referenced in SL-DOC-001 §7.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

## 6.2 JSON state topic — <TOPIC_ROOT>/\<TANK_ID\>/state

One JSON object per reading, the storage-oriented mirror of the scalar
topics. Keys are unit-suffixed (so the unit lives in the name, never in
the value), and a tank field plus a source timestamp make each record
self-describing — a clean fit for a time-series database tag/column.
Built with snprintf (no JSON library).

| **Key** | **Type** | **Unit** | **Meaning** | **When** |
|----|----|----|----|----|
| tank | string | — | Node identity (= TANK_ID) | Always |
| ts | int | epoch s | Source time, UTC (Unix seconds) | Clock synced |
| temp_c | float | °C | Tank water temperature | temp \> −100 |
| tds_raw | int | count | Mean TDS ADC | Always |
| tds_ppm | float | ppm | Total dissolved solids | Always |
| ec_us | float | µS/cm | Conductivity (tds_ppm / 0.5) | Always |
| ph_raw | int | count | Mean pH ADC | Always |
| ph | float | pH | Water pH | ph ≥ 0 |
| air_temp_c | float | °C | Enclosure air temperature | BME present |
| humidity_pct | float | %RH | Enclosure humidity | BME present |
| pressure_hpa | float | hPa | Barometric pressure | BME present |
| boot_id | uint32 | — | Random per-boot id (esp_random()); a change across a data gap = node rebooted | Always |
| uptime_s | int | s | Seconds since boot (millis()/1000); continues across a network blip, resets on reboot | Always |

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr>
<th><p><strong>Timestamp &amp; key notes</strong></p>
<p>ts is UTC Unix epoch seconds from time(nullptr); it is omitted on a
pre-NTP boot reading (guarded by epoch &gt; 1700000000) rather than
emitting a false 1970 time, so an ingester falls back to arrival time
for those. The JSON keys are renamed from the scalar topic names:
temp→water_temp_c, ambient_temp→air_temp_c, humidity→humidity_pct,
pressure→pressure_hpa; tds_raw, tds_ppm, ec_us, ph_raw, and ph are
unchanged. The node also emits four derived psychrometric keys when the
BME280 is present (dew_point_c, abs_humidity_gm3, vpd_kpa), and two
node-state keys on every record: boot_id (a random per-boot id) and
uptime_s (seconds since boot). These let a downstream consumer
distinguish a node reboot (boot_id changes, uptime resets) from a
network-only outage (both unchanged across the gap) — see SL-DOC-006 §5.
Example record:
{"tank":"<NODE_ID>","ts":1718257126,"water_temp_c":23.12,"tds_raw":425,"tds_ppm":136,"ec_us":272,"ph_raw":1311,"ph":4.78,"boot_id":3481287285,"uptime_s":1042}</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

# 7 Runtime Behaviour & Design Notes

**Cadence.** The main loop checks connectivity and services MQTT every
iteration, but the sense-and-publish block runs only every READ_INTERVAL
(5000 ms), gated by a millis() timer rather than delay(), so the MQTT
keepalive is serviced continuously between samples.

**Serial diagnostics.** At 115200 baud the firmware prints two
timestamped lines per cycle: a \[TANK\] line (temperature in °C/°F, TDS
in ppm with the raw mV, EC in µS, pH with its raw mV) and, when the
BME280 is present, an \[AIR\] line (air temp, relative humidity with
computed dew point, barometric pressure). Timestamps come from NTP via
ts(); psychrometric helpers use the WMO Magnus formula.

## 7.1 Firmware design notes

Each row records a firmware decision, why it holds, and its operational
implication — the software analogue of the SL-DOC-001 design-decision
record.

| **ID** | **Decision / behaviour** | **Rationale** | **Implication** |
|----|----|----|----|
| **FW-01** | Convert at 3.3 V / 12-bit (raw × 3.3 / 4095) | The board is a 3.3 V ESP32-S3 with a 12-bit ADC; the GravityTDS library defaults to 5 V / 10-bit (Arduino Uno). | Using the library defaults would mis-scale voltage ~4× and push the TDS K out of its valid range. A near-unity K (0.976) confirms correct scaling. |
| **FW-02** | 64-sample ADC mean with a ≤10 floor guard | Rejects disconnected/floating inputs and — critically — averages out the TDS→pH excitation coupling (a symmetric square wave). See FW-10. | ~32 ms per analog channel per cycle (64 × 500 µs); returns 0 if every sample is floored. Replaces the Rev B 15-sample median, which mishandled the symmetric coupling. |
| **FW-03** | TDS K from a handheld cross-check, not 707 ppm serial cal | Pragmatic field calibration against a known tank value; no calibration UI in firmware. | K is a compile-time constant; re-derive and re-flash to recalibrate. Method recorded in SL-DOC-003. |
| **FW-04** | pH by two-point raw interpolation, not the vendor offset formula | Direct and transparent; uses the actual buffer counts (1505 / 1246). | ±0.1 pH ceiling; an unset low point returns −1 and suppresses the pH publish. |
| **FW-05** | Publish only on a valid read (temp, pH, BME280) | Avoids emitting garbage values (−127 °C, uncalibrated pH, or a missing sensor). | Topic set varies per cycle; subscribers must tolerate gaps (§6). |
| **FW-06** | Non-blocking Wi-Fi / MQTT reconnect | Simple and robust for a single always-on node on a trusted LAN. | Reconnect is millis()-gated and does not block the loop, so sampling holds its 5-second cadence while either link is down — verified across a 70-second broker outage with clean auto-recovery. NTP is polled without blocking; MQTT is held until time resolves. A sustained failure triggers a recovery reboot: Wi-Fi after 5 consecutive failed attempts, MQTT after a sustained streak (escalation implemented, not yet bench-fired). |
| **FW-07** | QoS 0, no retain, no last-will | Minimal footprint for a 5-second telemetry stream. | No broker-side last value; late subscribers wait one cycle. Add retain/LWT if a dashboard needs last-known state. (Note: as of 2026-06-17 the JSON state record carries boot_id and uptime_s — see §6.2 — which let a consumer detect a missed/rebooted node from the data stream itself, short of true LWT.) |
| **FW-08** | Fleet identity from a compile-time TANK_ID | One codebase flashes every tank; a per-tank build env sets the id. | Drives the topic prefix, the MQTT client ID, and the JSON tank field from one symbol — boards cannot collide on a client ID. |
| **FW-09** | Combined JSON state topic with a source timestamp | Storage-oriented mirror of the scalars; one self-describing record per reading. | ts is UTC epoch seconds, omitted before NTP sync. Point a database ingester (Telegraf / Node-RED) at this single topic. |
| **FW-10** | TDS→pH coupling resolved by mean filter; MOSFET power-gate hook in place | The SEN0244 CD4060 excitation free-runs and couples into the high-Z pH input as a continuous symmetric square wave (±≈35 counts). Time-multiplexing was tried and failed (no quiet window exists); a mean averages the square wave to its true midline. | readADC()’s 64-sample mean holds in-tank pH to ±≈0.02 with TDS energized in the same water. tdsPower()/TDS_PWR_PIN (−1 on breadboard) are a dormant hook: set TDS_PWR_PIN to a free GPIO (10–13) driving a high-side MOSFET on the SEN0244 3V3 to physically gate the oscillator on the perfboard/PCB build. Full investigation in SL-DOC-003 §4–5. |
| **FW-11** | Broker connection over mutual TLS by hostname (2026-06-18 cutover) | A sellable product cannot ship plaintext, unauthenticated telemetry on a shared/Wi-Fi network. The node now CA-verifies the broker and presents its own client certificate; the broker enforces a per-node CN-based topic ACL. Hostname (not IP) is used so the certificate’s name matches without an IP-SAN workaround. | TLS requires a valid clock, so MQTT is gated on NTP sync (§5.1). Certs live in secrets.h (out of VCS) and must chain to CA_CERT. A wrong/expired cert or unsynced clock yields handshake error ‑9984. Provisioning per node 2–12 and the CA/broker config are in SL-DOC-007. |

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr>
<th><p><strong>If you change one thing, change it here</strong></p>
<p>The single most load-bearing line in the firmware is the analog
scaling raw × 3.3 / 4095 (FW-01). It encodes the 3.3 V / 12-bit ESP32-S3
ADC and underpins both the TDS and pH conversions and every calibration
constant in §4. Keep it in lock-step with the 3.3 V hardware decision in
SL-DOC-001 (DDR-01).</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>
