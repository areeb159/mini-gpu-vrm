# Mini GPU-Style VRM Power Stage (12 V → 1 V, TPS546D24A)

A single-phase buck converter board that steps **12 V down to 1.00 V for 10–20 A**,
the same kind of power stage that feeds GPU and processor cores. It's built around
TI's **TPS546D24A** (integrated MOSFETs, PMBus telemetry) on a compact
**81 × 46 mm, 4-layer PCB** designed in Altium Designer and prepared for JLCPCB
fabrication and assembly. It is a complete, fab-ready design project covering
high-current power delivery end to end: part selection, compensation, hand
calculations, 4-layer layout for low noise and heat, DRC, and manufacturing outputs.

![3D render of the board](docs/images/VRM_Rev1_3D_top.png)
<!-- TODO: add the render (see "Repository structure") -->

---

## Status

| Stage | Status |
|---|---|
| Schematic | ✅ Complete, Altium validation passes |
| PCB layout | ✅ Complete, 4 layers, all nets routed |
| DRC | ✅ 0 errors (only 2 cosmetic silkscreen items in U1's footprint) |
| Fabrication files | ✅ Gerbers, NC drill, BOM and pick-and-place exported |
| JLCPCB quote | ✅ Order fully configured and passed JLCPCB's file review |
| Manufactured / tested | Not ordered. Assembled 4-layer boards came to about $218 for 2, which is too much for a personal project right now. |

This is a **design-only project**: the board is fab-ready but has not been built.
All performance numbers below are **calculated estimates**, not measurements.

---

## Specifications

| Parameter | Value |
|---|---|
| Input voltage | 12 V nominal (turn-on ≈ 5.5 V set by EN divider) |
| Output voltage | 1.00 V (pin-strap) |
| Target output current | 10 A (goal), up to 20 A |
| Overcurrent warning / fault | 20 A / 26 A (pin-strap) |
| Switching frequency | 550 kHz |
| Phases | 1 |
| Controller / power stage | TI TPS546D24A (40 A rated, integrated FETs) |
| Inductor | 300 nH, Coilcraft SER2009-301ML |
| Output capacitance | 8 × 100 µF 6.3 V X5R ceramic |
| Soft-start | 3 ms |
| Digital interface | PMBus (I²C), address 0x10 |
| Board | 81 × 46 mm, 4 layers, ~1.6 mm FR-4, 1 oz outer / 0.5 oz inner, ENIG |

---

## Why I built it

Modern GPUs and processors run their cores near 1 V at very high current, and the
voltage regulator next to the chip is a big part of what makes that possible. I
wanted to build a small version of that power stage myself, to learn how buck
converters work in practice and how layout affects noise and heat, and to have a
real hardware project for power-electronics co-op roles.

---

## System overview

```
 12 V in ──► J1 ──► Input caps ──► TPS546D24A ──SW──► L1 300 nH ──► Output caps ──► J2 ──► 1.0 V load
             (bulk + ceramic)   (controller +              (8 × 100 µF)
                                 both MOSFETs)                 ▲
                                    ▲    │                     │
          Pin-strap resistors ──────┘    │◄── VOSNS/GOSNS remote sense
          (VOUT, fsw, comp, OC, address) │
                                         └──► PMBus (SDA/SCL/ALERT/PGOOD) ──► J3 ──► STM32 Nucleo (planned)
```

1. **Input stage**: a 100 µF bulk cap near the connector, four 22 µF ceramics, and three 6.8 nF high-frequency caps right at the chip.
2. **Power stage**: the TPS546D24A switches its internal high- and low-side MOSFETs at 550 kHz.
3. **Output filter**: the 300 nH inductor and 8 ceramic caps turn the switching waveform into a smooth 1 V.
4. **Feedback**: the chip senses output voltage at the output caps (remote sense) and uses average current-mode control.
5. **Configuration and telemetry**: resistors set the operating mode at power-up; PMBus reports voltage, current, temperature and faults.

---

## Component selection and reasoning

| Part | Choice | Why |
|---|---|---|
| U1 | TI TPS546D24A | Integrated 4.5 mΩ / 0.9 mΩ FETs, 40 A rating (2× margin at 20 A), PMBus telemetry, pin-strap setup, multiphase capable for Rev 2, TI EVM layout to follow |
| L1 | 300 nH Coilcraft SER2009-301ML | ~5.6 A ripple (28% of 20 A), Isat 100 A ≫ 22.8 A peak, DCR 0.63 mΩ. Würth 744306030 rejected (Isat 22.2 A too low) |
| C10–C13, C16–C19 | 8 × 100 µF 6.3 V X5R 1206 | Very low ESR/ESL in parallel → mV-level ripple, supplies fast load steps |
| C2–C5 | 4 × 22 µF 25 V X5R 1210 | Supply the pulsed high-side current; 25 V rating for DC-bias derating and spike margin at 12 V |
| C6–C8 | 3 × 6.8 nF X7R (0603/0603/0402) | Lowest-inductance caps for the fastest edges, closest to VIN/PGND pins |
| C1 | 100 µF 25 V aluminum | Bulk energy and damping of input cable ringing |
| J1, J2 | Phoenix 1714955 screw terminals | High-current input/output connections |
| J3 | 1×6 2.54 mm header | PMBus to the Nucleo (3V3, GND, SDA, SCL, ALERT, PGOOD) |

Full BOM with LCSC part numbers: [`fabrication/VRM_Rev1_BOM.csv`](fabrication/VRM_Rev1_BOM.csv).

---

## Schematic walkthrough

Schematic PDF: [`docs/VRM_Rev1_schematic.pdf`](docs/VRM_Rev1_schematic.pdf)

- **Input (J1, C1–C8)**: 12 V enters through J1. C6–C8 sit right at the PVIN (21–25) / PGND pins.
- **Power stage (U1)**: SW pins 8–12 drive L1. PGND pins 13–20 and the thermal pad (41) connect to the ground pour.
- **Bootstrap (C9, R1)**: 100 nF from BOOT to SW powers the high-side gate driver. R1 is 0 Ω, a placeholder that can become a small resistor to slow the SW edge if ringing is too high.
- **Output (L1, C10–C19, J2)**: 300 nH into 8 × 100 µF, out through J2.
- **Remote sense (C22, R13)**: VOSNS/GOSNS measure voltage at the output caps; 100 pF filters noise; R13 (0 Ω) ties GOSNS to ground at the sense point.
- **Analog supply (R2, C15)**: 10 Ω + 1 µF filter on AVIN (corner ≈ 16 kHz).
- **Enable / UVLO (R3, R4, C14)**: 30 k / 7.5 k divider → turn-on at ≈ 5.5 V input.
- **Internal regulators**: C20 (4.7 µF) on VDD5, C21 (2.2 µF) on BP1V5 to DRTN.
- **Pin-straps**:

  | Resistor | Pin | Value | Sets |
  |---|---|---|---|
  | R7 | VSEL | 31.6 kΩ | VOUT = 1.00 V |
  | R8 | MSEL1 | 56.2 kΩ | 550 kHz, compensation setting 23 (I-gain 6, V-gain 2) |
  | R5 | MSEL2 | 21.5 kΩ | Stand-alone single phase, OC 20 A warn / 26 A fault, 3 ms soft-start |
  | R6 | ADRSEL | 4.64 kΩ | PMBus address 0x10 |

- **Grounding (R14)**: 0 Ω single-point tie between AGND (quiet reference) and PGND (power ground) at the chip.
- **PMBus (J3, R9–R12)**: 4.7 kΩ pull-ups on SDA/SCL/ALERT and 10 kΩ on PGOOD, to the Nucleo's 3.3 V.

---

## PCB layout and 4-layer stackup

| Layer | Use |
|---|---|
| L1 Top | All components; VIN, SW, VOUT, PGND copper pours |
| L2 | Solid PGND plane across the whole board |
| L3 | PMBus signal routing (shielded from SW by L2), AGND link |
| L4 Bottom | PGND pour; VOSNS/GOSNS sense pair |

Stackup: JLC04161H-7628, ~1.6 mm, 0.21 mm prepreg between outer and inner layers.

**Key layout decisions**
- Followed the TI EVM placement: input caps at the VIN/PGND corner, inductor next to the SW pins, output caps in a row to J2.
- **Smallest possible input loop**: 6.8 nF caps closest to the pins, then 22 µF.
- **Small SW copper**: SW swings 12 V at 550 kHz, so its area is kept small and no signals run under SW or BOOT on any layer.
- **Wide pours, not traces**, for all high-current paths.
- **Thermal pad with 11 vias** into the inner/bottom ground copper; tented on the bottom to prevent solder wicking.
- **Two ground vias per capacitor ground pad**; 45 vias total, all tented.
- **Remote sense routed as a pair** from the output caps back to the chip.
- **Single-point AGND/PGND tie** right at the chip.
- **All parts on top** for single-sided assembly.
- Known compromise: C3–C5 sit further from U1 than ideal due to space.

| Top layer | Ground plane (L2) | 3D view |
|---|---|---|
| ![](docs/images/VRM_Rev1_layout_L1_top.png) | ![](docs/images/VRM_Rev1_layout_L2_gnd.png) | ![](docs/images/VRM_Rev1_3D_iso.png) |
<!-- TODO: add screenshots -->

---

## Design calculations (estimates)

Full step-by-step working: [`docs/design-notes.md`](docs/design-notes.md).
**All values are hand-calculated estimates. None are measured or simulated.**

| Quantity | Formula | Result |
|---|---|---|
| Duty cycle | D = VOUT / VIN | 8.3% (on-time ≈ 152 ns) |
| Inductor ripple | (VIN−VOUT)·D / (L·fsw) | 5.56 A p-p |
| Peak inductor current @ 20 A | IOUT + ΔI/2 | 22.8 A |
| Output ripple | ΔI/(8·fsw·C) + ΔI·ESR | ≈ 2–4 mV p-p (assumes ~640 µF effective, ~0.3 mΩ ESR) |
| Input cap RMS current | IOUT·√(D(1−D)) | 2.76 A @ 10 A, 5.53 A @ 20 A |
| Counted losses | conduction + switching + dead-time + DCR | ≈ 0.40 W @ 10 A, ≈ 1.16 W @ 20 A |
| Efficiency | — | ≤ 96% @ 10 A, ≤ 94.5% @ 20 A (**optimistic upper bound**; gate drive, core loss, Coss and PCB losses not included) |
| EN turn-on | 1.1 V·(R3+R4)/R4 | 5.5 V |

Switching-loss and dead-time rows use assumed transition times (4 ns) and dead time (10 ns).

---

## Design verification so far

- ✅ Altium schematic validation (no errors).
- ✅ Schematic checked line by line against the TPS546D24A datasheet (two review passes). Fixes found: VSEL resistor (38.3 k would have given 1.05 V → 31.6 k), single-point AGND–PGND tie, GOSNS routing, MSEL2 must not float in single-phase mode.
- ✅ Compensation checked by hand with the datasheet method → MSEL1 changed from 12.1 k to 56.2 k.
- ✅ DRC: 0 clearance, short, unrouted, width or hole errors.
- ✅ 3D clearance check of the connectors and tall parts.
- ⬜ TI compensation calculator (Excel) check: _not done yet_
- ⬜ Circuit simulation (WEBENCH / SIMPLIS): _[fill in if done]_
- ⬜ Independent layout review by a peer: _[fill in when done]_

---

## How I would validate it (bring-up and test plan)

The board hasn't been built, so this is the plan I would follow to prove the design. Equipment: bench supply, electronic load (or power resistors), oscilloscope, DMMs, thermal camera or thermocouple, STM32 Nucleo.

1. **Visual and resistance checks**: inspect assembly; measure VIN–GND and VOUT–GND resistance (no shorts).
2. **First power-up**: 12 V with a current limit (~0.5 A), no load. Check VDD5 ≈ 4.7 V, PGOOD high, VOUT = 1.00 V.
3. **Startup**: scope VOUT and PGOOD at turn-on; check the ~3 ms soft-start and no overshoot.
4. **Efficiency**: step the load 0 → 20 A. Measure VIN, IIN, VOUT, IOUT with separate meters, sensing voltage at the board (Kelvin) so cable drop doesn't skew results. η = (VOUT·IOUT)/(VIN·IIN). Plot η vs IOUT.
5. **Output ripple**: scope with 20 MHz bandwidth limit, probe tip-and-barrel (short ground spring) across an output cap.
6. **SW node**: check ringing and overshoot on the SW edge; if excessive, populate R1 with a few ohms.
7. **Load transient**: step the load (e.g. 5 → 15 A) and measure VOUT droop/overshoot and settling.
8. **Thermals**: run at 10 A and 20 A for several minutes; record U1 and L1 temperatures, and compare with PMBus READ_TEMPERATURE.
9. **PMBus telemetry**: read VOUT, IOUT, temperature and status from the Nucleo; log to CSV with Python and compare with bench meters.

Pass criteria I'd use: VOUT within ±1% of 1.00 V, output ripple ≲10 mV p-p, no oscillation on load steps, U1 comfortably below its thermal limit at 20 A.

---

## What I learned and challenges

- How a buck converter actually works, and how every passive part around the chip affects ripple, stability and noise.
- **Datasheet details matter**: a single wrong strap resistor would have set the wrong output voltage, and leaving MSEL2 floating (as on TI's EVM) would have made the chip a 2-phase master.
- **Layout is part of the circuit**: loop area, SW copper area and ground return paths decide noise and efficiency.
- Practical 4-layer Altium workflow: stackup, design rules, polygon pours, via stitching, DRC, Gerber/drill/BOM/pick-and-place export.
- Manufacturing tradeoffs: 0.2 mm thermal-via holes added cost at the fab; parts out of stock had to be substituted; component rotation had to be checked in the assembly preview.
- Challenge: fitting the PMBus signals out from under the chip without crossing the SW node, solved by moving support parts and routing on an inner layer under the ground plane.

---

## Future work

- **Layout improvements**: move input caps C3–C5 closer to U1, add an optional SW-node RC snubber footprint.
- **Simulation**: run the design in TI WEBENCH / SIMPLIS and the TI compensation calculator to check ripple, loop stability and transient response without hardware.
- **Rev 2 (design)**: two-phase version using two stacked TPS546D24A devices (current sharing, interleaving to reduce ripple) for higher current.
- **Optional, if funding allows**: build the board, run the validation plan above, add STM32 PMBus telemetry firmware and Python logging/plots, and replace estimates with measured results.

---

## Repository structure

```
.
├── README.md
├── hardware/
│   └── VRM_Rev1/            Altium project (.PrjPcb, .SchDoc, .PcbDoc, libraries)
├── fabrication/
│   ├── VRM_Rev1_gerbers.zip Gerbers + NC drill (what was sent to JLCPCB)
│   ├── VRM_Rev1_BOM.csv     BOM with LCSC part numbers
│   └── VRM_Rev1_CPL.csv     Pick-and-place file
├── docs/
│   ├── VRM_Rev1_schematic.pdf
│   ├── design-notes.md      Design explanations + hand calculations
│   └── images/              3D renders and layout screenshots
```

Firmware and test scripts would only be added if the board is built later.

---

## Tools used

- **Altium Designer**: schematic, 4-layer PCB layout, DRC, fabrication outputs
- **TI TPS546D24A datasheet** and EVM user's guide: configuration tables, compensation method, layout guidelines
- **Ultra Librarian**: U1 symbol and footprint
- **JLCPCB / LCSC**: fabrication, assembly, part sourcing
- **Planned**: STM32 Nucleo (PMBus), Python (data logging and plots)

---

_Author: Areeb [last name] · [LinkedIn] · [email]_
