---
slug: 07-isothermal-design-algorithm
title: The isothermal reactor design algorithm
topic: isothermal-design
exam_weight: high
exam_weight_note: "an isothermal sizing task built with this algorithm on 6 of 8 exams, usually problem 1 (H2016, H2017, H2018, H2022, H2023, H2025)"
builds_on: [02-design-equations-conversion, 04-rate-laws-arrhenius, 05-stoichiometry-tables, 06-gas-phase-volume-change-equilibrium, 01-mole-balances-ideal-reactors, 03-levenspiel-reactors-in-series]
used_in: [08-pbr-pressure-drop, 09-semibatch-reactors, 14-multiple-reactions-net-rates, 23-cstr-energy-balance, 10-lab-reactors-data-analysis, 13-selectivity-parallel-series]
sources: ["Lecture 5.pdf", "Lecture 6.pdf", "Lecture 10.pdf", "TKP4110 Exercise 2 2026-1.pdf", "2016H Eksamen.pdf", "2022H Exam.pdf", "2023H Exam.pdf", "2023H Exam solution.pdf"]
---

## Pretest
**Q:** Name the five steps of the isothermal design algorithm, in order.
**A:** Mole balance (design equation), rate law, stoichiometry, combine, evaluate. [Lecture 5.pdf, slide 15]

**Q:** Name the four ways the lecture lists for the "evaluate" step.
**A:** Graphically (Levenspiel plots), numerically (quadrature formulas), analytically (integral tables), and with software (Polymath). [Lecture 5.pdf, slide 15]

**Q:** For a first-order liquid reaction in a batch reactor, what is $t$ for conversion $X$?
**A:** $t = \dfrac{1}{k}\ln\dfrac{1}{1-X}$. [Lecture 5.pdf, slide 11]

## Mental model
Every isothermal reactor problem is solved the same way, whichever reactor or reaction it involves. First pick the design equation for the reactor type, which tells you *where* the rate enters. Then write the rate law, which tells you *what* the rate depends on. Then express those concentrations in conversion with the stoichiometric table, liquid or gas. [Lecture 5.pdf, slides 9, 15] Substitute everything into the design equation so it contains only $X$ and $V$ (or $t$, $W$). Then evaluate it: by hand if an integral table covers it, with a Levenspiel plot or quadrature if you only have data, or numerically if it is a coupled system. [Lecture 5.pdf, slide 15] The decision points are batch vs flow, liquid vs gas, $-r_A$ given as $f(X)$ or not, and whether there is pressure drop. They are all on one flowchart, and the same skeleton carries over to pressure drop, semibatch and multiple reactions. [Lecture 5.pdf, slide 9; Lecture 10.pdf, slides 17–23]

## Concepts and definitions
- **Algorithm for isothermal reactor design**: 1. mole balance and design equation; 2. rate law; 3. stoichiometry; 4. combine; 5. evaluate (A graphically, B numerically, C analytically, D software). [Lecture 5.pdf, slide 15]
- **Is $-r_A = f(X)$ given?** If yes (e.g. from data), go straight to evaluating the design equation with a Levenspiel plot or numerically. If not, build $-r_A(X)$ from the rate law and stoichiometry. [Lecture 5.pdf, slide 9]
- **Gas with $P = P_0$**: isothermal and no pressure drop, so $C_A = C_{A0}(1-X)/(1+\varepsilon X)$. With pressure drop, add $dy/dW$ and solve the coupled ODEs numerically (see 08-pbr-pressure-drop). [Lecture 5.pdf, slide 9]
- **Semibatch reactors**: $V = V_0 + v_0t$ (see 09-semibatch-reactors). [Lecture 5.pdf, slide 9]
- **Multiple reactions**: the same steps, written in molar flows $F_j$ for every species with net rates (see 14-multiple-reactions-net-rates). [Lecture 10.pdf, slides 17–23]
- **Integral tables on the exam**: older exams print a list of "useful integrals" (e.g. $\int_0^x \frac{1+\varepsilon x}{1-x}dx = (1+\varepsilon)\ln\frac{1}{1-x} - \varepsilon x$); H2022 has a "Potentially useful integrals" page. [2016H Eksamen.pdf, p. 6; 2022H Exam.pdf, p. 2]

