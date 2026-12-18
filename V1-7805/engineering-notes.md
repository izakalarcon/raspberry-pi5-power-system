# Engineering Notes

Short notes for decisions, mistakes, and fixes that were actually important.

Entries retain their original numbering and measurements. Related investigations are grouped by purpose rather than by date; the [session log](session-log.md) keeps the chronological record.

## Design and measurement decisions

### Entry 1 - 2026-10-07 - V1 - DECISION - SOLVED

**Decision:** Use a 2200 uF / 25 V filter capacitor.

**Why:** I want the 7805 input to stay above about 7 V. If the 9 VAC source is 10% low, it becomes 8.1 VAC.

```text
8.1 * sqrt(2) = 11.46 V peak
11.46 - 1.6 V diode drops = 9.86 V
9.86 - 7.0 = 2.86 V allowable ripple

C >= 0.5 / (2 * 60 * 2.86)
C >= 1459 uF
```

2200 uF is the next value I am using. Even at -20% it would be about 1760 uF, which is still above the calculated minimum.

The 25 V capacitor rating is comfortably above the nominal rectified peak. I am going to measure the real adapter's no-load AC voltage before I treat the hardware voltage margin as verified.

**Result:** Final 1N4007 LTspice run had a rail valley about 9.52 V, which leaves about 2.52 V above the 7 V target (script-extracted, Oct 8).
**What I learned:** Pick the part from the requirement first, then check tolerance and rating instead of just picking a random bigger value.

---

### Entry 6 - 2026-10-08 - V1 - MEASUREMENT METHOD - SOLVED

**What happened:** On Oct 7 I read the rail peak and valley with the LTspice cursor. A cursor only lands where I click, so it can miss the true high or low point.

**Fix:** I exported the waveform data (File > Export data as text) and used a short Python script, written with AI assistance and reviewed by me line by line, to take the true max and min over the last 0.1 s.

| Item | Cursor (Oct 7) | Script (Oct 8) |
|---|---:|---:|
| Rail peak | 10.967 V | 10.978 V |
| Rail valley | 9.540 V | 9.522 V |
| Ripple | 1.427 Vpp | 1.456 Vpp |

The cursor readings were off by about 0.01 to 0.02 V. Small, but it shows hand-reading is not repeatable.

**What I learned:** Use the full data when I can instead of reading values by eye. I plan to use the same approach on the Rigol scope data. The script is in `analysis/`.

---

### Entry 11 - 2026-12-17 - V1 - Capacitor no-load reading, charge and rebound - SOLVED

**CALCULATED:** 13.1–13.9 V.

**MEASURED:** 13.38 V rising to 13.42 V, within the predicted range. Before power-up: 2.57 V; after discharge through 10 Ω: 0 V; after removing the resistor: 0.26 V.

The voltage recovery is consistent with dielectric absorption.

[Settled voltage](photos/IMG_9872.jpeg) · [Discharge](photos/IMG_9873.jpeg) · [Recovery](photos/IMG_9874.jpeg)

## Solved troubleshooting

### Entry 2 - 2026-10-07 - V1 - FAILURE - SOLVED

**What happened:** I searched `7805` in LTspice and picked `LTC7805` thinking it was the regulator I needed.

**Cause:** Same numbers, completely different part. I did not check the datasheet first.

**Fix:** I stopped using it and made a temporary 2N3055 emitter-follower stand-in so I could keep working on the front end.

I originally assumed:

```text
VBE ~= 0.8 V
Vout ~= 5.8 - 0.8 = 5.0 V
```

The model gave a smaller VBE at this operating point, so the output was too high. I adjusted the reference to about 5.47 V and got about 5.015 V out.

**What I learned:** Check the exact part number and datasheet before I use something just because the name looks right.

---

### Entry 3 - 2026-10-07 - V1 - FAILURE - SOLVED

**What happened:** LTspice gave me `This model has multiple definitions` after I pasted my own 1N4007 model line.

**Cause:** LTspice already had a built-in 1N4007 model.

**Fix:** Deleted my extra `.model` line and used the built-in `1N4007` part value instead.

**What I learned:** Read the error first. Do not add a model before checking if LTspice already has it.

---

### Entry 5 - 2026-10-07 - V1 - FAILURE / MODEL CHECK - SOLVED

**What happened:** My earlier LTspice screenshots were from the default/generic diode setup even though I intended to be using 1N4007s.

**What I changed:** Set the Value field of D1-D4 explicitly to `1N4007`, reran the simulation, and saved new cursor screenshots.

**Earlier default-diode run:**

```text
Rail peak   11.068 V
Rail valley  9.626 V
Ripple       1.443 Vpp
Vout         5.015 V
Heat         2.67 W
```

**Final explicit 1N4007 run:**

```text
Rail peak   10.978 V
Rail valley  9.522 V
Ripple       1.456 Vpp
Vout         5.0153 V
Heat         2.66 W
```

These were extracted by script on 2026-10-08. My Oct 7 cursor readings were 10.967 V peak, 9.540 V valley, 1.427 Vpp ripple, and 2.63 W heat.

The final diode drop works out to roughly 0.88 V per conducting diode from the peak result, instead of the roughly 0.83 V I was seeing before.

**What I learned:** A schematic can look basically identical while a different device model changes the numbers. I need to check the actual Value/model field, not just the diode symbol.

---

