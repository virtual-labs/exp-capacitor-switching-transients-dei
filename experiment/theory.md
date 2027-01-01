# Theory: Three-Phase Capacitor Switching Transients

A shunt capacitor bank is connected in parallel with an R–L load at the supply bus. It supplies leading reactive power locally, reducing the reactive component of source current. Closing the bank also connects capacitors whose initial voltages may differ from the instantaneous bus voltages; source resistance and inductance limit and shape the resulting charging transient.

Numbers in square brackets refer to [references.md](references.md).

## 1. Why reactive power is compensated

Inductive loads such as motors and transformers draw reactive power in addition to active power. Supplying it from a distant source increases line current. A shunt capacitor bank supplies it locally, which reduces current and losses and supports the bus voltage [1], [2].

In this system the line loss in the 0.1 Ω source resistance (3I²R) falls from about 610 W to 415 W at normal load, a reduction of about 32 % (calculated).

<p align="center"><img src="images/three-phase-supply.svg" alt="Three-phase source" width="640" style="max-width:100%;height:auto;"></p>

## 2. Three-phase power

For a balanced system with RMS quantities:

<p align="center">P = √3 · V<sub>LL</sub> · I<sub>L</sub> · cos φ</p>

<p align="center">Q = √3 · V<sub>LL</sub> · I<sub>L</sub> · sin φ</p>

<p align="center">S = √(P<sup>2</sup> + Q<sup>2</sup>)</p>

<p align="center">PF = P / S</p>

<p align="center">I<sub>L</sub> = S / (√3 · V<sub>LL</sub>)</p>

Inductive Q is taken as positive (lagging) and capacitive Q as negative (leading).

## 3. Compensation

With a bank of rating Q<sub>C</sub>:

<p align="center">Q<sub>net</sub> = Q<sub>L</sub> − Q<sub>C</sub></p>

<p align="center">S = √(P<sup>2</sup> + Q<sub>net</sub><sup>2</sup>)</p>

P does not change. The source current falls only if |Q<sub>net</sub>| is smaller than the original Q<sub>L</sub>.

<p align="center"><img src="images/power-triangles.svg" alt="Power triangle" width="640" style="max-width:100%;height:auto;"></p>

<p align="center"><img src="images/phasor-diagram.svg" alt="Phasor diagram" width="640" style="max-width:100%;height:auto;"></p>

The bank also raises the bus voltage slightly. An estimate is ΔV/V ≈ Q<sub>C</sub>/S<sub>sc</sub>, where S<sub>sc</sub> ≈ V<sub>LL</sub>²/X<sub>s</sub> ≈ 1019 kVA is the short-circuit power from the source reactance. For 25 kVAR this is about 2.5 %.

## 4. Capacitor sizing and connections

With ω = 2πf:

| Quantity | Star | Delta |
|---|---|---|
| Voltage across each branch | V<sub>LL</sub>/√3 = 230.9 V | V<sub>LL</sub> = 400 V |
| Capacitance per branch | Q<sub>C</sub>/(ωV<sub>LL</sub>²) = 497.4 µF | Q<sub>C</sub>/(3ωV<sub>LL</sub>²) = 165.8 µF |
| Branch current | 36.1 A | 20.8 A |
| Line current | 36.1 A | 36.1 A |

<p align="center"><img src="images/bank-comparison-2x2.svg" alt="Bank connections" width="640" style="max-width:100%;height:auto;"></p>

<p align="center"><img src="images/star-grounded.svg" alt="Star-grounded bank" width="520" style="max-width:100%;height:auto;"></p>

<p align="center"><img src="images/star-neutral.svg" alt="Star-neutral bank" width="520" style="max-width:100%;height:auto;"></p>

<p align="center"><img src="images/star-floating.svg" alt="Star-floating bank" width="520" style="max-width:100%;height:auto;"></p>

<p align="center"><img src="images/delta-connected.svg" alt="Delta-connected bank" width="520" style="max-width:100%;height:auto;"></p>

In an ideal balanced system with all poles closing together, the phase voltages sum to zero, so C1, C2 and C3 behave the same and C4 gives the same line quantities. Differences appear with unbalance, pole-by-pole closing, a faulty unit or unequal residual charge:

To observe these differences in the simulator, set a small pole-closing difference (for example 2 ms). With 0 ms and balanced phases, neutral current and star-point shift stay zero.

- **C1 / C2:** zero-sequence current has a path through earth or the neutral wire.
- **C3:** there is no zero-sequence path; the star point voltage can shift.
- **C4:** branches see only line-to-line voltage, so no zero-sequence voltage appears across them. Each unit must be rated for the full line voltage.

## 5. Effect of load variation (fixed 25 kVAR bank, calculated)

