# VRM Rev 1: Design Notes and Study Guide

This is the "teach me my own design" guide (Part 1) plus the hand calculations (Part 2).
It can live in the repo as `docs/design-notes.md`, so engineers who want the details can read it.

Every value here comes from the Rev 1 schematic, layout, BOM, or the datasheets
(TI TPS546D24A SLUSDN4A, Coilcraft SER2000 series). Anything that is an
**estimate** or an **assumption** is labeled that way.

---

## Part 1: Your design, section by section

Each section has: what it is, why we chose it, what goes wrong otherwise, and
interview questions with model answers. Cover the answers, try to say them out
loud, then check yourself.

### 1. What a VRM / buck converter does, and why GPUs need one

**What it is.** A VRM (voltage regulator module) turns a higher voltage into the
low voltage a chip runs on. Yours takes **12 V in and makes 1.00 V out**, aimed at
10 to 20 A. The circuit is a **buck converter** (buck = step down).

**Why GPUs need one.** A GPU core runs near 1 V but can draw hundreds of amps.
Power = volts × amps, so 300 W at 1 V is 300 A. Moving 300 A through cables and
connectors would waste a lot of power (loss = I²R, it grows with current squared).
So the PSU sends 12 V (only 25 A for 300 W), and the VRM sits right beside the GPU
and does the last step. Being close also matters because GPU current changes very
fast, and a long path has inductance that makes the voltage sag.

**Why not a linear regulator?** A linear regulator burns off the extra voltage as
heat: 12 V to 1 V at 10 A wastes 11 V × 10 A = 110 W to deliver 10 W (about 8%
efficient). A buck switches instead of burning, so it can be 85 to 95% efficient.

**How a buck works.**
1. The high-side MOSFET connects 12 V to the inductor for a short time.
2. It turns off and the low-side MOSFET connects the inductor to ground.
3. This repeats 550,000 times a second (your **550 kHz** switching frequency).
4. The node between the two MOSFETs is **SW**. It is a square wave jumping between 12 V and 0 V.
5. The inductor smooths that into a steady current; the output capacitors smooth what's left into a steady voltage.
6. The output is the *average* of the square wave: on 1/12 of the time → about 1 V. That fraction is the **duty cycle, D**.
7. A feedback loop measures the output and adjusts the on-time when the load changes.

**What goes wrong otherwise.**
- Linear regulator: huge heat, ~8% efficiency.
- Much lower frequency: bigger inductor and more capacitors needed for the same ripple.
- Much higher frequency: the MOSFETs lose energy on every switch, so efficiency drops and the chip runs hotter.
- One phase can't share hundreds of amps, so real GPUs use many phases in parallel. Rev 1 is one phase; Rev 2 is planned as two.

**Interview questions**
1. *Why do PCs send 12 V to a graphics card instead of 1 V?*
   Same power at higher voltage means less current, and cable/connector loss goes with current squared. The final step to ~1 V is done right next to the GPU.
2. *What is the SW node and what does it look like?*
   The junction of the two MOSFETs and the inductor. It's a square wave between about 0 V and 12 V at 550 kHz, high for about 8% of each cycle.
3. *If the high side stayed on twice as long (same 12 V in), what would Vout be?*
   About 2 V, because Vout ≈ D × Vin. (In reality the feedback loop would fight to bring it back to 1 V.)

---

### 2. The TPS546D24A and why it fits

**What it is.** A TI buck converter chip with the controller **and** both MOSFETs
inside one 5 × 7 mm, 40-pin LQFN package. Datasheet numbers: high-side MOSFET
4.5 mΩ, low-side 0.9 mΩ (typical, 25 °C), up to 40 A output, 225 kHz to 1.5 MHz
switching, minimum on-time 20 ns, PMBus digital interface, and it can be stacked
for multiphase.

**Why we picked it.**
- **It's the same class of part used for real ASIC/FPGA/GPU core rails** in servers and networking gear, so it's relevant to Nvidia/AMD/Apple power roles.
- **Integrated MOSFETs** = fewer parts and fewer layout mistakes for a first board.
- **40 A rating** gives a big margin over our 10 to 20 A target, so the chip runs cool and isn't stressed.
- **PMBus telemetry**: you can read output voltage, current and temperature over I²C from the STM32 Nucleo. That's how you'll log data later.
- **Pin-strap configuration**: output voltage, frequency, compensation and limits are set by resistors, so it works without any code.
- **Multiphase capable**: the same chip can do Rev 2 (two phases).
- **TI has an EVM (evaluation board) layout** we could copy, which lowers the risk for Rev 1.
- Low-side FET is much lower resistance than the high side because at D ≈ 8% the low side carries current about 92% of the time.