### Entry 9 - 2026-12-17 - V1 - Unpowered bridge check found a D2 placement fault - SOLVED

**MEASURED:** AC2 → DC+ was OL instead of conducting. After correcting D2 placement, the reading was 689 mV.

Fault details: [FILL IN: backwards or wrong row].

[Retest photo](photos/IMG_9834.jpeg)

## Open investigations and limitations

### Entry 4 - 2026-10-07 - V1 - LIMITATION - OPEN

The 2N3055 stand-in is only there so I can keep learning and simulating the front end. It is not a real 7805 model.

It does not have the 7805's real control circuit, dropout behavior, ripple rejection, current limiting, or thermal behavior.

**Plan:** Use the actual L7805CV datasheet for the real design predictions, then prove the important stuff on the physical circuit with the scope and meter.

Things I still want to compare later:

- real 7805 ripple/output behavior
- actual dropout margin
- actual 1N4007 forward drop vs the roughly 0.88 V implied by the final simulation
- regulator temperature under load

---

### Entry 7 - 2026-11-03 - V1 - ASSUMPTION CHECK - OPEN

**What I measured (MEASURED):** Adapter (Jameco ReliaPro ADU090150, rated 9 VAC at 1500 mA) with no load: 10.3 VAC on Oct 9 (through the barrel plug) and 10.1 VAC on Nov 3 (on the bare wires), meter on V~ 200.

**Why it matters:** The 9 VAC rating applies at full load. Unloaded it reads about 12% higher. My earlier calculations assumed exactly 9 VAC.

**Effect on the calculations (CALCULATED from 10.1 VAC, using 0.88 V per diode from the LTspice run):**

```text
V_peak        = 10.1 * sqrt(2)         = 14.28 V
Rectified pk  = 14.28 - 2(0.88)        = 12.52 V
Ripple (500 mA, 2200 uF)  = 0.5 / (2 * 60 * 0.0022) = 1.89 Vpp
Rail valley   = 12.52 - 1.89           = 10.63 V    (margin above 7 V: 3.63 V)
Avg rail      = 12.52 - 1.89/2         = 11.58 V
Reg heat      = (11.58 - 5.0) * 0.5    = 3.29 W
```

The regulator heat estimate rises from 2.59 W to about 3.3 W. This is an upper bound, because the adapter voltage will drop under load.

**Meter note:** The meter shows a low-battery icon, so readings are less trustworthy until the 9 V battery is replaced.

**Next:** Measure the AC voltage again with a 500 mA load to see the sag, and keep the 7805 on a heatsink with temperature monitoring.

**What I learned:** Check the real source voltage before trusting a rating.

---

### Entry 8 - 2026-11-03 - V1 - PARTS CHECK - OPEN

**Parts confirmed from markings and listings:**

| Part | Marking / listing |
|---|---|
| Regulator | L7805CV, ST logo, date code 2510 |
| Diodes | 1N4007, 1 A, 1000 V (pack label) |
| Filter capacitors | 2200 uF, 25 V, 13 x 20 mm (pack label) |
| Heatsink | 30 x 34 x 12 mm, M3 hole, 12 g. The listing gives no thermal resistance. |
| Load resistors | 10 W 10 ohm J (+/-5%), ceramic |
| Ceramic capacitor kit | Includes 0.1 uF and 0.33 uF values |

**Resistor measurements (MEASURED, through alligator clips, offset not yet subtracted):** 10.4, 10.3, 10.2, 10.2 ohm. All four are inside the +/-5% marking.

**Open issue (heat):** At about 3.3 W the small heatsink may get very hot. Since the listing has no rating, I will measure it:

```text
P = (V_in - V_out) * I
R_heatsink_to_air = (T_heatsink - T_room) / P
```

I will read the heatsink temperature with the IR thermometer at each load step and stop if it reaches about 80 C. The limit should be confirmed against the datasheet's junction temperature spec (page number to add).

**Still to do:** meter offset reading, diode forward drops, capacitor polarity, L7805CV datasheet notes (pinout, ripple rejection, thermal resistance, recommended input/output capacitors, with page numbers).

**What I learned:** A part's listing may not give the number I need, so I plan to measure it.

---

### Entry 10 - 2026-12-17 - V1 - Stage 1 DC reading discrepancy - OPEN

**MEASURED:** 8.93 V DC.

**CALCULATED:** 7.97 V DC; difference +12.0%.

The smaller diode drop at microamp current compared with 0.88 V under the 500 mA **SIMULATED** condition is a likely contributor. It may not explain the whole gap. The ratio of 0.665 versus 0.637 suggests the waveform shape or meter averaging may also matter. I plan to check this on the scope.

[Measured output](photos/IMG_9857.jpeg) · [Notebook prediction](photos/IMG_9F563DDD-97E3-4FCC-98A6-9D11939CD964.jpeg)

---

### Entry 12 - 2026-12-17 - V1 - 1779 mV DC− to DC+ diode-test reading - OPEN

**MEASURED:** 1872 mV initially; 1779 mV after D2 correction.

**CALCULATED:** Expected approximately 1.4 V. Exact cause remains unknown.

[Retest photo](photos/IMG_9836.jpeg)

## AI assistance
Claude (AI) explained theory, guided the steps, and checked my predictions and readings. I did the measurements and calculations at the bench and I am responsible for the content.

ChatGPT assisted with repository organization and formatting.
