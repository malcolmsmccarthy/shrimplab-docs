**ShrimpLab**

**Calibration & Commissioning Record**

SL-NODE-001 — ESP32-S3 In-Tank Water-Quality Monitor

| **Document** | Calibration & Commissioning Record |
|----|----|
| **Document number** | SL-DOC-003 |
| **Revision** | D |
| **Date** | 2026-06-17 |
| **Product** | SL-NODE-001 |
| **Subsystem** | pH (U4 / U4-E) + TDS (U3) |
| **Prepared by** | <AUTHOR> |
| **Status** | Calibrated — junction conditioned; two-point re-calibration complete (both points verified in-tank with TDS energized); coupling resolved in firmware |
| **Re-verify due** | Done 2026-06-17 (executed early; junction conditioned ahead of the 06-19 target). Next: spot-check before livestock introduction; annual electrode re-cal 2027-06-14. |
| **Supersedes** | Rev C (2026-06-14) |
| **Rev D changes** | Executed the Rev C §8 re-verification/re-calibration action item (2026-06-17, two days ahead of the 06-19 target — the junction conditioned faster than anticipated). §1 constants updated to the conditioned-electrode two-point values: PH_RAW_AT_7 1492→1505, PH_RAW_AT_4 1224→1246 · §2 slope updated to 86.3 ct/pH (96.4% Nernstian) for the conditioned junction · §6 commissioning verification replaced: both buffer points now read on-target (7.00→7.00, 4.00→4.00) in production configuration with the TDS energized · §8 acid-point conditioning action item closed · §3 three-point linearity not re-measured this session (prior 2026-06-14 characterization retained as historical; this was a two-point re-cal) · §10 added recording the conditioned-junction slope shift. |
| **Related documents** | SL-DOC-001 Wiring · SL-DOC-002 BOM · SL-DOC-004 Firmware Reference (Rev C) · SL-DOC-005 TDS→pH Coupling Tech Note |

**Scope.** This document records the field calibration and commissioning
of the ShrimpLab pH subsystem following installation of the production
Apera 203DJ-C electrode, performed 2026-06-14. It captures the two-point
calibration constants now in firmware, the electrode health metrics, a
three-point linearity characterization, a summary of the TDS→pH coupling
finding and its firmware resolution, and the commissioning verification
with its outstanding action item. The full coupling investigation —
symptom, failed approaches, root-cause capture, and the mitigation
trade-off — is documented separately in SL-DOC-005. Reference
designators (U3, U4, U4-E) match the netlist in SL-DOC-001 and the BOM
in SL-DOC-002.

# 1 Calibration Result

The pH channel uses a fixed two-point linear calibration mapping raw ADC
counts to pH. The Rev D constants were captured 2026-06-17 after the
electrode junction had conditioned under continuous immersion, with the
electrode fully settled at each point (the junction took several minutes
to park; only the fully-parked values were used), the TDS sensor
physically de-energized during the buffer dips to eliminate coupling, at
tank-ambient temperature (~22.6 °C). Two-point session (4.00 / 7.00);
buffers: Biopharm NIST-traceable 4.00 / 7.00 (±0.01). After flashing,
both points were re-read with the TDS re-energized in the same buffers
and read on-target, confirming the firmware mean filter holds the
calibration in production configuration.

| **Constant** | **Value (counts)** | **Buffer mV (settled)** | **Rev C (2026-06-14)** |
|----|----|----|----|
| PH_RAW_AT_7 | 1505 | n/c (Rev C: 1205 mV) | 1492 |
| PH_RAW_AT_4 | 1246 | n/c (Rev C: 986 mV) | 1224 |

These constants are live in firmware (src/main.cpp, validated
2026-06-17). The pH conversion is rawToPH(): pH = 7.0 + (3.0 /
(PH_RAW_AT_7 − PH_RAW_AT_4)) × (raw − PH_RAW_AT_7).

# 2 Electrode Health

- **Slope:** 86.3 counts/pH over the 4→7 calibration span (the
  conditioned-junction re-cal of 2026-06-17), ≈96.4% of ideal Nernstian
  response. This is down from the 90.4 ct/pH (99.6%) measured on the
  fresh electrode at first cal on 2026-06-14, and now sits marginally
  below the Apera certified-fresh 97–102% window. A small slope
  reduction as the junction conditions and the electrode leaves its
  as-new state is expected and benign; the response remains close to
  Nernstian and well within usable range for tank monitoring. See §10.

- **Offset:** the pH-7 point sits at 1505 counts (Rev C: 1492;
  fresh-electrode first cal: 1510 counts). The shift from the Rev C
  value reflects junction conditioning, not a board or wiring change.
  Settled buffer mV was not separately recorded this session; the
  firmware operates on raw counts.

- **Theoretical reference:** ideal Nernstian response at 25 °C is 59.16
  mV/pH; this electrode + DFRobot SEN0161 board chain is consistent with
  that after board gain.

