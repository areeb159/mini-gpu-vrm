# VRM Rev 1: Design Notes

Detailed design rationale and hand calculations for the 12 V → 1.0 V TPS546D24A
power stage. Values come from the Rev 1 schematic, layout and BOM, and from the
TI TPS546D24A datasheet (SLUSDN4A) and Coilcraft SER2000 datasheet.
Estimates and assumptions are labeled.

---

## 1. Buck converter overview

The board is a synchronous buck converter: the high-side MOSFET connects 12 V to
the inductor for a fraction D of each switching period, then the low-side MOSFET
connects the inductor to ground. The switch node (SW) is a 0–12 V square wave at
550 kHz; the LC output filter averages it to VOUT ≈ D × VIN = 1.0 V.

GPU and processor cores need ~1 V at very high current. Distributing power at 12 V
keeps distribution current (and I²R loss) low, and a point-of-load buck converter
placed next to the load does the final conversion. A linear regulator would
dissipate (12 − 1) V × IOUT, roughly 92% of the input power, so switching
conversion is required.

Frequency choice: 550 kHz (set by the MSEL1 pin-strap) balances passive size against
switching loss. Higher frequency shrinks L and C but increases switching and
gate-drive loss; lower frequency does the opposite.

---

## 2. Controller / power stage: TI TPS546D24A

| Parameter (datasheet, typ) | Value |
|---|---|
| High-side / low-side RDS(on) | 4.5 mΩ / 0.9 mΩ (25 °C) |
| Max output current | 40 A |
| Switching frequency range | 225 kHz – 1.5 MHz |
| Minimum on-time | 20 ns |
| Control | Average current mode with input feedforward |
| Package | 40-pin LQFN-CLIP, 5 × 7 mm, 0.5 mm pitch |
| θJA | 28.9 °C/W (JEDEC) |

Selection rationale:
- Integrated MOSFETs keep the gate-drive and switching loops inside the package, reducing layout risk.
- 40 A rating gives 2× margin over the 20 A maximum target.
- The low-side FET has much lower RDS(on), which matches the ~92% low-side conduction time at D ≈ 8%.
- PMBus telemetry (VOUT, IOUT, temperature, faults) and configuration.
- Pin-strap configuration allows operation without firmware.
- Multiphase stacking supports a two-phase Rev 2.
- A TI EVM reference layout is available.

Trade-off: the 0.5 mm pitch LQFN requires machine assembly.

---

## 3. Inductor: Coilcraft SER2009-301ML

| Parameter | Value |
|---|---|
| Inductance | 0.30 µH ±20% |
| DCR | 0.63 mΩ typ / 0.74 mΩ max |
| Isat (10% drop) | 100 A |
| Irms | 41 A (20 °C rise), 54 A (40 °C rise) |

- 300 nH gives 5.56 A p-p ripple (28% of 20 A, within the usual 20–40% target).
- Peak current at 20 A (22.8 A) is far below Isat and below the 26 A overcurrent fault.
- Low DCR keeps inductor copper loss to ~0.25 W at 20 A.
- Alternative considered: Würth 744306030 (Isat 22.2 A, insufficient margin).

Too little inductance increases ripple current, output ripple and RMS loss; too much slows load-step response and increases size.

---

## 4. Input and output capacitors

**Input (12 V)**

| Ref | Value | Role |
|---|---|---|
| C6, C7, C8 | 6.8 nF X7R (0603, 0603, 0402) | Lowest-ESL high-frequency decoupling, closest to PVIN/PGND |
| C2–C5 | 4 × 22 µF 25 V X5R 1210 | Supply the pulsed high-side current; 25 V rating for DC-bias derating and spike margin |
| C1 | 100 µF 25 V aluminum | Bulk storage and damping of input cable inductance |

The input loop (input caps → high-side FET → low-side FET → PGND) carries the
fastest di/dt on the board, so its area is minimized, with C6–C8 and C2 closest to the pins.

