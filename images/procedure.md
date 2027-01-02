# Procedure

This is a virtual experiment. Use only the controls and signals the simulator provides. If something is missing, write "not available".

> **Safety note:** this is a virtual experiment. On real equipment, a disconnected capacitor can stay charged. Discharge and verify before touching [5], [13].

## Steps

<p align="center"><img src="images/procedure-flowchart.svg" alt="procedure flowchart" width="420" style="max-width:100%;height:auto;"></p>

<p align="center"><img src="images/proposed-control-panel.svg" alt="proposed control panel" width="640" style="max-width:100%;height:auto;"></p>

1. Open the experiment and check the circuit, settings and available signals.
2. Set supply to 400 V, 50 Hz and source impedance to 0.1 Ω and 0.5 mH per phase.
3. Set the load to 25 kW / 18.75 kVAR and the bank rating to 25 kVAR.
4. Select connection **C1** and keep the contactor open.
5. Record the baseline voltage, source current, P, Q and power factor.
6. Start the run. The close command is given at 0.100 s and contact closure is expected at 0.120 s.
7. Note the peak current and peak capacitor voltage around closure, with phase and units.
8. At 0.300 s, check settling. Treat the response as settled if the RMS current changes by less than 2 % over the next five cycles (0.1 s).
9. Record the steady-state readings with the bank connected.
10. If supported, apply the load steps at 0.500 s (40 kW / 30 kVAR) and 0.800 s (10 kW / 7.5 kVAR). Record each.
11. Reset the simulator. Repeat steps 4–10 for **C2, C3 and C4**.

## Observation table 1: steady state at normal load

| Bank | V<sub>LL</sub> (V) | I before (A) | I after (A) | Q before (kVAR) | Q after (kVAR) | PF before | PF after |
|---|---|---|---|---|---|---|---|
| C1 | | | | | | | |
| C2 | | | | | | | |
| C3 | | | | | | | |
| C4 | | | | | | | |

## Observation table 2: switching transient

| Bank | Closure time (s) | Peak current (A) | Peak capacitor voltage (V) | Settled by 0.300 s? | Neutral current (A), if available |
|---|---|---|---|---|---|
| C1 | | | | | |
| C2 | | | | | |
| C3 | | | | | |
| C4 | | | | | |

## Observation table 3: load variation

| Bank | Load | Source current (A) | Q (kVAR) | PF (lag/lead) |
|---|---|---|---|---|
| | 40 kW / 30 kVAR | | | |
| | 10 kW / 7.5 kVAR | | | |

## Analysis and conclusion

1. Compare your readings with the reference values in [theory.md](theory.md): % error = (measured − calculated) / calculated × 100.
2. Which load condition was over-compensated? What happened to the current?
3. Did the four connections differ? Support your answer with readings.