**Control method.** It uses average current-mode control with input voltage
feedforward. In plain words: it watches the inductor current as well as the
output voltage, which makes the loop more stable and lets it react fast to load
steps and input changes.

**What goes wrong otherwise.**
- A controller with external MOSFETs: more parts, gate-drive loops to lay out, more ways to get it wrong.
- A smaller chip (e.g. 10 A max): no margin at 20 A, it runs hot and hits current limits.
- A chip without PMBus: no telemetry, and the project loses its "digital power" angle.
- Tradeoff we accepted: the 0.5 mm pitch LQFN can't really be hand-soldered, so the board needs assembly (JLCPCB PCBA).

**Interview questions**
1. *Why is the low-side MOSFET resistance lower than the high side?*
   At 12 V → 1 V the low side conducts ~92% of the time, so its conduction loss dominates. Making it lower resistance gives the biggest efficiency win.
2. *What is PMBus and why would you want it on a VRM?*
   A power-management protocol on top of I²C. It lets a host read VOUT/IOUT/temperature, change settings and see faults. Servers use it to monitor every rail.
3. *What does "integrated power stage" save you?*
   The gate-drive loop and high-current switching loop are inside the package, so they're tiny and fixed. You only have to lay out the input caps and the SW/inductor path well.

---

### 3. The inductor (L1: Coilcraft SER2009-301ML, 300 nH)

**What it is.** The energy storage part that turns the SW square wave into a smooth
current. Datasheet: 0.30 µH ±20%, DCR 0.63 mΩ typ (0.74 max), Isat 100 A
(10% inductance drop), Irms 41 A (20 °C rise) / 54 A (40 °C rise), 8.64 mm tall.

**Why this value.**
- Inductance sets the **ripple current**. With 300 nH, the ripple is about 5.6 A peak-to-peak (Part 2). At 20 A that's 28% of the load, inside the common 20 to 40% rule of thumb.
- **Isat 100 A** is far above our highest peak (~22.8 A at 20 A load) and above the 26 A overcurrent fault, so the core will never saturate in normal use.
- **DCR 0.63 mΩ** is tiny, so copper loss in the inductor is small (~0.25 W at 20 A).
- The value also feeds the compensation choice (current loop gain ∝ L × fsw).
- History: we first looked at FXL1040 and Würth 744306030; the Würth part had Isat 22.2 A (too low) and the FXL had no Altium models, so we chose the SER2009.