# 3 Three-Point Linearity Characterization

A pH 10.01 buffer was measured to characterize response across the full
range. The electrode is mildly non-linear at the basic extreme —
documented here, not corrected, because it falls far outside the
operating range.

| **Buffer** | **Settled mV** | **Raw counts** | **Segment slope** |
|------------|----------------|----------------|-------------------|
| 4.00       | 986            | 1224           | —                 |
| 7.00       | 1205           | 1492           | 90.4 ct/pH (4→7)  |
| 10.01      | 1437           | 1783           | 95.6 ct/pH (7→10) |

The basic-side segment (7→10) runs ~5.8% hotter than the acid-side
segment (4→7). Consequently the fixed two-point cal over-reports at the
basic extreme: the 10.01 buffer reads 10.27. This is a known, benign
electrode characteristic. The tank operates at pH 6.4–7.1 — centred in
the 4→7 calibration band — so the high-end non-linearity has no effect
on operational readings. A three-point piecewise fit was considered and
deliberately declined as unnecessary for this application.

*Rev D note: this three-point characterization is from the 2026-06-14
fresh-electrode session and was not re-measured during the 2026-06-17
two-point re-calibration (4.00 / 7.00 only). It is retained as the
historical linearity record. The 7→10 segment slope and the 10.01
over-report figure reflect the as-new electrode; the operating-range
calibration that governs tank readings is the conditioned-junction
two-point fit in §1.*

# 4 TDS→pH Coupling — Summary

During calibration the pH channel exhibited unstable readings traced to
the TDS sensor. This section summarizes the finding and its resolution
as they affect sensor placement and firmware; the complete investigation
(evidence, failed approaches, raw-signal capture, and the mitigation
trade-off) is recorded in SL-DOC-005.

## 4.1 Mechanism

The DFRobot SEN0244 TDS board generates an AC excitation via an on-board
CD4060 oscillator (confirmed by the chip marking and the SEN0244
schematic). That oscillator free-runs continuously, and its excitation
couples into the high-impedance (~100 MΩ) pH input. Raw-sample capture
on 2026-06-14 (60 consecutive pH ADC reads, 500 µs apart) showed the
coupled signal is a continuous, symmetric square wave: roughly half the
samples sit low and half high, alternating, with the true pH value at
the midline. The excursion is approximately ±35 ADC counts (≈±0.4 pH)
about the true reading.

## 4.2 Resolution

The coupling is eliminated in firmware by averaging. readADC() takes a
64-sample mean (§5); because the coupling is a symmetric square wave,
the mean converges on its true midline. With this filter, in-tank pH
holds ±≈0.02 with the TDS energized in the same water — matching the
de-energized baseline. Probe spacing in the tank remains good practice
and further reduces the waterborne component, but is no longer required
for a stable reading.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr>
<th><p><strong>MOSFET power-gate — reclassified</strong></p>
<p>A hardware high-side MOSFET to power-gate the SEN0244 during pH
sampling was previously recorded as “unnecessary.” It is now classified
as optional hardware hardening for the Phase-2 carrier PCB (PCB-SL-001):
the firmware mean filter fully resolves the coupling for present
operation (±≈0.02 pH), but a MOSFET physically removes the aggressor
rather than averaging it, and is cheap insurance against future drift
(larger probe, higher TDS, electrode aging). The firmware already
carries the dormant hook (TDS_PWR_PIN / tdsPower, see SL-DOC-004 FW-10);
fitting the MOSFET and setting one constant activates it. Direct GPIO
power-switching of the bare TDS board remains rejected — the board’s
charge-pump inrush exceeds ESP32-S3 GPIO source limits, which is why a
MOSFET (not a GPIO) is specified.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

# 5 Firmware Change — 64-Sample ADC Mean

readADC() returns the mean of 64 samples taken 500 µs apart (~32 ms
total), discarding any value ≤ 10 (a disconnected or floored input). The
mean is the coupling mitigation: a symmetric square wave averages to its
true midline, so the filtered reading equals the uncoupled value. In
clean buffer (no coupling) mean ≈ the raw reading, so the calibration in
§1 is unaffected. Verified in-tank: pH held ±≈0.02 with the TDS
energized in the same water.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr>
<th><p><strong>Correction from Rev B</strong></p>
<p>Rev B of this document recorded a 15-sample median as the mitigation,
on the reasoning that a median rejects AC coupling better than a mean.
The 2026-06-14 raw capture showed this to be the wrong tool for this
signal: a median of a symmetric square wave selects whichever half (high
or low) wins a given batch, producing bimodal hopping between two
clusters (observed in-tank as pH swinging ±≈0.4). A mean cancels the two
halves and converges on the true value. The filter was therefore changed
from a 15-sample median to a 64-sample mean. Full before/after data in
SL-DOC-005.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

# 6 Commissioning Verification

