# V1 Test Results

Values are labeled **CALCULATED**, **SIMULATED**, or **MEASURED**. Test conditions matter: loaded simulation results are not directly comparable to unloaded bench results.

## 1. Initial LTspice run (2026-10-07; script extraction 2026-10-08)

Conditions: 9 VAC nominal, 60 Hz, four 1N4007 diodes, 2200 µF filter, 10 Ω regulated-side load, 2N3055 stand-in.

| Item | CALCULATED | SIMULATED | MEASURED at equivalent conditions |
|---|---:|---:|---|
| Rail peak | 11.13 V | 10.978 V | Pending |
| Rail valley | 9.23 V | 9.522 V | Pending |
| Rail ripple | 1.89 Vpp | 1.456 Vpp | Pending |
| Output voltage | 5.00 V | 5.0153 V | Pending |
| Regulator power dissipation | 2.59 W | 2.66 W | Pending |

These simulation values were extracted from the full waveform, not read from cursors. The simulated regulator is not a real 7805 model.

![LTspice waveform analyzed with Python](analysis/ripple_plot_simple.png)

[V0 simulation in the session log](session-log.md#v0-research-and-simulation) · [Python script and raw export](analysis/README.md)

## 2. Adapter and parts (2026-11-03)

| Item | MEASURED |
|---|---:|
| Adapter output with barrel plug (Oct 9) | 10.3 VAC |
| Adapter output on bare wires (Nov 3) | 10.1 VAC |
| Four nominal 10 Ω resistors, raw readings | 10.4, 10.3, 10.2, 10.2 Ω |

The earlier meter low-battery indication is noted in the [session log](session-log.md).

## 3. Bridge (2026-12-17)

| Condition | CALCULATED | MEASURED |
|---|---:|---:|
| AC at bridge input | — | About 10 VAC |
| Unfiltered bridge DC, unloaded | 7.97 V | 8.93 V |

The +12.0% difference is open. D2 placement was corrected during the unpowered diode checks; the DC− to DC+ reading of 1779 mV remains unexplained. See the full diode table in the [session log](session-log.md).

## 4. Bridge + capacitor, no load (2026-12-17)

| Condition | CALCULATED | MEASURED |
|---|---:|---:|
| Filtered DC rail | 13.1–13.9 V | 13.38 V initially; 13.42 V settled |
| Before powering the circuit | — | 2.57 V |
| After 10 Ω discharge | — | 0 V |
| After resistor removal | — | 0.26 V |

The no-load output agrees with the predicted range. The rebound is consistent with dielectric absorption.

[Bench photo](photos/IMG_9872.jpeg) · [Discharge photo](photos/IMG_9873.jpeg)

## 5. Loaded hardware and regulator (pending)

Prepared load: two 10 Ω, 10 W resistors in series; **MEASURED** 20.7 Ω raw; **CALCULATED** about 20.4 Ω after clip-offset correction. No powered load reading yet.

| Measurement | Status |
|---|---|
| Loaded rail peak, valley and ripple | Pending |
| Actual load current | Pending |
| L7805CV output voltage and ripple | Pending |
| Load regulation, temperature, efficiency | Pending |

See [engineering notes](engineering-notes.md) for the working explanations and unresolved questions. No values have been added for tests that have not happened.