**What goes wrong otherwise.**
- **Too small L**: big ripple current, more output ripple voltage, higher RMS current, more loss, and the current-limit could trip on peaks.
- **Too large L**: slower response to load steps (current can't change quickly), bigger and pricier part.
- **Too low Isat**: inductance collapses at high current, current spikes, the chip faults or gets damaged.

**Interview questions**
1. *What sets the ripple current, and which way does it move if you double L?*
   ΔI = (Vin − Vout)·D / (L·fsw). Double L → half the ripple.
2. *What is saturation current and why do you want lots of margin?*
   The current where the core can't store more energy and inductance drops. Past it, current rises very fast and can trip faults or damage parts.
3. *What's the tradeoff between small and large inductance?*
   Small = fast transient response but more ripple. Large = less ripple but slower response and a bigger part.

---

### 4. Input and output capacitors

**Input side (12 V)**
- **C6, C7, C8: 6.8 nF X7R (0603, 0603, 0402)**, placed closest to the VIN/PGND pins. Tiny caps have very low inductance and handle the fastest current edges. The 0402 (C8) is the smallest and closest.
- **C2–C5: 4 × 22 µF 25 V X5R 1210 (Murata GRM32ER61E226KE15L)**. These supply the big chopped current the high-side FET pulls each cycle. 25 V rating is about 2× the 12 V input because ceramic caps lose capacitance under DC voltage (DC-bias derating) and need margin for spikes.
- **C1: 100 µF 25 V aluminum electrolytic (KEMET EDK107M025A9LAA)**, near the input connector J1. Bulk energy for slower changes, and it damps ringing from the input cable's inductance.

Why: the high-side FET draws current in sharp pulses (0 A, then the full load current, 550k times a second). The cable can't supply that fast, so the caps do. The loop "input cap → high-side FET → low-side FET → back to cap" is the most important loop on the board: smaller loop = less ringing and less noise.

**Output side (1 V)**
- **C10–C13, C16–C19: 8 × 100 µF 6.3 V X5R 1206 (Samsung CL31A107MQHNNNE)**.
- Many ceramics in parallel = very low ESR and ESL, so output ripple stays at a few mV.
- They also supply current for the first few microseconds of a load step before the loop reacts.
- 6.3 V rating at only 1 V means modest DC-bias derating. Our planning assumption was ~80 µF effective each (~640 µF total). **That is an assumption, not measured.**
- The total output capacitance feeds into the voltage-loop gain in the compensation choice.

**What goes wrong otherwise.**
- Input caps far from the chip: big loop inductance → ringing on SW and VIN, extra stress and EMI. (Honest note: C3–C5 ended up further from U1 than ideal because of space. C6–C8 and C2 are the closest.)
- 16 V or lower input caps: much less effective capacitance at 12 V, and less spike margin.
- Too few output caps: larger ripple and a bigger droop on load steps.
- Electrolytics only on the output: ESR too high for 550 kHz ripple.

**Interview questions**
1. *Why do you need tiny nF caps next to the big µF caps?*
   Each cap is good over a different frequency range. Small packages/values have lower inductance and handle the fastest edges; the big ones store more charge.
2. *What is DC-bias derating?*
   Class II ceramics (X5R/X7R) lose capacitance as DC voltage goes up. A 22 µF 25 V cap at 12 V gives noticeably less than 22 µF, so you pick a higher voltage rating or add more caps.
3. *Which current loop on a buck should be smallest, and why?*
   The input cap → high-side FET → low-side FET → ground loop. It carries sharp edges, and its inductance causes voltage spikes and ringing.

---

### 5. Feedback, compensation, PMBus and configuration parts

**Strap resistors (all one resistor from pin to AGND)**
| Part | Pin | Value | What it sets |
|---|---|---|---|
| R7 | VSEL | 31.6 kΩ | VOUT = 1.00 V (VOUT = 0.50 V + 0.05 V × code, 31.6k = code 10) |
| R8 | MSEL1 | 56.2 kΩ | 550 kHz and compensation setting 23 (current-loop gain 6, voltage-loop gain 2) |
| R5 | MSEL2 | 21.5 kΩ | Stand-alone single phase, 20 A overcurrent warning / 26 A fault, 3 ms soft-start |
| R6 | ADRSEL | 4.64 kΩ | PMBus address 0x10 |

The chip reads these at power-up and picks settings from tables in the datasheet.
- **Why R8 changed from 12.1k to 56.2k**: TI's method gives a target current-loop gain of 39.4 × L(µH) × fsw(MHz) = 39.4 × 0.3 × 0.55 ≈ 6.5 → gain 6, and a voltage-loop gain of about 2 for our output caps. 12.1k picked a current gain of 4, which breaks TI's rule and would cost phase margin. 56.2k picks gains 6 and 2. **This was a hand check from the datasheet tables, not run in TI's Excel calculator or measured.**
- **Gotcha we caught**: on TI's EVM, MSEL2 is left floating, which means "2-phase master". A single-phase board must have a resistor there.
- Compensation can also be changed later over PMBus, which is a safety net.

**Sense lines**
- **VOSNS (pin 33) and GOSNS (pin 34)** measure the output voltage *at the output caps*, not at the chip, so voltage drop in the copper doesn't fool the regulator. Routed as a pair on the bottom layer.
- **R13 (0 Ω)** ties GOSNS to PGND at the output caps (the sense point).
- **C22 (100 pF)** across VOSNS/GOSNS filters switching noise on the sense lines.

**Support parts**
- **C9 (100 nF) + R1 (0 Ω)** = bootstrap. The high-side FET's gate must be driven *above* SW. C9 charges while the low side is on, then "floats up" with SW to power the high-side driver. R1 is a 0 Ω placeholder: if SW rings too much you can swap it for a few ohms to slow the edge (a rework option).
- **R2 (10 Ω) + C15 (1 µF)** = RC filter for AVIN, the chip's analog supply, so switching noise on VIN doesn't reach the controller. Corner ≈ 1/(2π·10·1µ) ≈ 16 kHz.
- **R3 (30 kΩ) / R4 (7.5 kΩ) + C14 (100 nF)** = EN_UVLO divider. EN threshold is 1.1 V typ, so the chip turns on at about 1.1 × (30 + 7.5)/7.5 ≈ **5.5 V** input. It won't try to run on a sagging supply. C14 filters noise. (R3 was 30.1k in the schematic; JLC's basic 30k part gives the same ~5.5 V.)
- **C20 (4.7 µF)** on VDD5, the chip's internal ~4.7 V gate-drive regulator.
- **C21 (2.2 µF)** on BP1V5 to DRTN, the internal 1.5 V regulator (returns to DRTN per datasheet, not plain ground).

