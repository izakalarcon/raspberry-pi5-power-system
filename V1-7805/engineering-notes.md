# Engineering notes

These are the things I wanted to understand better while working on the power supply. The [session log](session-log.md) has the full build process, and the [test results](test-results.md) has the measurements in one place.

## V0 — Research and simulation

### Oct 7 — Why I chose a 2200 µF capacitor

I wanted the voltage going into the 7805 to stay above about 7 V, even if the adapter voltage was lower than expected. Instead of just picking a capacitor, I worked out how much capacitance I needed.

**CALCULATED:**

```text
8.1 * sqrt(2) = 11.46 V peak
11.46 - 1.6 = 9.86 V after the bridge
9.86 - 7.0 = 2.86 V allowable ripple

C >= 0.5 / (2 * 60 * 2.86)
C >= 1459 uF
```

I picked 2200 µF / 25 V. Even with a -20% tolerance, it would be about 1760 µF. The voltage rating also gives room above the nominal rectified peak.

The final 1N4007 run gave a **SIMULATED** valley of about 9.52 V (from the Oct 8 script), leaving about 2.52 V above my 7 V target. I still needed to check the real adapter voltage and test the actual circuit.

### Oct 7 — I picked the wrong regulator

I searched for 7805 in LTspice and selected LTC7805 without checking the datasheet. It turned out to be a switching controller, not the linear regulator I have.

I used a 2N3055 emitter follower for now so I could keep working on the rectifier and filter. I originally expected:

```text
V_BE ~= 0.8 V
V_out ~= 5.8 - 0.8 = 5.0 V
```

The simulated V_BE was smaller than I expected. I changed the reference to about 5.47 V and got about 5.015 V out.

That doesn't mean I've simulated a real 7805. The 2N3055 setup doesn't represent its control circuit, dropout, ripple rejection, current limit or thermal behavior. I still need the L7805CV datasheet and real bench measurements for those.

### Oct 7 — Problems with the diode models

LTspice gave me the error `This model has multiple definitions` after I added my own 1N4007 model. It already had one built in, so I removed the extra model line.

I also realized some of my earlier screenshots used the default diode instead of the 1N4007. After setting D1–D4 to 1N4007, I reran the circuit.

| **SIMULATED** | Default diode | 1N4007 |
|---|---:|---:|
| Rail peak | 11.068 V | 10.978 V |
| Rail valley | 9.626 V | 9.522 V |
| Ripple | 1.443 Vpp | 1.456 Vpp |
| Output | 5.015 V | 5.0153 V |
| Heat estimate | 2.67 W | 2.66 W |

These are the results extracted on Oct 8. The calculated diode drop from the peak changed from roughly 0.83 V to 0.88 V per conducting diode. I want to compare that with the physical diodes under similar conditions later.

Even though the schematic looked the same, changing the model affected the results. I need to check the part value, not just the symbol.

### Oct 8 — Getting better readings with Python

When I used the LTspice cursors on Oct 7, I was just clicking where the waveform looked highest or lowest. I exported the data and used a Python script to find the maximum and minimum over the last 0.1 s instead. The script was written with AI assistance, and I reviewed it line by line.

| **SIMULATED** | Cursor | Script |
|---|---:|---:|
| Rail peak | 10.967 V | 10.978 V |
| Rail valley | 9.540 V | 9.522 V |
| Ripple | 1.427 Vpp | 1.456 Vpp |
| Heat estimate | 2.63 W | 2.66 W |

The peak and valley differences were only about 0.01 to 0.02 V, but using the complete data makes more sense than guessing where to put the cursor. I want to use a similar approach when I export data from my Rigol scope.

[Python script and waveform analysis](analysis/README.md)

## V1 — Hardware

### Nov 3 — Why is my 9 VAC adapter reading higher?

My Jameco ReliaPro ADU090150 is rated 9 VAC at 1500 mA. With no load, I got **MEASURED** 10.3 VAC on Oct 9 through the barrel plug, then 10.1 VAC on Nov 3 at the bare wires (meter on the 200 V AC range).

The no-load voltage is about 12% higher than the rated voltage. My original calculations used exactly 9 VAC, so I wanted to see how using 10.1 VAC would change the predictions.

**CALCULATED** (using the simulated 0.88 V diode drop):