| Load | Q<sub>net</sub> | PF without → with bank | Source current without → with bank |
|---|---|---|---|
| 10 kW / 7.5 kVAR | −17.5 kVAR | 0.80 lag → 0.50 lead | 18.0 A → 29.1 A |
| 25 kW / 18.75 kVAR | −6.25 kVAR | 0.80 lag → 0.97 lead | 45.1 A → 37.2 A |
| 40 kW / 30 kVAR | +5 kVAR | 0.80 lag → 0.99 lag | 72.2 A → 58.2 A |

At light load the fixed bank makes the current **higher** than without it. Banks switched in steps by a power factor controller avoid this [2], [5].

<p align="center"><img src="images/load-step-concept.svg" alt="Load-step response" width="640" style="max-width:100%;height:auto;"></p>

## 6. Effect of capacitor-bank rating (25 kW / 18.75 kVAR load, calculated)

| Bank (kVAR) | Star (µF per branch) | Delta (µF per branch) | Power factor | Source current (A) |
|---|---|---|---|---|
| 5 | 99.5 | 33.2 | 0.876 lag | 41.2 |
| 10 | 198.9 | 66.3 | 0.944 lag | 38.2 |
| 15 | 298.4 | 99.5 | 0.989 lag | 36.5 |
| 20 | 397.9 | 132.6 | 0.999 lead | 36.1 |
| 25 | 497.4 | 165.8 | 0.970 lead | 37.2 |
| 30 | 596.8 | 198.9 | 0.912 lead | 39.6 |
| 35 | 696.3 | 232.1 | 0.838 lead | 43.0 |
| 40 | 795.8 | 265.3 | 0.762 lead | 47.4 |

Below 18.75 kVAR the load is under-compensated, and above it the load is over-compensated. Of these ratings, 20 kVAR gives the power factor closest to unity. A larger bank is not always better.

## 7. Switching transient

An uncharged capacitor behaves almost like a short circuit at the instant of closing. Source inductance and bank capacitance then form a damped oscillating circuit [3], [4]. Ignoring the load:

<p align="center">f<sub>0</sub> ≈ 1 / (2π · √(L<sub>s</sub> · C<sub>Y</sub>)) ≈ 319 Hz</p>

<p align="center">α = R<sub>s</sub> / (2 · L<sub>s</sub>) = 100 s<sup>−1</sup></p>

Here C<sub>Y</sub> is the star-equivalent capacitance per phase (C<sub>Y</sub> = 3C<sub>Δ</sub>).

<p align="center"><img src="images/basic-capacitor.svg" alt="Basic capacitor circuit" width="520" style="max-width:100%;height:auto;"></p>

<p align="center"><img src="images/equivalent-rlc-transient.svg" alt="Equivalent RLC circuit" width="520" style="max-width:100%;height:auto;"></p>

<p align="center"><img src="images/switching-transient-concept.svg" alt="Calculated switching transient" width="640" style="max-width:100%;height:auto;"></p>

### Comparison with published values

| Quantity | This model (calculated) | Published for utility capacitor switching |
|---|---|---|
| Oscillation frequency | about 319 Hz | mainly 300–900 Hz [3] |
| Peak voltage | about 1.8 per unit | 1.0–2.0 per unit, typically 1.3–1.4 [3] |

The published values come from utility distribution systems, not a 400 V bench, so use them only as a guide. The model here has no load and closes at the voltage peak, which is a severe case. Resistance, load and closing angle change the result [3], [11]. **Report only values read from the simulator.**

## 8. Harmonic resonance

The bank and the source inductance have a natural resonance. Its harmonic order is approximately [5], [6]:

<p align="center">h<sub>0</sub> ≈ √(S<sub>sc</sub> / Q<sub>C</sub>) = √(1019 / 25) ≈ 6.4</p>

This corresponds to about 319 Hz, between the 5th and 7th harmonics. The experiment assumes a sinusoidal supply. In a real installation with harmonic-producing loads, check for resonance; series (detuning) reactors are a common remedy [5].

## 9. Practical effects and mitigation

- Capacitor switching on a utility system can be magnified at low-voltage capacitors on the customer side. The bank size, short-circuit capacity, transformer size and load all affect this [7].
- The transients can cause nuisance tripping of adjustable-speed drives [8].
- Distribution capacitor banks raise both switching-transient and harmonic concerns [9].
- Transients can be reduced by pre-insertion resistors [3] or by synchronous (phase-controlled) closing. Field tests on 10 kV banks found lower inrush current and overvoltage with phase-controlled breakers [10].
- In real installations, capacitors need a discharge device. IEC 60831 units must discharge to 75 V or less within 3 minutes [5], [13].
- General guidance on applying shunt capacitors at higher voltages is given in IEEE 1036 [12].

## 10. Assumptions and limits

Balanced sinusoidal supply and ideal capacitors are assumed. Source-impedance voltage drop and voltage rise are ignored in the reference values, so simulator readings may differ slightly.


