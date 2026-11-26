nner on top: $F_A = F_{A0}(1-X)$.

- Highlight that the CSTR has no differential form and the PFR has no algebraic form.
- **Conversion vs space time, CSTR vs PFR (first order)** · curve sketch / plot [Lecture 3.pdf, slide 7; Lecture 5.pdf, slides 19, 23]
  - x-axis: $\tau$ (s), 0–500. y-axis: $X$ (–), 0–1.
  - Two curves: PFR $X = 1 - e^{-k\tau}$ (higher) and CSTR $X = k\tau/(1+k\tau)$ (lower). Both start at 0 and approach 1.
  - Mark the two lab points from Lecture 5: CSTR at $\tau = 303$ s, $X = 0.75$; PFR at $\tau = 94$ s, $X = 0.61$.
  - Slide 7 of Lecture 3 asks which of three small sketches shows conversion vs space time in a CSTR: (1) X vs $t$, (2) a step, (3) a smooth rise vs $\tau$. The CSTR expression above is a smooth monotonic rise in $\tau$, i.e. sketch 3.
- **Design vs operation problem** · flowchart [Lecture 3.pdf, slide 13]
  - Two boxes side by side. "Design: X given → find V (or τ)" and "Operation: V given → find X (or τ for a target X)".
  - Under each, the same pair of equations: PFR $\tau = C_{A0}\int_0^X dX/(-r_A)$ and CSTR $\tau = C_{A0}X/(-r_A)$. Arrows show which quantity is known and which is solved for.
- **Space time vs space velocity** · process diagram [Lecture 2.pdf, slide 10]
  - A reactor box of volume $V$ with an inlet stream $v_0$. Annotate "$\tau = V/v_0$: time to push one reactor volume through" and "$SV = v_0/V = 1/\tau$".
  - Small note: "SV usually quoted at STP; LHSV for liquid feed, GHSV for gas feed".
- **Interactive plot**: $X(\tau)$ for a first-order liquid-phase reaction in a CSTR ($X = k\tau/(1+k\tau)$) and a PFR ($X = 1-e^{-k\tau}$) on the same axes. Slider: $k$ from 0.001 to 0.05 s⁻¹, default $k = 0.01$ s⁻¹ (from $k = k'C_{B0} = 1.95\times10^{-4}\cdot 51.2$). Second slider: $\tau$ from 0 to 500 s, showing a vertical line and both $X$ values; defaults are $\tau = 303$ s (CSTR lab) and 94 s (PFR lab). [Lecture 5.pdf, slides 16–19, 22–23]

## Equations

### Conversion and flows

$$X = \frac{\text{moles A reacted}}{\text{moles A fed}}, \qquad N_A = N_{A0}(1-X), \qquad F_A = F_{A0}(1-X)$$
| Symbol | Meaning | Unit |
|---|---|---|
| $X$ | conversion of limiting reactant A | – |
| $N_{A0}$, $N_A$ | moles of A initially / at time $t$ | mol |
| $F_{A0}$, $F_A$ | molar flow of A in / at position or exit | mol/s |
A must be the limiting reactant. [Lecture 2.pdf, slides 6–7; Lecture 3.pdf, slide 10]

### Batch

$$N_{A0}\frac{dX}{dt} = -r_AV \qquad t = N_{A0}\int_0^X \frac{dX}{-r_AV}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $t$ | reaction time | s |
| $V$ | reactor volume | dm³ |
| $-r_A$ | rate of disappearance of A | mol/(dm³·s) |
[Lecture 3.pdf, slide 10; Lecture 2.pdf, slide 8]

### CSTR

$$V = \frac{F_{A0}X}{-r_A}\bigg|_{\text{exit}}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $V$ | CSTR volume | dm³ |
| $X$ | exit conversion | – |
Rate evaluated at the exit conversion (perfect mixing). [Lecture 3.pdf, slide 10]

### PFR

$$F_{A0}\frac{dX}{dV} = -r_A \qquad V = F_{A0}\int_0^X\frac{dX}{-r_A}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $V$ | reactor volume | dm³ |
[Lecture 3.pdf, slide 10]

### PBR

$$F_{A0}\frac{dX}{dW} = -r_A' \qquad W = F_{A0}\int_0^X\frac{dX}{-r_A'}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $W$ | catalyst weight | kg cat |
| $-r_A'$ | rate per mass catalyst | mol/(kg$_\text{cat}$·s) |
[Lecture 3.pdf, slide 10]