## Visuals
- **Isothermal design flowchart** · flowchart [Lecture 5.pdf, slide 9]
  - START → box 1 "General mole balance $F_{A0} - F_A + \int r_A\,dV = dN_A/dt$" (Chapter 1).
  - → box 2 "Apply to specific reactors": Batch $N_{A0}\frac{dX}{dt} = -r_AV$; CSTR $V = \frac{F_{A0}X}{-r_A}$; Plug flow $F_{A0}\frac{dX}{dV} = -r_A$; Packed bed $F_{A0}\frac{dX}{dW} = -r_A'$ (Chapter 2).
  - → diamond 3 "Is $-r_A = f(X)$ given?". Yes → box 9 "Evaluate the algebraic (CSTR) or integral (tubular, batch) equations numerically or analytically to determine V, processing time, or conversion" → END.
  - No → box 4 "Rate law in concentrations, e.g. $-r_A = k(C_AC_B - C_C/K_e)$" (Chapter 3) → box 5 "Stoichiometry": liquid or constant-V batch $C_A = C_{A0}(1-X)$, $C_B = C_{A0}(\Theta_B - \frac{b}{a}X)$; gas $C_A = C_{A0}\frac{(1-X)}{(1+\varepsilon X)}\frac{P}{P_0}$ (Chapter 4).
  - Gas branch: "$P = P_0$?" Yes → box 6 "Combine steps 4 and 5 to obtain $-r_A = f(X)$" → box 9. No → box 7 "Gas-phase reactions with pressure drop: $\frac{dy}{dW} = -\frac{\alpha}{2y}(1+\varepsilon X)$, $y = P/P_0$" → box 8 "Combine mole balance, rate law, stoichiometry, transport law and pressure-drop term into an ODE solver" → END.
  - Small side note: "Semibatch: $V = V_0 + v_0t$" (Chapter 5).
  - Colour boxes by chapter; highlight the path used in this page's worked example.
- **Closed-form results for the ideal reactors** · table-as-picture [Lecture 5.pdf, slides 11–13]
  - Rows: Batch (liquid), CSTR (liquid), PFR (gas). Columns: First order, Second order.
  - Batch: $t = \frac1k\ln\frac1{1-X}$, $X = 1 - e^{-kt}$ | $t = \frac{X}{k_2C_{A0}(1-X)}$, $X = \frac{tk_2C_{A0}}{1+tk_2C_{A0}}$.
  - CSTR: $X = \frac{k\tau}{1+k\tau}$ | $X = \frac{1+2\tau kC_{A0} - \sqrt{1+4\tau kC_{A0}}}{2\tau kC_{A0}}$.
  - PFR (gas): $k\tau = (1+\varepsilon)\ln\frac{1}{1-X} - \varepsilon X$ | $kC_{A0}\tau = 2\varepsilon(1+\varepsilon)\ln(1-X) + \varepsilon^2X + \frac{(1+\varepsilon)^2X}{1-X}$.
  - Under each, a small step list: "1 Mole balance · 2 Rate law · 3 Stoichiometry · 4 Combine · 5 Evaluate".
- **H2023 configurations compared** · process diagram + bar chart [2023H Exam solution.pdf, pp. 1–3]
  - Three flowsheets: single recycle reactor (≈ CSTR) 200 L; 50 L CSTR → PFR 66 L (X: 0 → 0.31 → 0.6), total ≈ 116 L; single PFR ≈ 102 L.
  - Bar chart of total volume (L) for the three, with the PFR the shortest bar.
- **Interactive plot**: H2023 P1 system, first order, gas $A \to 2B$ ($\varepsilon = 1$), $k = 0.24$ s⁻¹, $v_0 = 20$ L/s, target $X = 0.6$. Slider: CSTR volume from 0 to 200 L. Compute the CSTR exit conversion from $X_1(1+X_1) = \frac{kV}{v_0}(1-X_1)$, the PFR volume to reach 0.6 from $V_\text{PFR} = \frac{v_0}{k}\left[2\ln\frac{1-X_1}{1-X} - (X - X_1)\right]$, and plot the stacked total volume vs the CSTR size. Endpoints: 0 L CSTR gives the single PFR (≈ 102 L); 200 L CSTR gives the recycle reactor alone. [2023H Exam solution.pdf, pp. 1–3]