**Output (1.0 V)**

| Ref | Value | Role |
|---|---|---|
| C10–C13, C16–C19 | 8 × 100 µF 6.3 V X5R 1206 | Low ESR/ESL output filter and transient charge reservoir |

Effective capacitance after DC-bias derating is **assumed** at ~80 µF per capacitor
(~640 µF total). Output capacitance also sets the voltage-loop gain in the
compensation selection.

---

## 5. Configuration, feedback and support circuitry

**Pin-straps (single resistor to AGND)**

| Ref | Pin | Value | Setting |
|---|---|---|---|
| R7 | VSEL | 31.6 kΩ | VOUT = 0.50 V + 0.05 V × code 10 = 1.00 V |
| R8 | MSEL1 | 56.2 kΩ | 550 kHz, compensation setting 23 (I-gain 6, V-gain 2) |
| R5 | MSEL2 | 21.5 kΩ | Stand-alone single phase, OC warn 20 A / fault 26 A, 3 ms soft-start |
| R6 | ADRSEL | 4.64 kΩ | PMBus address 0x10 |

- Compensation: the datasheet method gives a current-loop gain target of 39.4 × L(µH) × fsw(MHz) = 39.4 × 0.3 × 0.55 ≈ 6.5 → setting 6, and a voltage-loop gain of ~2 for this output capacitance. MSEL1 was changed from 12.1 kΩ (I-gain 4) to 56.2 kΩ to meet this. Compensation can also be overridden over PMBus.
- MSEL2 must be populated: the TI EVM leaves it floating, which selects 2-phase master mode.

**Remote sense:** VOSNS/GOSNS sense the output at the output capacitors, routed as
a pair. R13 (0 Ω) ties GOSNS to PGND at the sense point; C22 (100 pF) filters noise.

**Support circuitry**

| Ref | Function |
|---|---|
| C9 100 nF, R1 0 Ω | Bootstrap supply for the high-side gate driver; R1 can be replaced with a few ohms to slow the SW edge |
| R2 10 Ω, C15 1 µF | AVIN RC filter (corner ≈ 16 kHz) |
| R3 30 kΩ, R4 7.5 kΩ, C14 100 nF | EN/UVLO divider: turn-on ≈ 1.1 V × (30 k + 7.5 k)/7.5 k = 5.5 V |
| C20 4.7 µF | VDD5 internal regulator (gate drive) |
| C21 2.2 µF | BP1V5 internal regulator, returned to DRTN |
| R14 0 Ω | Single-point AGND–PGND tie at the device |

**PMBus header J3:** 1 = 3V3, 2 = PGND, 3 = SDA, 4 = SCL, 5 = ALERT, 6 = PGOOD.
R10–R12 (4.7 kΩ) pull up SDA/SCL/ALERT and R9 (10 kΩ) pulls up PGOOD to the host's 3.3 V logic supply.

---

## 6. Stackup

JLC04161H-7628, ~1.6 mm, 1 oz outer / 0.5 oz inner, 0.21 mm prepreg.

| Layer | Use |
|---|---|
| L1 Top | Components; VIN, SW, VOUT, PGND pours |
| L2 | Solid PGND plane |
| L3 | PMBus routing (shielded from SW by L2), AGND link |
| L4 Bottom | PGND pour; VOSNS/GOSNS sense pair |

A continuous ground plane directly under the power layer (thin 0.21 mm prepreg)
gives every high-current loop a return path directly beneath it, minimizing loop
area and radiated noise. Inner-layer signal routing keeps PMBus away from SW.

---

## 7. Power and thermal layout

