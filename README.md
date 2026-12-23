# Audio Control & Karaoke Mixer PCB (EE 210)

A 5-stage ±9V analog audio processing system featuring stereo-to-mono mixing, vocal suppression (Karaoke mode), Baxandall bass/treble tone shaping, volume attenuation, and a 4-level LED VU meter. Designed, simulated in NI Multisim, breadboarded, and soldered onto a PCB at Penn State University (Fall 2026).

![Soldered Audio Control PCB]

## System Architecture & Verified Specifications

| Stage | Circuit Topology | Key Components | Design Specification |
| :--- | :--- | :--- | :--- |
| **1. Mixer / Karaoke** | SPDT-switched inverting summer / unity difference amplifier | `7.5 kΩ` (1% matched resistors) | Outputs `-(L + R)` (Mixer) or `L - R` (common-mode vocal suppression) |
| **2. Baxandall Tone Control** | Frequency-selective op-amp feedback network | `100 kΩ` pots, `11 kΩ`, `47 nF`, `100 pF`, `470 kΩ` | `±20 dB` gain range (`G_max = 10.09`, `G_min = 0.099`) for bass & treble |
| **3. Volume Control** | Variable resistive voltage divider | `100 kΩ` potentiometer | Continuous `0–100%` scaling; isolated from loading by Stage 5 |
| **4. 4-LED VU Meter** | 4 open-loop op-amp comparators + resistor ladder | `1 kΩ`, `2 kΩ`, `30 kΩ` divider (`±9V` rails) | Trigger thresholds at `0.25 V`, `0.50 V`, `1.00 V`, and `1.50 V` |
| **5. Output Buffer / Attenuator** | High-impedance inverting attenuator | `R_in = 2 MΩ`, `R_f = 500 kΩ` | `|G| = 0.25` (`-12 dB`); bounds output to `0.5–1.0 V` listening level |

## Key Engineering Highlights
* **Dual-Rail Adaptation:** Re-derived the Stage 4 comparator resistor-ladder network when transitioning from the `±15V` breadboard supply to the `±9V` soldered PCB supply to maintain exact `0.25–1.50 V` LED thresholds.
* **Simulation & Hardware Bring-Up:** Simulated all 5 stages in NI Multisim (`OPA2131PA` models), assembled the physical PCB with `TL072` op-amps, and validated stage-by-stage waveforms on an NI myDAQ oscilloscope while debugging op-amp feedback paths and component faults.

## Documentation & Files
* [Full Engineering Design Report (PDF)](./Matthew%20Bochner%20-%20EE210%20Final%20Project%20Report.pdf) — Complete derivations, stage-by-stage Multisim schematics, oscilloscope captures, and bring-up notes.

## Tools & Equipment
* **Simulation & Instrumentation:** NI Multisim, NI ELVISmx, NI myDAQ Oscilloscope, Function Generator, DMM
* **Hardware:** `TL072` Op-Amps, Breadboard Prototyping, Through-Hole PCB Assembly & Soldering

---
*Copyright © 2026 Matthew Bochner. Published strictly for portfolio and recruitment purposes; no license is granted for reuse or academic coursework submission.*
