# Session Log

**Date:** 2026-10-07  
**Revision:** V1 - 7805 linear supply  
**Phase:** Simulation

## Goal

Simulate the V1 front end in LTspice and compare it to my hand calculations before I build it.

## What I expected

**CALCULATED:**

- rectified peak: 11.13 V
- ripple: 1.89 Vpp at 500 mA
- rail valley: 9.23 V
- regulator heat: 2.59 W

I did not really have my own expectation before the very first run because I was still learning what peak, RMS, ripple, and dropout meant. For the transistor stand-in, I expected `Vout = Vref - VBE = 5.8 - 0.8 = about 5.0 V`.

## What I did

- Worked through `DeltaV = I / (2fC)` and got a minimum capacitor around 1459 uF, so I chose 2200 uF / 25 V.
- Built the bridge rectifier, capacitor, and load in LTspice.
- Used a 12.73 V peak, 60 Hz sine to represent 9 VAC RMS.
- Found out that `LTC7805` is not the 7805 linear regulator I need.
- Used a 2N3055 emitter follower as a temporary stand-in.
- Adjusted the reference to 5.47 V so the output was close to 5 V.
- Used LTspice cursors to read the rail and output.
- Caught that my first 20 ohm load was on the wrong node and moved the load to the 5 V output, where 10 ohm gives about 500 mA.
- Reran the final schematic with D1-D4 explicitly set to `1N4007`.

## Test conditions - SIMULATED

- Load: 10 ohm, about 500 mA
- Input: 12.73 V peak sine, 60 Hz
- Bridge: D1-D4 Value = `1N4007`
- Filter cap: 2200 uF
- Regulator stand-in: 2N3055
- IN node: rectifier/filter output
- OUT node: stand-in regulator output
- Simulation: `.tran 0.3`

## Final results - 1N4007 run

| Item | Calculated | LTspice | Measured | Difference vs calculated |
|---|---:|---:|---:|---:|
| Rail peak | 11.13 V | 10.978 V | not yet | -1.4% |
| Rail valley | 9.23 V | 9.522 V | not yet | +3.2% |
| Ripple | 1.89 Vpp | 1.456 Vpp | not yet | -23.0% |
| Vout | 5.00 V | 5.0153 V | not yet | +0.3% |
| Regulator heat | 2.59 W | 2.66 W | not yet | +2.6% |

2026-10-08: Re-extracted the numbers with a script from the LTspice export. The Oct 7 values were read by hand with cursors.


## Earlier default-diode run

Before explicitly setting D1-D4 to `1N4007`, the earlier run gave roughly:

- rail peak: 11.068 V
- rail valley: 9.626 V
- ripple: 1.443 Vpp
- Vout: 5.015 V
- regulator heat: 2.67 W

I kept those screenshots but labeled them `DEFAULT_DIODE` so I do not mix them up with the final run.

## Problem / lesson

The hardest part today was honestly the vocabulary and getting LTspice set up correctly. I have not learned most of this in class yet.

Ripple makes a lot more sense now. The capacitor charges near the peaks, then feeds the load until the rectified voltage rises high enough to charge it again.

The simple ripple equation is a first-order estimate. In this simulation it came out higher than LTspice because the capacitor started recharging before a full half-cycle had passed.

I also learned that model choice matters. The default diode setup and explicit `1N4007` run were close, but not identical.

## Next action

When the adapter arrives, measure its no-load AC voltage with the multimeter before connecting it to the circuit.

## Saved

- [x] verified LTspice source (`V1_front_end.asc`)
- [x] final 1N4007 screenshots
- [x] earlier/default-diode screenshots labeled clearly
- [x] handwritten notes PDF
- [x] typed notebook transcription
- [ ] physical photos
- [ ] git commit

---

# Session 2 - 2026-11-03 - Hardware: source and parts check

**Revision:** V1 - 7805 linear supply
**Phase:** Bench setup (nothing built or powered yet)

## Goal

Get the adapter output onto bare wires and check that the parts match the design, before any circuit is built.

## What I did

- Read the adapter label: Jameco ReliaPro ADU090150, 120 VAC 60 Hz in, 9 VAC 1500 mA out.
- Cut the barrel plug off the adapter's output cable (adapter unplugged), split the two wires, and stripped about 6 to 8 mm from each.
- Re-measured the no-load AC output on the bare wires: 10.1 VAC (earlier reading with the plug: 10.3 VAC).
- Identified the parts: L7805CV (ST logo, date code 2510), 1N4007 diodes, 2200 uF 25 V capacitors, 30 x 34 x 12 mm TO-220 heatsink, and 10 W 10 ohm ceramic resistors.
- Measured four of the 10 ohm resistors through alligator clips: 10.4, 10.3, 10.2, 10.2 ohm. The body marking is "10 W 10 ohm J" (+/-5%).

## Not done yet

- Meter lead/clip offset reading
- Diode forward-drop check on the four 1N4007s
- Capacitor polarity and voltage check
- Replace the meter's 9 V battery (low-battery icon showing on the display)

## Next action

Replace the meter battery, measure the offset, test the diodes, then build adapter -> bridge and measure the DC output.

## Saved

- [x] adapter label photo
- [x] adapter no-load reading photos
- [x] parts photos
- [ ] diode forward-drop readings
- [ ] bridge stage measurements

