# Experimental Procedure

This is a virtual experiment. Use the simulator's implemented controls and measurements only. Record actual readings; do not copy analytical references as results or treat conceptual images as simulator output. If a control or signal is absent, record “not available.”

## Settings

Use the following nominal values when supported: 400 V RMS line-to-line, 50 Hz, R–Y–B; source neutral grounded; source impedance 0.1 Ω and 0.5 mH per phase; normal load 25 kW / 18.75 kVAR inductive; capacitor bank 25 kVAR; initial bank open and capacitor voltage specified as 0 V.

## Run sequence

Repeat the following steps separately for C1 star-grounded, C2 star-neutral, C3 star-floating, and C4 delta. Reset between runs and keep settings consistent.

1. Inspect the circuit and note which settings, signals, and timing controls are actually available.
2. Set the normal load, select one bank, and leave its contactor open. Record baseline voltage, source current, load current, reactive power, and numerical power factor if available.
3. Start the run. Issue the close command at 0.100 s. The specified 20 ms delay implies nominal contact closure at 0.120 s; distinguish the command from verified physical closure.
4. Observe voltage and current around closure. Record signal names, measurement points, units, and whether readings are RMS, peak, or instantaneous. Do not estimate missing peaks or draw a waveform.
5. Check the response at 0.300 s. Call it settled only if the measured signal is stable by an explicitly stated criterion.
6. If discrete timed load steps are supported, change to 40 kW / 30 kVAR at 0.500 s and 10 kW / 7.5 kVAR at 0.800 s. If only manual controls are available, record that instead of claiming exact step times.
7. Record the final readings, reset, and repeat for the next bank.

## Topology checks

- **C1:** star point directly grounded.
- **C2:** star point connected to source neutral by a conductor; do not assume neutral current or voltage without measurements.
- **C3:** star point $N_f$ isolated from neutral and ground.
- **C4:** branches R–Y, Y–B, and B–R. Keep delta branch current distinct from source line current; balanced $I_L=\sqrt{3}I_{branch}$.

## Observation record

| Bank | Settings / initial state | Close command / actual closure | Baseline readings | Switching / 0.300 s readings | Load-step readings | Notes / unavailable signals |
|---|---|---|---|---|---|---|
| C1 | | | | | | |
| C2 | | | | | | |
| C3 | | | | | | |
| C4 | | | | | | |

Include units and measurement references in every entry. Label each value as measured or calculated. For C2/C3, record neutral-related quantities only if the model provides them.

## Analysis

Compare measured results with the ideal references in [aim.md](aim.md) and [theory.md](theory.md). Explain differences using actual settings and model limitations. Do not report transient peaks, settling time, or topology effects without supporting model data.