Post-flash readback of the 2026-06-17 conditioned-junction re-cal, each
buffer fully settled and the probe parked (the conditioned junction
settled slowly at the acid point — several minutes to a stable, flat
reading), with the TDS energized to confirm the production
configuration:

| **Buffer** | **Target** | **Read** | **Status** |
|----|----|----|----|
| 7.00 | 7.00 | 7.00 | **PASS — on-target, verified with TDS energized** |
| 4.00 | 4.00 | 4.00 | PASS — on-target, junction conditioned |
| 10.01 | 10.01 | not re-tested | 2-point re-cal; 10.01 not used this session (see §3) |

**Interpretation.** Both calibration points now read on-target with the
TDS energized: 7.00→7.00 and 4.00→4.00. The acid-point offset recorded
at first cal (Rev C: 4.00 reading 3.88 and drifting) has resolved
exactly as Rev C predicted — it was new-electrode junction conditioning,
not a fault. Under continuous immersion the junction settled within two
days, and the conditioned electrode holds both ends of the span. The 7→4
slope settled to 86.3 ct/pH (§2); during the re-cal the parked
acid-point reading was observed to migrate over several minutes before
stabilising, so only the fully-parked values were used for the
constants. The calibration is now valid across the full 4–7 band rather
than anchored solely at the 7.00 end, and is sound for the upcoming
baseline and livestock phases. Because the constants changed at this
re-cal, pH data before and after 2026-06-17 sit on different calibration
regimes and should not be stitched as a single absolute series
(relative/timing features are unaffected).

# 7 Electrode Lifecycle

| **Field** | **Value** |
|----|----|
| Part | APERA-203DJ-C (SKU AI1331), U4-E |
| Install date | 2026-06-14 |
| Replacement due | 2027-06-14 (12-month continuous-duty interval) |
| Storage (out of tank) | Apera AI1107 3M KCl — never DI/pure water |
| Pre-use conditioning | Junction soak in sample/tank water completed prior to first cal |

# 8 Commissioning Checklist

- **☑** Electrode installed, conditioned, two-point calibrated (1505 /
  1246; conditioned-junction re-cal 2026-06-17)

- **☑** Constants flashed and confirmed in firmware; backups saved

- **☑** readADC() 64-sample mean added and flashed (coupling mitigation)

- **☑** TDS coupling characterized (symmetric square wave) and resolved
  in firmware; verified in-tank (±≈0.02 pH, TDS energized same water)

- **☑** Three-point linearity characterized (non-linearity above pH 8
  documented)

- **☑** DS18B20 co-location confirmed non-interfering (1-Wire digital,
  no analog excitation)

- **☑ DONE —** Re-verified and re-calibrated 2026-06-17 (two days ahead
  of the 06-19 target — the junction conditioned faster than projected
  under continuous immersion). pH 4.00 had drifted off-target as
  anticipated; one clean two-point re-calibration was performed with the
  fully-parked values (4.00 and 7.00, Biopharm NIST-traceable buffers,
  TDS de-energized during capture). New constants 1505 / 1246 flashed
  and both points re-verified on-target with the TDS energized (§1, §6).
  Backups saved before the firmware edit.

# 9 Cross-References

- SL-DOC-001 — Netlist / wiring (U3, U4, U4-E, R1; pH on GPIO6, TDS on
  GPIO5, shared 3V3)

- SL-DOC-002 — Bill of Materials (Apera 203DJ-C, SEN0161, SEN0244,
  consumables)

- SL-DOC-004 — Firmware & telemetry reference (rawToPH, readADC
  64-sample mean, FW-10, MQTT state schema)

- SL-DOC-005 — TDS→pH Coupling: Root Cause & Mitigation (full
  investigation)

- TDS calibration unchanged this session: TDS_K = 0.976 (validated
  2026-06-12)

# 10 Conditioned-Junction Slope Shift (Rev D)

Between first cal (2026-06-14, fresh electrode) and the
conditioned-junction re-cal (2026-06-17), the 4→7 span slope fell from
90.4 to 86.3 counts/pH (a ~4.5% reduction), while the calibration span
in raw counts narrowed from 268 (1492→1224) to 259 (1505→1246). Both
reference points shifted upward in raw counts as the junction
conditioned, but by unequal amounts (7-point +13, 4-point +22), which is
what changed the span and hence the slope. A uniform shift would have
been pure offset; the unequal shift is a genuine sensitivity change as
the electrode left its as-new state.

This is recorded, not flagged as a concern: a small downward slope drift
as a glass pH electrode conditions and ages is expected behaviour, the
response remains close to Nernstian (96.4% of ideal), and both points
read on-target after the re-cal. Operationally relevant because it
confirms a single-buffer offset adjustment would have been insufficient
— the span itself moved, so a full two-point re-cal was the correct
action. A practical note from the session: the conditioned junction
settled slowly at the acid point, migrating over several minutes before
parking; calibration constants were taken only from fully-parked
readings to avoid baking in a mid-settle value.
