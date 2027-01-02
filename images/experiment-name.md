# Switching Transients and Reactive-Power Compensation of a Three-Phase Capacitor Bank

## Overview

A shunt capacitor bank supplies reactive power close to an inductive load, so the source has to deliver less of it. Connecting the bank also produces a short charging transient. In this experiment you study both effects for four bank connections, one at a time.

<p align="center"><img src="images/experiment-overview.svg" alt="Test system" width="640" style="max-width:100%;height:auto;"></p>

## Bank connections

| Code | Connection | Star point | Capacitance per branch (25 kVAR) |
|---|---|---|---|
| C1 | Star-grounded | Directly earthed | 497.4 µF |
| C2 | Star-neutral | Wired to source neutral | 497.4 µF |
| C3 | Star-floating | Isolated (N<sub>f</sub>) | 497.4 µF |
| C4 | Delta | None | 165.8 µF |

## Nominal conditions

| Parameter | Value |
|---|---|
| Supply | 400 V RMS line-to-line, 50 Hz, phases R–Y–B, source neutral earthed |
| Source impedance | 0.1 Ω in series with 0.5 mH per phase |
| Normal load | 25 kW, 18.75 kVAR inductive |
| Capacitor bank | 5–40 kVAR range; 25 kVAR for reference calculations |
| Initial condition | Bank open, capacitor voltage 0 V |

## Event sequence

<p align="center"><img src="images/event-timeline.svg" alt="Event sequence" width="640" style="max-width:100%;height:auto;"></p>

These are design values for the experiment. Confirm which of them the simulator actually implements.