- Placement follows the TI EVM: input caps at the VIN/PGND corner, inductor adjacent to the SW pins, output caps in a row toward J2.
- Polygon pours for VIN, SW, VOUT and PGND.
- SW copper area minimized; no vias in the SW pour; PMBus routed on L3, shielded from SW by the L2 ground plane.
- Thermal pad (pad 41) with 11 × 0.2 mm vias into L2/L4 ground copper, tented on the bottom to prevent solder wicking.
- Two PGND vias per capacitor ground pad; 45 vias total, all tented.
- All components on top for single-sided assembly. Board 81 × 46 mm.

Design rules: 0.2 mm clearance and minimum width, 0.6/0.3 mm vias, 0.25 mm hole-to-hole,
0.1 mm mask sliver, 0.15 mm silkscreen, minimum hole 0.2 mm (thermal vias).

Final DRC: 0 clearance, short, unrouted, width or hole violations; 2 cosmetic
silkscreen items from U1's pin-1 marker accepted.

---

## 8. Hand calculations (estimates)

Inputs: VIN = 12 V, VOUT = 1.00 V, fsw = 550 kHz, L = 300 nH, RDS(on) HS/LS = 4.5/0.9 mΩ (25 °C), DCR = 0.63 mΩ.

### Duty cycle
D = VOUT / VIN = 0.0833. Period 1818 ns → on-time ≈ 152 ns (above the 20 ns minimum on-time).

### Inductor ripple
ΔI = (VIN − VOUT) × D / (L × fsw) = 11 × 0.0833 / (300 nH × 550 kHz) = **5.56 A p-p**

| Load | Peak | Valley | Ripple ratio | IL,rms = √(I² + ΔI²/12) |
|---|---|---|---|---|
| 10 A | 12.8 A | 7.2 A | 56% | 10.13 A |
| 20 A | 22.8 A | 17.2 A | 28% | 20.06 A |

### Output voltage ripple
- Capacitive: ΔI / (8 × fsw × C) = 5.56 / (8 × 550 k × 640 µ) ≈ **2.0 mV** (assumed 640 µF effective)
- ESR: 5.56 A × ~0.31 mΩ ≈ **1.7 mV** (assumed ~2.5 mΩ per capacitor, 8 in parallel)
- Estimate: **≈2–4 mV p-p** (excludes ESL).

### Input capacitor RMS current
I_Cin,rms = IOUT × √(D(1 − D)) = IOUT × 0.276 → **2.76 A @ 10 A, 5.53 A @ 20 A**

Input ripple ≈ IOUT × D(1 − D) / (fsw × Cin) ≈ 35 mV @ 10 A, 69 mV @ 20 A (assumed 40 µF effective ceramic).

### Losses and efficiency

| Loss | Formula | 10 A | 20 A |
|---|---|---|---|
| HS conduction | IL,rms² × D × 4.5 mΩ | 0.038 W | 0.151 W |
| LS conduction | IL,rms² × (1 − D) × 0.9 mΩ | 0.085 W | 0.332 W |
| HS switching | ½ × VIN × IOUT × (tr + tf) × fsw, assumed tr + tf = 4 ns | 0.132 W | 0.264 W |
| Dead time | Vf × IOUT × 2 × tdt × fsw, assumed Vf = 0.7 V, tdt = 10 ns | 0.077 W | 0.154 W |
| Inductor DCR | IL,rms² × 0.63 mΩ | 0.065 W | 0.254 W |
| **Total counted** | | **0.40 W** | **1.16 W** |
| **Efficiency (est.)** | POUT / (POUT + Ploss) | **≈96%** | **≈94.5%** |

Excluded terms: gate-drive and controller power, Coss and reverse-recovery loss,
inductor core/AC loss, PCB copper loss, capacitor ESR loss, and RDS(on) temperature
coefficient. The datasheet efficiency curves provide a reference for the full loss budget.

Device-only loss (first four rows) ≈ 0.33 W @ 10 A and 0.90 W @ 20 A, giving a
rough junction rise of ~10 °C and ~26 °C using the JEDEC θJA (the actual 4-layer
board with ground pours differs from the JEDEC board).