### Space time and space velocity

$$\tau = \frac{V}{v_0} \qquad SV = \frac{\varphi_v}{V} = \frac{1}{\tau}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $\tau$ | space time | s |
| $v_0$ (also $\varphi_v$, $\Phi_V$) | entering volumetric flow rate | dm³/s |
| $SV$ | space velocity | s⁻¹ |
$\tau$ is based on entrance conditions; SV is normally reported at STP. [Lecture 2.pdf, slide 10]

### Design equations in terms of $\tau$ (constant density)

$$\text{Batch: } -r_A = C_{A0}\frac{dX}{dt} \qquad \text{CSTR: } -r_A = \frac{C_{A0}X}{\tau} \qquad \text{PFR: } -r_A = C_{A0}\frac{dX}{d\tau}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $C_{A0}$ | inlet (initial) concentration of A | mol/dm³ |
Uses $F_A = C_A\Phi_V$ and $C_A = C_{A0}(1-X)$, i.e. constant volumetric flow. [Lecture 3.pdf, slides 11, 13]
In concentration form (constant density): CSTR $-r_A = (C_{A0}-C_A)/\tau$; PFR $dC_A/d\tau = r_A$; batch $dC_A/dt = r_A$. [Lecture 2.pdf, slide 11]

### First-order, constant density: closed forms

$$\text{CSTR: } X = \frac{k\tau}{1+k\tau} \qquad \text{PFR (and batch with } t\text{): } \ln\frac{1}{1-X} = k\tau,\; X = 1-e^{-k\tau}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $k$ | first-order rate constant | s⁻¹ |
[Lecture 5.pdf, slides 11–12, 19, 23]

### Second-order, constant density: closed forms

$$\text{CSTR: } X = \frac{1+2\tau kC_{A0} - \sqrt{1+4\tau kC_{A0}}}{2\tau kC_{A0}} \qquad \text{Batch: } X = \frac{tk_2C_{A0}}{1+tk_2C_{A0}}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $k$, $k_2$ | second-order rate constant | dm³/(mol·s) |
For $-r_A = kC_A^2$. [Lecture 5.pdf, slides 11–12]

## Worked example

**H2022 problem 1a–b: CSTR and PFR volume for 70 % conversion (liquid, B in excess)** [2022H Exam.pdf, pp. 2–3; 2022H Exam solution.pdf, pp. 1–2]
Given: $A + B \to 2C + D$, liquid, isothermal at 373 K, no pressure drop; $\varphi = 3$ m³/s; $C_{A0} = 1$ mol/m³; $C_{B0} = 15$ mol/m³; $k = 10\cdot10^{11}\exp(-100000/RT)$ m³/(mol·s); $X = 0.7$.

1. Liquid phase, so $\varepsilon = 0$; isothermal, so $T_0/T = 1$; no pressure drop, so $P/P_0 = 1$.
2. Stoichiometry: $C_A = C_{A0}(1-X)$, $C_B = C_{A0}(\theta_B - X)$ with $\theta_B = C_{B0}/C_{A0} = 15$.
3. Rate: $-r_A = kC_AC_B = kC_{A0}^2(1-X)(\theta_B - X)$. Because $\theta_B = 15 \gg X$, use $\theta_B - X \approx \theta_B$: $-r_A \approx kC_{A0}^2(1-X)\theta_B$.
4. Rate constant at 373 K: $k = 10^{12}\exp\!\big(-100000/(8.314\cdot 373)\big) \approx 0.0099 \approx 0.01$ m³/(mol·s).
5. **CSTR (1a)**: $V = \dfrac{F_{A0}X}{-r_A} = \dfrac{\varphi C_{A0}X}{kC_{A0}^2(1-X)\theta_B} = \dfrac{\varphi X}{kC_{A0}(1-X)\theta_B}$.
6. Insert values: $V = \dfrac{3\cdot 0.7}{0.0099\cdot 1\cdot 0.3\cdot 15} \approx 47.1$ m³. (The solution prints 0.01 in the denominator and 47.1 as the result, which corresponds to $k = 0.0099$.)
7. **PFR (1b)**: $F_{A0}\,dX/dV = -r_A$, so $dV = \dfrac{\varphi C_{A0}\,dX}{kC_{A0}^2\theta_B(1-X)}$.
8. Integrate from 0 to $X$: $V = \dfrac{\varphi}{kC_{A0}\theta_B}\ln\dfrac{1}{1-X}$.
9. Insert values: $V = \dfrac{3}{0.0099\cdot 1\cdot 15}\ln\dfrac{1}{0.3} \approx 24.3$ m³.
10. Check: the PFR needs about half the CSTR volume, as expected for a positive-order reaction.