**PMBus header (J3)**
- Pinout: 1 = 3V3, 2 = PGND, 3 = SDA, 4 = SCL, 5 = ALERT, 6 = PGOOD.
- **R10–R12 (4.7 kΩ)** pull-ups on SDA/SCL/ALERT, **R9 (10 kΩ)** on PGOOD, all to the Nucleo's 3.3 V. I²C lines are open-drain: devices only pull low, the resistor pulls high.
- Pulled to 3.3 V, not VDD5, because the STM32 runs 3.3 V logic.

**What goes wrong otherwise.**
- Wrong VSEL resistor: wrong output voltage (our first pick, 38.3k, would have given 1.05 V).
- Wrong compensation: oscillation or a slow, ringing response to load steps.
- Sensing at the chip instead of the load: output at the load is low by the copper drop.
- Missing bootstrap cap: high-side FET never fully turns on, no output.
- No EN divider: the chip tries to start at a too-low input voltage.

**Interview questions**
1. *What is a pin-strap and why use it?*
   A resistor value the chip reads at power-up to pick settings. It configures the part without firmware.
2. *Why is the GOSNS/VOSNS pair connected at the output caps and not at the chip?*
   Remote sense: it measures the voltage where it's used, so the loop corrects for copper drop.
3. *Why does a buck need a bootstrap capacitor?*
   An N-channel high-side FET needs its gate above its source (SW, which goes to 12 V). The bootstrap cap gives a supply that rides on top of SW.

---

### 6. Why 4 layers, and what each layer does

**Stackup (JLC04161H-7628, ~1.6 mm, 1 oz outer / 0.5 oz inner)**
| Layer | Name | Use |
|---|---|---|
| L1 | Top | All parts, VIN / SW / VOUT / PGND power pours |
| L2 | GND | Solid PGND plane, whole board |
| L3 | PWR | PMBus signal routes (kept under the GND plane), AGND link |
| L4 | Bottom | PGND pour over whole board, VOSNS/GOSNS sense pair |

**Why 4 layers.**
- **A solid ground plane right under the top layer (L2)** gives every high-current loop a return path directly underneath, which keeps loops small and lowers noise. Prepreg between L1 and L2 is thin (0.21 mm), so they couple tightly.
- More copper for current and heat spreading.
- Room to route signals (PMBus) away from the noisy SW node.
- 4-layer at JLC is cheap enough; a 2-layer board can't easily have an unbroken ground plane under power parts.

**What goes wrong otherwise.** On 2 layers the ground would be cut up by traces, return currents take long detours, loops get big, and ripple/EMI get worse. Signals would have to run near SW.

**Interview questions**
1. *Why put a solid ground plane on layer 2 instead of layer 3?*
   It's closest to the top layer where the power parts are, so return current flows right under the forward path and the loop area is smallest.
2. *Why route PMBus on an inner layer?*
   The GND plane sits between it and the noisy top-side SW copper, which shields it.

---

### 7. High-current paths and heat in the layout