## Equations

### Algorithm, step by step (template)
$$\underbrace{F_{A0}\frac{dX}{dV} = -r_A}_{\text{1 mole balance}}\;\to\;\underbrace{-r_A = kC_A^n}_{\text{2 rate law}}\;\to\;\underbrace{C_A = \frac{C_{A0}(1-X)}{1+\varepsilon X}\frac{T_0}{T}\frac{P}{P_0}}_{\text{3 stoichiometry}}\;\to\;\underbrace{\frac{dX}{dV} = f(X)}_{\text{4 combine}}\;\to\;\underbrace{V = \int_0^X\frac{dX}{f(X)}}_{\text{5 evaluate}}$$
[Lecture 5.pdf, slides 9, 15]

### Batch, liquid (constant volume)
$$\text{1st order: } t = \frac1k\ln\frac{1}{1-X},\;X = 1-e^{-kt}\qquad \text{2nd order: } t = \frac{X}{k_2C_{A0}(1-X)},\;X = \frac{tk_2C_{A0}}{1+tk_2C_{A0}}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $k$ | first-order rate constant | s⁻¹ |
| $k_2$ | second-order rate constant | dm³/(mol·s) |
| $t$ | reaction time | s |
From $-r_A = \frac{N_{A0}}{V}\frac{dX}{dt}$ with $C_A = C_{A0}(1-X)$. [Lecture 5.pdf, slide 11] The same second-order result holds for a gas in a constant-volume batch. [Lecture 6.pdf, slides 10–12]

### CSTR, liquid
$$\tau = \frac{V}{\phi_{v0}} = \frac{X}{k(1-X)},\;X = \frac{k\tau}{1+k\tau}\qquad \tau = \frac{X}{kC_{A0}(1-X)^2},\;X = \frac{1+2\tau kC_{A0} - \sqrt{1+4\tau kC_{A0}}}{2\tau kC_{A0}}$$
[Lecture 5.pdf, slide 12]

### PFR, gas, isothermal, no $\Delta P$
$$\text{1st order: } k\tau = (1+\varepsilon)\ln\frac{1}{1-X} - \varepsilon X\qquad \text{2nd order: } kC_{A0}\tau = 2\varepsilon(1+\varepsilon)\ln(1-X) + \varepsilon^2X + \frac{(1+\varepsilon)^2X}{1-X}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $\tau$ | $V/\phi_{v0}$ | s |
| $\varepsilon$ | $y_{A0}\delta$; set to 0 for liquids | – |
[Lecture 5.pdf, slide 13]

### CSTR, gas, first order
$$X(1+\varepsilon X) = k\tau(1-X)\;\Rightarrow\;\varepsilon X^2 + X(1 + k\tau) - k\tau = 0$$
Quadratic in $X$; take the root with $0 \le X \le 1$. [2023H Exam solution.pdf, p. 1]

