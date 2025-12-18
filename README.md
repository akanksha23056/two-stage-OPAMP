# two-stage-OPAMP
Design and simulation of a two-stage CMOS operational amplifier with Miller compensation, meeting gain, stability, and bandwidth specifications using Cadence Virtuoso.

# Two-Stage CMOS Operational Amplifier (Type-I)

This project involves the design, analysis, and simulation of a **two-stage CMOS operational amplifier** using a **1 μm CMOS process**, with the goal of meeting key analog performance specifications such as gain, bandwidth, stability, and slew rate.

The design follows a **specification-driven analog design approach**, starting from theoretical calculations and transistor sizing, followed by schematic implementation and validation using industry-standard EDA tools.

---

## Overview

A two-stage CMOS op-amp is a fundamental building block in analog and mixed-signal IC design, widely used in filters, ADC/DAC interfaces, sensor front-ends, and low-power signal processing systems.

This design consists of:
- A **differential input stage** providing high gain and good common-mode rejection
- A **common-source second stage** to boost overall gain and output swing
- **Miller (dominant-pole) compensation** to ensure frequency stability and sufficient phase margin

The project emphasizes understanding the trade-offs between gain, bandwidth, stability, power, and output swing.

---

## Design Specifications

| Parameter | Target |
|---------|--------|
| CMOS Technology | 1 μm |
| Supply Voltage (VDD) | 1.8 V |
| Load Capacitance (CL) | 10 pF |
| DC Gain | ≥ 60 dB |
| Gain-Bandwidth Product | 5 MHz |
| Phase Margin | > 60° |
| Slew Rate | > 5 V/μs |
| ICMR | 0.8 V – 1.6 V |

---

## Design Methodology

1. **Specification Analysis**  
   Identified performance targets and constraints such as GBW, phase margin, slew rate, and ICMR.

2. **Analytical Transistor Sizing**  
   - Sized input differential pair based on GBW and compensation capacitor  
   - Determined bias currents using slew rate requirements  
   - Sized current mirror and second-stage transistors to meet ICMR and output swing constraints

3. **Frequency Compensation**  
   Implemented **Miller compensation** to introduce a dominant pole and ensure stable closed-loop behavior.

4. **Schematic Implementation**  
   Implemented the complete op-amp schematic in **Cadence Virtuoso**.

---

## Simulation and Results

The design was verified using **Cadence Virtuoso** with AC, DC, and transient simulations.

### Key Results:
- **DC Gain:** 59.9 dB  
- **Gain-Bandwidth Product:** 5.03 MHz  
- **Phase Margin:** 76.7°  
- **Slew Rate:** 13.36 V/μs  
- **ICMR:** 1.1 V – 1.6 V  
- **Output Swing (p-p):** 1.299 V  

These results meet or exceed the target specifications.

---

## Tools Used

- **Cadence Virtuoso** – schematic design and simulation  
- **Analog CMOS design theory** – transistor sizing and stability analysis  
- **AC, DC, and transient analysis**

---

## Learning Outcomes

- Gained hands-on experience with **spec-driven analog IC design**
- Understood the role of **frequency compensation** and stability in op-amps
- Strengthened ability to interpret simulation results and debug analog circuits
- Developed intuition for **trade-offs in analog CMOS design**

---

## References

- P. E. Allen and D. R. Holberg, *CMOS Analog Circuit Design*  
- AIC Design Lecture Notes on Two-Stage Op-Amps
