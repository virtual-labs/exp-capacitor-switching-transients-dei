# Theory: Three-Phase Capacitor Switching Transients


A shunt capacitor bank is connected in parallel with an R–L load at the supply bus. It supplies leading reactive power locally, reducing the reactive component of source current. Closing the bank also connects capacitors whose initial voltages may differ from the instantaneous bus voltages; source resistance and inductance limit and shape the resulting charging transient.
# Theory

## 1. Three-phase power

For a balanced system with RMS quantities:

$$P=\sqrt{3}\,V_{LL}I_L\cos\phi,\quad Q=\sqrt{3}\,V_{LL}I_L\sin\phi,\quad S=\sqrt{P^2+Q^2}$$

$$\text{PF}=\frac{P}{S},\qquad I_L=\frac{S}{\sqrt{3}\,V_{LL}}$$

P (kW) does useful work. Q (kVAR) is exchanged with magnetic and electric fields. Inductive Q is taken as positive (lagging) and capacitive Q as negative (leading).

## 2. Compensation

A shunt capacitor bank of rating Q<sub>C</sub> changes the reactive power drawn from the source to

$$Q_{net}=Q_L-Q_C,\qquad S=\sqrt{P^2+Q_{net}^2}$$

![Power triangle](images/power-triangle.svg)

P does not change. The source current falls only if |Q<sub>net</sub>| is smaller than the original Q<sub>L</sub>.

## 3. Capacitor sizing

With ω = 2πf:

| Quantity | Star | Delta |
|---|---|---|
| Voltage across each branch | V<sub>LL</sub>/√3 = 230.9 V | V<sub>LL</sub> = 400 V |
| Capacitance per branch | Q<sub>C</sub>/(ωV<sub>LL</sub>²) = 497.4 µF | Q<sub>C</sub>/(3ωV<sub>LL</sub>²) = 165.8 µF |
| Branch current | 36.1 A | 20.8 A |
| Line current | 36.1 A | 36.1 A |

For the same kVAR, a delta bank needs one third of the capacitance per branch, but each capacitor must withstand the full line voltage.

![Bank connections](images/bank-connections.svg)

## 4. Effect of load variation (fixed 25 kVAR bank, calculated)

| Load | Q<sub>net</sub> | PF without → with bank | Source current without → with bank |
|---|---|---|---|
| 10 kW / 7.5 kVAR | −17.5 kVAR | 0.80 lag → 0.50 lead | 18.0 A → 29.1 A |
| 25 kW / 18.75 kVAR | −6.25 kVAR | 0.80 lag → 0.97 lead | 45.1 A → 37.2 A |
| 40 kW / 30 kVAR | +5 kVAR | 0.80 lag → 0.99 lag | 72.2 A → 58.2 A |

At light load the fixed bank makes the current **higher** than without it. This is why practical installations switch capacitors in steps (automatic power factor correction).

## 5. Switching transient

An uncharged capacitor behaves almost like a short circuit at the instant of closing. The source inductance and the capacitance then form a damped oscillating circuit. Ignoring the load:

$$f_0\approx\frac{1}{2\pi\sqrt{L_sC_{Y}}}\approx 319\ \text{Hz},\qquad \alpha=\frac{R_s}{2L_s}=100\ \text{s}^{-1}\ (\tau=10\ \text{ms})$$

Here C<sub>Y</sub> is the star-equivalent capacitance per phase (C<sub>Y</sub> = 3C<sub>Δ</sub>).

A rough single-phase upper estimate of the inrush peak, for an uncharged capacitor closed at the voltage peak with no damping, is

$$\hat I\approx\frac{\hat V_{ph}}{\sqrt{L_s/C_Y}}=\frac{326.6}{1.00}\approx 326\ \text{A}$$

This compares with a steady-state capacitor current peak of about 51 A. The capacitor voltage can approach twice the source peak. Resistance, load and the actual closing angle reduce these values. **Report transient values only from the simulator output.**

The peak depends on:
- the instantaneous source voltage at closing (different for each phase),
- the residual voltage on the capacitor,
- source resistance and inductance, and the bank size.

## 6. What differs between the four connections

In an ideal balanced system with all three poles closing together, the three phase voltages sum to zero. C1, C2 and C3 then behave the same, and C4 gives the same line quantities. Differences appear with unbalance, pole-by-pole closing, a faulty capacitor or unequal residual charge:

- **C1 / C2:** unbalanced and zero-sequence currents have a path through earth or neutral.
- **C3:** no such path; the star point voltage can shift.
- **C4:** triplen-harmonic currents can circulate inside the delta, and each branch is exposed to line voltage.

## 7. Assumptions and limits

Balanced sinusoidal supply, ideal capacitors and no harmonics are assumed. The source-impedance voltage drop and the voltage rise from the bank (about 3 % for 25 kVAR) are ignored in the reference values, so simulator readings may differ slightly.