## Worked example
**H2023 P1: recycle reactor → CSTR + PFR → single PFR, gas $A \to 2B$, first order** [2023H Exam.pdf, p. 5; 2023H Exam solution.pdf, pp. 1–3]
Given: $C_{A0} = 4$ mol/L, $V = 200$ L, $v_0 = 20$ L/s, $X = 0.6$ in a recycle reactor that behaves as a CSTR.
1. **Mole balance (CSTR)**: $V = F_{A0}X/(-r_A)$.
2. **Rate law**: $-r_A = kC_A$.
3. **Stoichiometry**: gas, pure A, $\delta = 2 - 1 = 1$, so $\varepsilon = 1$; $C_A = C_{A0}(1-X)/(1+X)$.
4. **Combine and solve for k (a)**: $k = \dfrac{v_0X(1+X)}{V(1-X)} = \dfrac{20\cdot 0.6\cdot 1.6}{200\cdot 0.4} = 0.24$ s⁻¹.
5. **(b) 50 L CSTR first**: $X = \dfrac{kV(1-X)}{v_0(1+X)}$, which rearranges to $X^2 + X\left(1 + \frac{kV}{v_0}\right) - \frac{kV}{v_0} = 0$ with $kV/v_0 = 0.24\cdot 50/20 = 0.6$.
6. Solve $X^2 + 1.6X - 0.6 = 0$; only the + root is physical, giving $X_1 = 0.31$ (≈ 0.314).
7. **Then the PFR from 0.314 to 0.6**: $v_0\dfrac{dX}{dV} = \dfrac{k(1-X)}{1+X}$, so $V = \dfrac{v_0}{k}\displaystyle\int_{0.314}^{0.6}\frac{1+X}{1-X}dX = \dfrac{v_0}{k}\left[2\ln\frac{1}{1-X} - X\right]_{0.314}^{0.6}$.
8. Numbers: $\dfrac{20}{0.24}\left[(2\ln 2.5 - 0.6) - (2\ln\tfrac{1}{0.686} - 0.314)\right] = 66.1$ L. Total ≈ 50 + 66 = 116 L, less than the 200 L recycle reactor.
9. **(c) Why smaller**: the CSTR runs at its exit concentration; most of the PFR runs at higher concentration, so its rate is higher.
10. **(d) Minimum volume at 60 %**: a single PFR, $V = \dfrac{20}{0.24}\left[2\ln\frac{1}{0.4} - 0.6\right] \approx 102$ L.

## Faded example
**Gas $2A \to 2B + C$ in a constant-volume batch reactor, second order** [Lecture 5.pdf, slides 29–30; Lecture 6.pdf, slides 10–12]
Given: $-r_A = kC_A^2$; data from the NOCl example: $k = 0.29$ dm³/(mol·s), $C_{A0} = 0.2$ mol/dm³, $X = 0.9$. [Lecture 5.pdf, slide 25]
1. **Mole balance**: $\dfrac{dX}{dt} = \dfrac{-r_AV_0}{N_{A0}} = \dfrac{-r_A}{C_{A0}}$.
2. **Rate law**: $-r_A = kC_A^2$.
3. **(try)** Stoichiometry: does $(1+\varepsilon X)$ appear here?
   → No: rigid batch, $V = V_0$, so $C_A = C_{A0}(1-X)$.
4. **(try)** Combine.
   → $\dfrac{dX}{dt} = kC_{A0}(1-X)^2$.
5. **(try)** Separate and integrate from 0 to $X$.
   → $\displaystyle\int_0^X\frac{dX}{(1-X)^2} = \frac{X}{1-X} = kC_{A0}t$.
6. **(try)** Evaluate $t$ for $X = 0.9$.
   → $t = \dfrac{0.9/0.1}{0.29\cdot 0.2} = \dfrac{9}{0.058} \approx 155$ s.

## Exam traps
- **Use the right stoichiometry branch**: liquid or rigid batch → no $(1+\varepsilon X)$; gas flow → $(1+\varepsilon X)$; gas with $\Delta P$ → also $P/P_0$. [Lecture 5.pdf, slide 9; Lecture 6.pdf, slides 7–9]
- **Pick the physical root**: CSTR equations with $\varepsilon \neq 0$ or second order give quadratics. Keep the root with $0 \le X \le 1$; H2023 says "only the + solution has physical meaning". [2023H Exam solution.pdf, p. 1]
- **Integration slip on Lecture 5, slide 30**: there $\int dX/(1-X)^2$ is written as $1/(1-X)$; the correct result is $X/(1-X)$. [Lecture 6.pdf, slide 12]
- **τ always uses the inlet flow $v_0$**, even when $v$ changes along a gas reactor. [Lecture 5.pdf, slide 13]
- **Check whether "isothermal" is actually stated**: Exercise 1 calls its reaction adiabatic, and non-isothermal problems need the energy balance (pages 19–25). The algorithm here assumes $T$ is constant. [TKP4110 Exercise 1 2026.pdf, p. 1; Lecture 5.pdf, slide 15]
- **Use the integrals the exam gives you**: H2016 and H2022 print integral tables. Recognise $\int\frac{1+\varepsilon x}{1-x}dx$ and $\int\frac{(1+\varepsilon x)^2}{(1-x)^2}dx$ rather than integrating by hand. [2016H Eksamen.pdf, p. 6; 2022H Exam.pdf, p. 2]