```text
V_peak        = 10.1 * sqrt(2) = 14.28 V
Rectified pk  = 14.28 - 2(0.88) = 12.52 V
Ripple        = 0.5 / (2 * 60 * 0.0022) = 1.89 Vpp
Rail valley   = 12.52 - 1.89 = 10.63 V
Margin        = 3.63 V above 7 V
Average rail  = 12.52 - 1.89/2 = 11.58 V
Regulator heat = (11.58 - 5.0) * 0.5 = 3.29 W
```

The heat estimate went from 2.59 W to about 3.3 W. This is still a rough estimate using the unloaded adapter voltage, not a measurement of the loaded circuit. I need to measure the adapter sag under load.

The meter had a low-battery warning at the time, which is another reason to recheck the readings.

### Nov 3 — Will my heatsink be enough?

I checked the parts before building. The L7805CV has the ST logo and date code 2510. The diode pack says 1N4007, 1 A, 1000 V, and the filter capacitor pack says 2200 µF, 25 V, 13 × 20 mm. My ceramic capacitor kit has 0.1 µF and 0.33 µF values.

The four 10 Ω, 10 W, ±5% ceramic resistors read **MEASURED** 10.4, 10.3, 10.2 and 10.2 Ω before subtracting the clip offset.

My main concern is the heat. The TO-220 heatsink is 30 × 34 × 12 mm, has an M3 hole and weighs 12 g, but the listing doesn't give its thermal resistance. I don't know yet whether it's enough for the regulator.

```text
P = (V_in - V_out) * I
R_heatsink_to_air ~= (T_heatsink - T_room) / P
```

I want to compare the heat estimate with temperature readings under load. I had written about 80 °C as a provisional heatsink stop point, but I still need to check the datasheet's junction-temperature limit and thermal resistance before deciding on test limits.

The datasheet notes are unfinished: pinout, dropout, ripple rejection, thermal resistance and recommended input/output capacitors, with page numbers.

### Dec 17 — My D2 diode was in the wrong position

Before turning anything on, I tested the bridge with the meter in diode mode. AC2 to DC+ showed OL when I expected it to conduct. I corrected D2's placement and got **MEASURED** 689 mV on the retest.

The check caught the problem before I powered the circuit. Exact placement mistake: [FILL IN: backwards or wrong row].

[Retest photo](photos/IMG_9834.jpeg)

### Dec 17 — Why was my DC voltage higher than I calculated?

Without the capacitor or a load, I expected **CALCULATED** 7.97 V DC but got **MEASURED** 8.93 V DC, a difference of +12.0%.

I used the 0.88 V diode drop from my 500 mA simulation in the calculation. The diodes probably have a smaller drop with very little current flowing, but that may not explain the whole difference.

The average-to-peak comparison was 0.665 instead of 0.637 for a perfect rectified sine. The actual waveform or the way the meter averages it could also matter. I want to look at it on the scope before saying I know the cause.

[Meter reading](photos/IMG_9857.jpeg) · [My notebook calculation](photos/IMG_9F563DDD-97E3-4FCC-98A6-9D11939CD964.jpeg)

### Dec 17 — The capacitor voltage came back after I discharged it

I predicted **CALCULATED** 13.1–13.9 V without a load. The voltage went from **MEASURED** 13.38 V to 13.42 V, which was in that range.

What caught my attention was that the capacitor already had 2.57 V before the test. After I unplugged the adapter and discharged it through a 10 Ω resistor, the meter read 0 V. When I removed the resistor, the voltage slowly came back up to 0.26 V.

The rebound is consistent with dielectric absorption.

[13.42 V reading](photos/IMG_9872.jpeg) · [Discharge](photos/IMG_9873.jpeg) · [Rebound](photos/IMG_9874.jpeg)

### Dec 17 — The diode reading I still can't explain

I expected about 1.4 V across two diode junctions from DC− to DC+. Instead, I measured 1872 mV before fixing D2 and 1779 mV afterward.

The other bridge checks helped me find the D2 mistake, but I still don't understand this particular reading. I'm leaving it open instead of assuming the reason.

[Retest photo](photos/IMG_9836.jpeg)

## AI assistance

Claude (AI) explained theory, guided the steps, and checked my predictions and readings. I did the measurements and calculations at the bench and I am responsible for the content.

ChatGPT assisted with repository organization and rewriting these notes from my recorded work.
