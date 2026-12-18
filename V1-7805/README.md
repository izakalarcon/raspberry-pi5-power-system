# V1 — 7805 Linear Power Supply

The goal of V1 is to understand the rectifier, filter and linear regulator before moving to a switching power supply.

**Current status (2026-12-17):** The bridge and capacitor are built and tested unloaded. The scope has been set up and the resistor load prepared, but loaded ripple testing and regulator construction are still pending.

## Circuit

```text
9 VAC, 60 Hz adapter
        ↓
4 × 1N4007 full-wave bridge
        ↓
2200 µF / 25 V smoothing capacitor
        ↓
L7805CV linear regulator (not built yet)
        ↓
5 V output
```

## Design targets

| Parameter | Target |
|---|---|
| Output voltage | 5.0 V ± 2% (4.90–5.10 V) |
| Output load | 0–500 mA |
| Output ripple | Below 50 mV peak-to-peak at 500 mA |
| Regulator input | Above about 7 V |
| Regulator temperature | Below thermal shutdown; check datasheet limits |

These are design targets, not verified results.

## Parts

| Part | Specification |
|---|---|
| Adapter | Jameco ReliaPro ADU090150; 9 VAC, 1500 mA |
| Rectifier | 4 × 1N4007 |
| Filter | 2200 µF, 25 V electrolytic |
| Regulator | L7805CV |
| Heatsink | 30 × 34 × 12 mm TO-220; thermal resistance unknown |
| Load resistors | 10 Ω, 10 W ceramic |

## Progress

- [x] Hand calculations and initial LTspice front-end simulation
- [x] Export and analyze LTspice waveforms with Python
- [x] Adapter and parts check
- [x] Bridge build and unpowered diode checks
- [x] First unfiltered DC output measurement
- [x] Filter capacitor installed and tested unloaded
- [x] Scope compensation waveform observed
- [x] Series resistive load prepared (not powered)
- [ ] Verify scope compensation readings and safe isolation before probing
- [ ] Measure loaded rectifier/filter ripple
- [ ] Build the L7805CV regulator and test its output
- [ ] Characterize ripple, regulation, heat and efficiency

## Results so far

| Condition | CALCULATED | MEASURED |
|---|---:|---:|
| Bridge without capacitor or load | 7.97 V DC | 8.93 V DC |
| Bridge + capacitor, no load | 13.1–13.9 V DC | 13.42 V DC |

The first result differs by +12.0%; the cause is still under investigation. The capacitor voltage is within the calculated range. See [test results](test-results.md) for conditions and the separate simulation results.

<a href="photos/IMG_9864.jpeg"><img src="photos/presentation/IMG_9864.jpeg" alt="Bench setup with filter capacitor" width="550"></a>

## Next session

- Record scope compensation frequency and Vpp.
- Establish safe isolation and a suitable ground reference before connecting the scope to the circuit; the preliminary unpowered resistance check alone does not prove isolation.
- Measure loaded rail voltage and ripple using the prepared series resistors, then compare with the ripple estimate.
- Resolve the unexplained diode-test reading and average-to-peak ratio discrepancy where possible.
- Review the L7805CV datasheet with page references before regulator construction.

The simulated output used a 2N3055 emitter-follower stand-in. It does not verify real 7805 output ripple, dropout, current limiting or thermal performance.

## Documentation

- [Session log](session-log.md) — V0 calculations and simulation through V1 bench work
- [Engineering notes](engineering-notes.md) — decisions and investigations
- [Test results](test-results.md) — measurements and predictions
- [LTspice schematic](simulation/V1_front_end.asc) · [Simulation screenshots](simulation/screenshots/)
- [Python analysis](analysis/README.md)
- [Bench photographs](photo-index.md)
- [Original handwritten notebook](notebook/handwritten-notes-original.pdf) · [Transcription](notebook/handwritten-notes.md)
