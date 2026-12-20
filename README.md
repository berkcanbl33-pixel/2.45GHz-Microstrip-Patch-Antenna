# 2.45 GHz Microstrip Patch Antenna — CST Simulation

Design and preliminary electromagnetic simulation of a 2.45 GHz microstrip patch antenna using CST Studio Suite 2026.

## Project Overview

This academic project focuses on designing and optimizing a rectangular microstrip patch antenna on an FR-4 substrate.

The main objective is to improve antenna impedance matching near 2.45 GHz through patch length adjustment and inset-feed optimization.

**Project Status:** First-stage simulation and S11 optimization completed. Further numerical validation and experimental measurements are planned.

## Software and Design Parameters

| Parameter | Value |
|---|---|
| Software | CST Studio Suite 2026 Learning Edition |
| Solver | Frequency Domain Solver |
| Frequency range | 2.0–3.0 GHz |
| Substrate | FR-4 (lossy) |
| Relative permittivity | Approximately 4.3 |
| Substrate dimensions | 50 x 50 x 1.6 mm |
| Conductor | Copper, 0.035 mm |
| Patch width | 37.58 mm |
| Optimized patch length | 27.90 mm |
| Feed-line width | 3.10 mm |
| Inset depth | 6.00 mm |
| Inset side clearance | 0.50 mm per side |

## Optimization Results

Four design configurations were studied.

| Design | Patch Length | Feed Type | S11 near 2.45 GHz |
|---|---|---|---|
| Reference antenna | 29.14 mm | Edge feed | -3.41 dB |
| Optimization 1 | 27.45 mm | Edge feed | -8.03 dB |
| Optimization 2 | 27.45 mm | Inset feed | -9.01 dB |
| Optimization 3 | 27.90 mm | Inset feed | -10.92 dB |

The optimization process improved the simulated input reflection coefficient by adjusting the patch length and introducing an inset-feed structure.

## Preliminary Simulation Results

| Performance Metric | Result |
|---|---|
| Target frequency | 2.45 GHz |
| Minimum S11 | -10.915338 dB |
| Frequency of minimum S11 | Approximately 2.45 GHz |
| S11 at 2.450225 GHz | -10.91522 dB |
| Lower -10 dB frequency | Approximately 2.4276 GHz |
| Upper -10 dB frequency | Approximately 2.4747 GHz |
| -10 dB impedance bandwidth | Approximately 47.1 MHz |
| Fractional bandwidth | Approximately 1.92% |

The simulated design satisfies the -10 dB reflection coefficient criterion near 2.45 GHz. However, its -10 dB bandwidth does not cover the entire 2.4 GHz Wi-Fi band.

## Simulation Limitations

Adaptive tetrahedral mesh refinement was disabled because of CST Learning Edition mesh limitations.

Although the broadband frequency sweep converged, mesh independence has not been verified. Reported values are preliminary simulation results, not experimentally validated antenna performance.

Antenna gain, radiation efficiency, and radiation patterns have not yet been evaluated.

## Future Work

- Investigate mesh sensitivity and simulation accuracy.
- Analyze antenna gain and radiation patterns.
- Evaluate radiation efficiency.
- Investigate further geometry optimization.
- Consider PCB fabrication and VNA measurements.

## Project Files

CST models, antenna geometry screenshots, S11 plots, and the technical report will be added to this repository after review.

## Author

**Berkcan Demircan**

Electrical and Electronics Engineering Student  
Karabük University

Academic Graduation Project — In Progress.