## Faded example

**Lecture 5 lab CSTR: operation problem, find X** [Lecture 5.pdf, slides 16–19]
olume change, giving $k = 0.15$ s⁻¹. H2023 is gas-phase $A \to 2B$ with $\varepsilon = 1$, giving $k = 0.24$ s⁻¹. Always check phase and stoichiometry before reusing a formula. [2018H Solution DEC.pdf, p. 1; 2023H Exam solution.pdf, p. 1]

- **Excess-reactant shortcut**: $C_B \approx C_{B0}$ is only valid when $\Theta_B \gg X$. It holds for $\Theta_B = 15$ or 51.2; state the assumption when you use it. [Lecture 5.pdf, slide 18; 2022H Exam solution.pdf, p. 1]
- **Wrong basis for X**: X is defined per mole of the limiting reactant, after dividing the reaction by its coefficient. [Lecture 2.pdf, slide 6]
- **CSTR rate at the inlet**: the CSTR runs at the exit conversion; using $-r_A$ at $X = 0$ gives a far too small volume. [Lecture 3.pdf, slide 10; 2023H Exam solution.pdf, p. 3, 1c]
- **Concentration-form equations need constant density**: $-r_A = (C_{A0}-C_A)/\tau$ and $dC_A/d\tau = r_A$ assume $v = v_0$. [Lecture 2.pdf, slide 11; Lecture 3.pdf, slide 11]
- **Typos in the materials**: Lecture 5, slide 16 prints the rate constant as "95x10⁻⁴"; the value used is $1.95\times10^{-4}$ dm³/(mol·s) [Lecture 5.pdf, slides 14, 16]. The H2018 solution writes "200 L" in the formula for X after the 50 L CSTR, but the number ($X = 0.27$) uses 50 L. [2018H Solution DEC.pdf, p. 1]

## Past exam tasks

- H2016 P1.2: CSTR volume to reach 80 % of the equilibrium conversion (reversible liquid). [2016H Eksamen.pdf, p. 3]
- H2017 P1: CSTR and PFR volume for 85 % conversion, gas-phase $A \to B + C$ (needs ε, see page 06). [2017H Exam DEC.pdf, p. 4]
- H2018 P1.1 / H2023 P1a: rate constant from a recycle reactor operating as a CSTR at 60 % conversion. [2018H Exam problem DEC.pdf, p. 5; 2023H Exam.pdf, p. 5]
- H2020 P1a: catalyst mass in an isothermal PBR for 50 % conversion. [2020H Exam_EngBokmålNynorsk.pdf, p. 1]
- H2022 1a–c: CSTR and PFR volume for 70 % conversion (liquid), then CSTR in the gas phase. [2022H Exam.pdf, pp. 2–3]
- H2023 P1c–d: why CSTR+PFR is smaller than one CSTR, and which single reactor minimises volume at 60 % (PFR, about 102 L). [2023H Exam.pdf, p. 5; 2023H Exam solution.pdf, p. 3]
- H2024 1(d): CSTR volume at a given conversion (non-isothermal, see page 23). [2024H Exam.pdf, p. 8]
- H2025 P1.2–3: CSTR and PFR volume for $X = 0.60$ (gas phase, see page 06). [2025H Exam.pdf, p. 1]

## Test yourself

**Q:** A first-order reaction runs in a CSTR with $k\tau = 3$. What is $X$? And in a PFR with the same $k\tau$?
**A:** CSTR: $X = 3/4 = 0.75$. PFR: $X = 1 - e^{-3} \approx 0.95$. [Lecture 5.pdf, slides 12, 23]

**Q:** H2018 P1: a recycle reactor that behaves as a CSTR gives 60 % conversion with $V = 200$ L and $v_0 = 20$ L/s, first order, no volume change. Find $k$.
**A:** $k = \dfrac{v_0X}{V(1-X)} = \dfrac{20\cdot 0.6}{200\cdot 0.4} = 0.15$ s⁻¹. [2018H Solution DEC.pdf, p. 1]