---

# Session 3 - [FILL IN - the real date(s) I did this work] — Bridge, capacitor, and oscilloscope setup

V1: 9 VAC adapter → bridge (4× 1N4007) → 2200 µF / 25 V capacitor → L7805CV → 5 V. The regulator is not built yet.

### Bridge build

| Node | Breadboard location |
|---|---|
| AC1 | Row 5 (a–e) |
| AC2 | Row 15 (a–e) |
| DC+ | Row 10 (a–e) |
| DC− | Row 10 (f–j) |

D1: 5a to 10a. D2: 10b to row 15. D3: 5e to 10f. D4: 10g to 15e.

**MEASURED** — Single-diode checks: D1 702 mV forward, OL reverse. D2 649 mV forward on first placement. D3 and D4 about 700 mV each.

**MEASURED** — Unpowered bridge checks (adapter unplugged):

| Test | Red → black | Reading |
|---|---|---|
| 1 | AC1 → DC+ | 654 mV |
| 2 | AC2 → DC+ | OL; 689 mV after D2 correction |
| 3 | DC− → AC1 | 704 mV |
| 4 | DC− → AC2 | 700 mV |
| 5 | AC1 → AC2 | OL |
| 6 | DC− → DC+ | 1872 mV; 1779 mV after D2 correction |
| 7 | AC2 → AC1 | OL |
| 8 | DC+ → DC− | OL |

I found that D2 was misplaced during test 2. Fault details: [FILL IN: backwards or wrong row]. I corrected it and repeated the checks. The 1779 mV reading remains unexplained (expected about 1.4 V).

![Bridge diode check after correction](photos/IMG_9834.jpeg)

### Stage 1 — DC output, no capacitor

Adapter wires at 5c and 15c.

**MEASURED:** Continuity 0.2–0.3 Ω; approximately 10 VAC at the bridge input. First DC attempt read 0 V, possibly due to wrong probe placement (not confirmed). After correcting the clips, I measured **8.93 V DC**.

**CALCULATED:** (2/π) × 12.52 V = 7.97 V. Difference: +12.0%.

The diode drop at microamp current is likely smaller than the 0.88 V taken from the 500 mA **SIMULATED** condition. This may not explain the whole difference: 8.93/13.42 = 0.665 versus 0.637 for a perfect sine. Waveform shape or meter averaging may also matter. I plan to check this on the scope.

![Unfiltered bridge output](photos/IMG_9857.jpeg)

### Stage 2A — Capacitor, no load

I added the 2200 µF, 25 V capacitor at 20e (+) and 20f (−), with the negative stripe on the short lead. Jumpers: 10d → 20d (DC+), 10j → 20j (DC−).

**MEASURED:** Pre-power continuity 0.4 Ω and 0.4 Ω; DC+ to DC− = OL.

**CALCULATED:** V_cap = V_rms × √2 − 2V_F. With 10.0–10.1 V and assumed V_F = 0.2–0.5 V, I predicted 13.1–13.9 V.

| Condition | MEASURED voltage |
|---|---|
| Before test | 2.57 V |
| Initial powered reading | 13.38 V |
| Settled | 13.42 V |
| After discharge through 10 Ω | 0 V |
| After removing resistor | 0.26 V |

The settled voltage is inside the predicted range. The recovered voltage is consistent with dielectric absorption.

![Installed capacitor](photos/IMG_9864.jpeg)
![Measured 13.42 V](photos/IMG_9872.jpeg)
![Discharge](photos/IMG_9873.jpeg)
![Voltage recovery](photos/IMG_9874.jpeg)
![Notebook predictions](photos/IMG_C6A061D7-B519-4F6B-984E-9B94E0FBA232.jpeg)

### Stage 2B — Oscilloscope setup

Rigol DS1054Z. First I saw noise because the tip was not on the compensation terminal. After fixing that, I obtained a clean square wave. Vpp and frequency not recorded.

**MEASURED:** Preliminary ground resistance check, 200 kΩ range, adapter unplugged and scope plugged in: ground clip to wire A and to wire B both OL. Designated scope ground: DC−. This unpowered resistance check alone does not establish safe isolation.

![Scope compensation waveform](photos/IMG_9881.jpeg)

### Load prepared, not powered

Two 10 Ω, 10 W ceramic resistors in series.

**MEASURED:** 20.7 Ω raw.

**CALCULATED:** Approximately 20.4 Ω after subtracting the 0.2–0.3 Ω clip offset.

![Load assembly](photos/IMG_9887.jpeg)

### Open items

- [ ] 1779 mV diode-test reading.
- [ ] Average/peak ratio 0.665 vs 0.637.
- [ ] Real wall and adapter voltage.
- [ ] D2 fault details.
- [ ] Scope compensation Vpp and frequency.
- [ ] Loaded ripple at about 0.55 A (ΔV = I/(2fC)).
- [ ] Datasheet notes with page numbers.
- [ ] Next: scope on the capacitor with the 20.4 Ω load.
- [ ] Regulator build.

### Photo documentation

[Full photo index (54 bench photographs)](photo-index.md).

### AI assistance

Claude (AI) explained theory, guided the steps, and checked my predictions and readings. I did the measurements and calculations at the bench and I am responsible for the content.
