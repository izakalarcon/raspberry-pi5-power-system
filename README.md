# Raspberry Pi 5 Power System

I am an electrical engineering student building a custom power system for a Raspberry Pi 5 to learn power electronics hands-on. I want to understand why the circuit works, not just buy a finished 5 V module.

I work through requirements, hand calculations, LTspice simulation, hardware, measurements, troubleshooting, and eventually PCB design.

## Current project: V1 — 7805 linear supply

**Status (2026-12-17):** Bridge rectifier and filter capacitor built and measured with no load. The regulator is not built yet.

```text
9 VAC adapter → 4 × 1N4007 → 2200 µF filter → L7805CV → 5 V
                   built          built        pending
```

| Latest bench result | MEASURED |
|---|---:|
| Bridge output, no capacitor or load | 8.93 V DC |
| Bridge + capacitor, no load (settled) | 13.42 V DC |

[View V1 design and test plan](V1-7805/README.md) · [All test results](V1-7805/test-results.md)

<a href="V1-7805/photos/IMG_9872.jpeg"><img src="V1-7805/photos/presentation/IMG_9872.jpeg" alt="Bridge and filter capacitor on the bench, measured at 13.42 V" width="600"></a>

## Project roadmap

| Version | Goal | Status |
|---|---|---|
| V0 | Research, hand calculations and initial LTspice / Python analysis | Complete (initial design phase) |
| V1 | Build and test a 7805 linear supply | In progress |
| V2 | Characterize ripple, load regulation, efficiency and heat | Planned |
| V3 | Design and test a higher-current buck converter PCB | Planned |
| V4 | Integrate with Raspberry Pi 5 and add power monitoring | Planned |

The V1 supply is a learning platform, not the final Raspberry Pi 5 power supply.

## Documentation

- [Session log](V1-7805/session-log.md) — my chronological journal from V0 research and simulation through V1 hardware, including mistakes and observations.
- [Engineering notes](V1-7805/engineering-notes.md) — design decisions, troubleshooting and open questions.
- [Test results](V1-7805/test-results.md) — CALCULATED, SIMULATED and MEASURED values, with test conditions.
- [LTspice files](V1-7805/simulation/) — schematic and simulation screenshots.
- [Python analysis](V1-7805/analysis/README.md) — waveform data extraction and plotting.
- [Bench photos](V1-7805/photo-index.md) — photographs grouped by test stage.
- [Notebook transcription](V1-7805/notebook/handwritten-notes.md) — original learning notes.

I keep the calculated, simulated and measured values separate, and I do not hide mistakes. The initial LTspice simulation uses a 2N3055 stand-in, not a validated 7805 regulator model.

## Tools

LTspice · Rigol DS1054Z · Digital multimeter · Python · Power resistors / dummy loads · KiCad (planned PCB work)

## Author

**Izak Alarcon** — Electrical engineering student interested in power electronics and power systems. Currently seeking electrical engineering internship opportunities.