**Q:** Why is the volume of a CSTR+PFR in series smaller than one CSTR for the same conversion (positive-order reaction)?
**A:** The CSTR operates at its exit concentration, the lowest in the system. In the PFR the concentration falls gradually from inlet to exit, so most of it runs at higher concentration and therefore higher rate. [2023H Exam solution.pdf, p. 3, 1c]

**Q:** A gas feed of 2 m³/s at STP enters a 0.5 m³ reactor. What is the space velocity, and what is τ at those conditions?
**A:** $SV = 2/0.5 = 4$ s⁻¹ and $\tau = 1/SV = 0.25$ s. [Lecture 2.pdf, slide 10]

**Q:** Is "given the reactor volume, find the outlet conversion" a design problem or an operation problem?
**A:** An operation problem. Design means the conversion is given and you find the volume. [Lecture 3.pdf, slide 13]

## Sources

- [Lecture 2.pdf, slides 6–11, 13]
- [Lecture 3.pdf, slides 7–8, 10–11, 13]
- [Lecture 5.pdf, slides 11–19, 22–23]
- [2022H Exam.pdf, pp. 2–3 (1a–c)]
- [2022H Exam solution.pdf, pp. 1–2]
- [2018H Exam problem DEC.pdf, p. 5 (P1)]
- [2018H Solution DEC.pdf, p. 1]
- [2023H Exam.pdf, p. 5 (P1)]
- [2023H Exam solution.pdf, pp. 1–3]
- [2016H Eksamen.pdf, p. 3]; [2017H Exam DEC.pdf, p. 4]; [2020H Exam_EngBokmålNynorsk.pdf, p. 1]; [2024H Exam.pdf, p. 8]; [2025H Exam.pdf, p. 1]Given: $A + B \to 2C$ (acetic anhydride + water), elementary; $C_{A0} = 1$ M; $C_{B0} = 51.2$ M; $k' = 1.95\times10^{-4}$ dm³/(mol·s); $\varphi_{v0} = 3.3\times10^{-3}$ dm³/s; $V = 1$ dm³.

1. Mole balance: $V = F_{A0}X/(-r_A)$. [slide 17]
2. Rate law: $-r_A = k'C_AC_B$. [slide 17]
3. **(try)** Write $C_A$ and $C_B$ in terms of $X$, and simplify $C_B$.
   → $C_A = C_{A0}(1-X)$; $C_B = C_{A0}(\Theta_B - X)$ with $\Theta_B = 51.2$, so $C_B \approx C_{B0}$. [slide 18]
4. **(try)** Combine into a pseudo-first-order rate and give $k$.
   → $-r_A = k'C_{B0}C_{A0}(1-X) = kC_{A0}(1-X)$; $k = 1.95\times10^{-4}\cdot 51.2 \approx 0.01$ s⁻¹. [slide 19]
5. **(try)** Rearrange the CSTR equation to $X(\tau)$ and compute $\tau$.
   → $\tau = V/\varphi_{v0} = X/[(1-X)k]$, so $X = \tau k/(1+\tau k)$; $\tau = 1/0.0033 \approx 303$ s and $\tau k = 3.03$. [slide 19]
6. Result: $X = 3.03/4.03 = 0.75$. [slide 19]
7. Same reaction in the lab PFR with $V = 0.311$ dm³: $\tau = 94$ s, $\ln\frac{1}{1-X} = k\tau$, so $X = 1 - e^{-0.94} = 0.61$. [Lecture 5.pdf, slides 22–23]

## Exam traps

- **τ uses the entering volumetric flow $v_0$**: it is defined at entrance conditions. For gas reactions with mole change, $v \ne v_0$ inside the reactor. [Lecture 2.pdf, slide 10] (See 06-gas-phase-volume-change-equilibrium.)
- **Same numbers, different phase**: H2018 P1 and H2023 P1 give identical data (recycle reactor ≈ CSTR, $C_{A0} = 4$ mol/L, $V = 200$ L, $v_0 = 20$ L/s, $X = 0.6$). H2018 is $A\to B$ with no v---
  slug: 02-design-equations-conversion
  title: Design equations in terms of conversion, space time and space velocity
  topic: reactor-fundamentals
  exam_weight: high
  exam_weight_note: "reactor or catalyst sizing in terms of X on 8 of 8 exams, almost always problem 1"
  builds_on: [01-mole-balances-ideal-reactors]
  used_in: [03-levenspiel-reactors-in-series, 06-gas-phase-volume-change-equilibrium, 07-isothermal-design-algorithm, 08-pbr-pressure-drop, 23-cstr-energy-balance]
  sources: ["Lecture 2.pdf", "Lecture 3.pdf", "Lecture 5.pdf", "2022H Exam.pdf", "2022H Exam solution.pdf", "2018H Exam problem DEC.pdf", "2018H Solution DEC.pdf", "2023H Exam.pdf", "2023H Exam solution.pdf"]