## Past exam tasks
- H2016 P1: reversible liquid CSTR + PFR (pages 03, 05). [2016H Eksamen.pdf, p. 3]
- H2017 P1: gas CSTR and PFR, $\varepsilon = 1$ (page 06). [2017H Exam  DEC.pdf, p. 4]
- H2018 P1 / H2023 P1: recycle reactor → CSTR+PFR (worked example above). [2018H Exam problem DEC.pdf, p. 5; 2023H Exam.pdf, p. 5]
- H2020 P1: isothermal PBR for ethanol steam reforming, with and without $\Delta P$ (page 08). [2020H Exam_EngBokmålNynorsk.pdf, p. 1]
- H2022 P1a–c: liquid CSTR and PFR, then gas CSTR (pages 02, 06). [2022H Exam.pdf, pp. 2–3]
- H2025 P1: gas CSTR and PFR with $\varepsilon = -1/6$ (page 06). [2025H Exam.pdf, p. 1]
- Exercise 2: $2N_2O \to 2N_2 + O_2$, second order, at 875 °C: batch time at constant V and at constant P, then PFR and CSTR volume for 1 mol/min feed. > GAP: no solution for Exercise 2 in the files. [TKP4110 Exercise 2 2026-1.pdf, p. 1]

## Test yourself
**Q:** A second-order liquid reaction in a CSTR has $\tau kC_{A0} = 2$. What is $X$?
**A:** $X = \dfrac{1 + 4 - \sqrt{1+8}}{4} = \dfrac{5 - 3}{4} = 0.5$. [Lecture 5.pdf, slide 12]

**Q:** In which algorithm step does the difference between a liquid and a gas-phase reaction enter?
**A:** Step 3, stoichiometry: $C_A = C_{A0}(1-X)$ vs $C_{A0}(1-X)/(1+\varepsilon X)\cdot P/P_0\cdot T_0/T$. [Lecture 5.pdf, slides 9, 15]

**Q:** In the flowchart, what do you do if $-r_A = f(X)$ is already given (e.g. as data)?
**A:** Skip the rate-law and stoichiometry steps and evaluate the design equation directly (algebraic for a CSTR, integral for tubular or batch reactors), e.g. with a Levenspiel plot. [Lecture 5.pdf, slide 9]

**Q:** H2023 P1b: with $k = 0.24$ s⁻¹, $v_0 = 20$ L/s and $\varepsilon = 1$, set up the equation for the exit conversion of a 50 L CSTR.
**A:** $X(1+X) = 0.6(1-X)$, i.e. $X^2 + 1.6X - 0.6 = 0$, so $X = 0.31$. [2023H Exam solution.pdf, p. 1]

**Q:** Exercise 2(a) vs (b): what changes in the stoichiometry step between a constant-volume and a constant-pressure gas batch?
**A:** Constant V: $C_A = C_{A0}(1-X)$. Constant P: $V = V_0(1+\varepsilon X)$ with $\varepsilon = \tfrac12$, so $C_A = C_{A0}(1-X)/(1+\varepsilon X)$. (Reasoned from [Lecture 4.pdf, slide 23]; no solution in the files.) [TKP4110 Exercise 2 2026-1.pdf, p. 1]

## Sources
- [Lecture 5.pdf, slides 9, 11–15, 25, 29–30]
- [Lecture 6.pdf, slides 7–12]
- [Lecture 10.pdf, slides 17–23]
- [TKP4110 Exercise 1 2026.pdf, p. 1]; [TKP4110 Exercise 2 2026-1.pdf, p. 1]
- [2016H Eksamen.pdf, pp. 3, 6]
- [2022H Exam.pdf, pp. 2–3]
- [2023H Exam.pdf, p. 5]; [2023H Exam solution.pdf, pp. 1–3]
- [2017H Exam  DEC.pdf, p. 4]; [2018H Exam problem DEC.pdf, p. 5]; [2020H Exam_EngBokmålNynorsk.pdf, p. 1]; [2025H Exam.pdf, p. 1]