**Key decisions**
- **Copied the TI EVM arrangement**: input caps at U1's VIN/PGND corner, inductor right next to the SW pins, output caps in a row toward the output connector.
- **Polygon pours instead of traces** for VIN, SW, VOUT and PGND on top. A 0.2 mm trace can't carry 20 A; a wide pour can.
- **SW copper kept small**: SW jumps 12 V at 550 kHz, so a large SW area acts like an antenna. L1 sits ~6 mm from U1's SW pins, as close as the BOOT/BP1V5 parts allowed.
- **No vias in the SW pour** and no signals under SW or BOOT on any layer.
- **Thermal pad (pad 41) with 11 vias (pads 42–52, 0.2 mm holes)** carries heat from the chip into the L2 and L4 ground copper. Tented on the bottom so solder doesn't wick away.
- **2 PGND vias at each cap's ground pad** (C1–C8, C10–C20) to tie the top pour to the GND plane with low inductance.
- **45 vias total, all tented** both sides (no exposed copper next to pads, so solder can't run into them).
- **Board 81 × 46 mm.** Input connector J1 on one side, output J2 on the other, PMBus J3 near the bottom.
- **Single-sided assembly**: all parts on top to keep JLC assembly cheap.

**Heat estimate (rough, see Part 2):** at 10 A the chip loses roughly 0.3 W; at 20 A roughly 0.9 W. Using the datasheet's JEDEC θJA of 28.9 °C/W, that's a ~10 °C and ~26 °C rise. **These are estimates with known missing losses; real thermals need measurement.**

**What goes wrong otherwise.** Thin traces heat up and drop voltage. No thermal vias: the chip overheats and derates or shuts down. Big SW area: noise everywhere. Signals under SW: corrupted I²C data.

**Interview questions**
1. *Why keep the SW node copper small but the VIN/VOUT copper big?*
   SW is high dV/dt and radiates noise, so area is bad. VIN/VOUT are DC-ish and carry high current, so more copper = less resistance and heat.
2. *What are thermal vias and why tent them?*
   Plated holes under the chip's pad that conduct heat into inner/bottom copper. Tenting stops solder from flowing into the holes during reflow.

---

### 8. Grounding and decoupling

- **Two grounds: PGND and AGND.** PGND carries the big switching currents. AGND is the quiet reference for the strap resistors, AVIN filter cap, and EN divider.
- **R14 (0 Ω) ties AGND to PGND at one point right at the chip.** That way the big currents don't flow through the analog ground and shift its reference. 0 Ω also makes it easy to find and rework.
- **R13 (0 Ω)** ties GOSNS to PGND at the output caps (the remote-sense point).
- **Decoupling = placing a small cap right at each supply pin**: C20 at VDD5, C21 at BP1V5, C15 at AVIN, C6–C8 at VIN. The cap supplies fast current locally so the pin's voltage doesn't dip.
- Rule we followed: route the most critical decoupling first, keep it short, give each cap's ground pad its own vias.

**What goes wrong otherwise.** AGND mixed into PGND everywhere: noise on the reference → output jitters or settings read wrong at startup. Decoupling caps far away: their trace inductance cancels their benefit.

**Interview questions**
1. *Why tie AGND to PGND at only one point?*
   So high switching currents can't flow through the quiet ground and create voltage noise on the reference.
2. *What does "decoupling" mean?*
   A local cap at a supply pin that supplies fast current spikes so the supply voltage stays steady at the pin.

---

### 9. What DRC checks

**DRC (Design Rule Check)** compares the layout against rules you set, which match what the factory can make.

Rules set for this board: 0.2 mm clearance, 0.2 mm minimum trace width, 0.6/0.3 mm vias,
0.25 mm hole-to-hole, 0.1 mm solder-mask sliver, 0.15 mm silkscreen, hole size range
(lowered to 0.2 mm for the U1 thermal vias; JLC charged extra for 0.2 mm holes).

It checks for: shorts between different nets, clearance violations, unrouted nets
(connections missing), trace widths, hole sizes and spacing, component overlaps,
silkscreen over pads, and mask slivers.

**Our result (final):** 0 shorts, 0 clearance, 0 unrouted, 0 width, 0 hole errors.
The only items left are 2 silkscreen items from U1's own footprint pin-1 marker, which
are cosmetic and were accepted.

**What DRC does *not* check:** whether the circuit is correct, whether the loops are
small, whether the caps are in the right place, or whether it'll be stable. That's
what design review and bench testing are for.

**Interview questions**
1. *Your board passes DRC. Does that mean it works?*
   No. DRC only checks manufacturability and connectivity against rules. Electrical performance needs review, simulation and testing.
2. *What's an "unrouted net" error?*
   A connection in the schematic that isn't actually made with copper on the PCB.

---

## Part 2: Hand calculations

**Inputs (from the design):** VIN = 12 V, VOUT = 1.00 V, fsw = 550 kHz, L = 300 nH,
high-side RDS(on) = 4.5 mΩ, low-side = 0.9 mΩ (typ, 25 °C), inductor DCR = 0.63 mΩ typ.
Load cases: 10 A and 20 A.

> Everything below is a **calculated estimate** from ideal formulas. Nothing has been simulated or measured yet.

### 2.1 Duty cycle
D = VOUT / VIN = 1.0 / 12 = **0.0833 (8.3%)**

Period T = 1 / 550 kHz = 1818 ns → on-time = D × T = **~152 ns**.
Meaning: the high-side FET is on 152 ns out of every 1818 ns. That's well above the chip's 20 ns minimum on-time, so the chip can make this ratio. Real D is a bit higher because of losses.

### 2.2 Inductor ripple current
ΔI = (VIN − VOUT) × D / (L × fsw)
= (12 − 1) × 0.0833 / (300 nH × 550 kHz)
= 0.917 / 0.165 = **5.56 A peak-to-peak**

| Load | Peak current | Valley current | Ripple / load | Inductor RMS |
|---|---|---|---|---|
| 10 A | 12.8 A | 7.2 A | 56% | 10.13 A |
| 20 A | 22.8 A | 17.2 A | 28% | 20.06 A |

Inductor RMS = √(I² + ΔI²/12). Meaning: the peak (22.8 A) is far below Isat (100 A) and below the 26 A overcurrent fault. Ripple doesn't depend on load current (in continuous mode).

### 2.3 Output voltage ripple
Two parts: from capacitance and from ESR.

- Capacitive: ΔV = ΔI / (8 × fsw × C)
  Assumed effective C = 640 µF (8 × ~80 µF after DC-bias derating, **assumption**):
  5.56 / (8 × 550k × 640 µ) = **~2.0 mV** (1.6 mV if the full 800 µF were there)
- ESR: assumed ~2.5 mΩ per cap → ~0.31 mΩ for 8 in parallel (**assumption**): 5.56 × 0.31 m = **~1.7 mV**

Estimate: **a few mV peak-to-peak (≈2 to 4 mV), under 0.5% of 1 V.**
Meaning: very small. Measured ripple will likely be higher because of capacitor ESL, layout, and probe ground-lead pickup.

### 2.4 Input capacitor RMS current
I_Cin,rms = IOUT × √(D × (1 − D)) = IOUT × √(0.0833 × 0.9167) = IOUT × 0.276

| Load | Input cap RMS current | Input ripple (assumed 40 µF effective ceramic) |
|---|---|---|
| 10 A | **2.76 A** | ~35 mV |
| 20 A | **5.53 A** | ~69 mV |

Input ripple ΔVin ≈ IOUT × D(1 − D) / (fsw × Cin). The 40 µF effective (4 × ~10 µF at 12 V bias) is an **assumption**.
Meaning: the four 22 µF caps share several amps RMS, so they heat a little and need low ESR. The closest cap carries more than its share.

### 2.5 Power losses and efficiency (estimate)

| Loss | Formula | 10 A | 20 A |
|---|---|---|---|
| High-side conduction | I_rms² × D × 4.5 mΩ | 0.038 W | 0.151 W |
| Low-side conduction | I_rms² × (1−D) × 0.9 mΩ | 0.085 W | 0.332 W |
| High-side switching | ½ × VIN × IOUT × (tr+tf) × fsw, **assumed tr+tf = 4 ns** | 0.132 W | 0.264 W |
| Dead-time (body diode) | Vf × IOUT × 2 × t_dt × fsw, **assumed Vf 0.7 V, t_dt 10 ns** | 0.077 W | 0.154 W |
| Inductor DCR | I_rms² × 0.63 mΩ | 0.065 W | 0.254 W |
| **Total counted** | | **0.40 W** | **1.16 W** |
| **Efficiency (upper bound)** | POUT / (POUT + loss) | **~96%** | **~94.5%** |

**Read this honestly: these efficiency numbers are optimistic.** Losses NOT included:
gate-drive and controller power (VDD5), MOSFET output-capacitance and reverse-recovery
loss, inductor core/AC loss (get it from Coilcraft's online loss calculator), PCB
copper loss, capacitor ESR loss, and RDS(on) rising when the chip is hot (often
1.3–1.5× at high temperature). Real 12 V → 1 V converters at 550 kHz typically measure
noticeably lower than this. Compare against the efficiency curve in the TPS546D24A
datasheet (Figures 6-11/6-12) and, most importantly, against your bench measurements.

Chip-only loss (rows 1–4): ~0.33 W at 10 A, ~0.90 W at 20 A → about **+10 °C** and
**+26 °C** above ambient with the JEDEC θJA of 28.9 °C/W (**estimate**; your 4-layer
board with pours is different from the JEDEC test board).

### 2.6 Other quick numbers
- EN turn-on: 1.1 V × (30 k + 7.5 k) / 7.5 k = **5.5 V**
- AVIN filter corner: 1 / (2π × 10 Ω × 1 µF) ≈ **16 kHz**
- Current-loop gain target: 39.4 × 0.3 µH × 0.55 MHz ≈ **6.5 → setting 6**