---

## Pretest

**Q:** How is conversion $X$ defined?
**A:** $X = \dfrac{\text{moles A reacted}}{\text{moles A fed}}$, with the limiting reactant A as the basis. [Lecture 2.pdf, slide 6]

**Q:** What is the space time $\tau$, in words?
**A:** The time needed to process one reactor volume of fluid at entrance conditions: $\tau = V/v_0$. [Lecture 2.pdf, slide 10]

**Q:** For the same first-order reaction and the same conversion, which needs the larger volume, a CSTR or a PFR?
**A:** The CSTR. It operates at the exit concentration, so its rate is lowest everywhere, while most of a PFR runs at higher concentration and higher rate. [2023H Exam solution.pdf, p. 3, 1c; Lecture 2.pdf, slide 13]

## Mental model

Conversion is a single number that tracks how far the reaction has gone, so you can write every mole balance with one unknown instead of one per species. [Lecture 2.pdf, slides 6–8] Replace $N_A = N_{A0}(1-X)$ or $F_A = F_{A0}(1-X)$ in the balances from page 01 and you get one design equation per reactor. For a CSTR it is algebraic (the rate at exit conversion); for a PFR, PBR or batch it is an integral over $X$. [Lecture 3.pdf, slide 10] Dividing by the volumetric flow turns volume into space time, $\tau = V/v_0$. The design equations then link $X$ and $\tau$ directly, so one $k\tau$ value fixes the conversion for a given rate law. [Lecture 3.pdf, slides 11, 13] Problems come in two flavours: _design_ (given $X$, find $V$) and _operation_ (given $V$, find $X$ or the residence time). [Lecture 3.pdf, slide 13]

## Concepts and definitions

- **Basis of calculation**: for $aA + bB \to cC + dD$, divide through by $a$ and use the limiting reactant A as basis: $A + \frac{b}{a}B \to \frac{c}{a}C + \frac{d}{a}D$. [Lecture 2.pdf, slide 6]
- **Conversion $X$**: moles of A reacted per mole of A fed. [Lecture 2.pdf, slide 6]
- **Batch in terms of X**: $N_A = N_{A0} - N_{A0}X$. [Lecture 2.pdf, slide 7]
- **Flow in terms of X**: $F_A = F_{A0} - F_{A0}X = F_{A0}(1-X)$. [Lecture 3.pdf, slide 10]
- **Space time $\tau$**: time to process one reactor volume of fluid at entrance conditions, $\tau = V/v_0$. [Lecture 2.pdf, slide 10]
- **Space velocity SV**: volumetric flow per reactor volume, $SV = \varphi_v/V = 1/\tau$ (s⁻¹). It is normally given at standard conditions (STP). [Lecture 2.pdf, slide 10]
- **LHSV / GHSV**: liquid hourly space velocity, $v_\text{liquid}/V$; gas hourly space velocity, $v_\text{gas}/V$. [Lecture 2.pdf, slide 10]
- **Design problem**: design a reactor to achieve a certain conversion. [Lecture 3.pdf, slide 13]
- **Operation problem**: in an existing reactor, find the conversion, or the residence time needed for a certain conversion. [Lecture 3.pdf, slide 13]
- **Excess reactant**: when $\Theta_B = C_{B0}/C_{A0} \gg X$, $C_B = C_{A0}(\Theta_B - X) \approx C_{B0}$, and a second-order rate becomes pseudo-first order. [Lecture 5.pdf, slides 18–19; 2022H Exam solution.pdf, p. 1]
- **Algorithm (preview)**: mole balance → rate law → stoichiometry → combine → evaluate. [Lecture 5.pdf, slide 15] (Full treatment on 07-isothermal-design-algorithm.)

## Visuals

- **Design equations in terms of conversion** · table-as-picture [Lecture 3.pdf, slide 10; Lecture 2.pdf, slide 8]
  - Rows Batch, CSTR, PFR, PBR; columns Differential, Algebraic, Integral, plus a small sketch of the curve in the last column (X rising with $t$, $V$ or $W$).
  - Ba
