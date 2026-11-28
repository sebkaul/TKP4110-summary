---
slug: 04-rate-laws-arrhenius
title: Rate laws, relative rates and the Arrhenius equation
topic: rate-laws-stoichiometry
exam_weight: high
exam_weight_note: "k(T) from Arrhenius needed on 8 of 8 exams; reversible rate law with K on 7 of 8; never a stand-alone task except MC H2025 Q2–Q3"
builds_on: [01-mole-balances-ideal-reactors]
used_in: [05-stoichiometry-tables, 06-gas-phase-volume-change-equilibrium, 07-isothermal-design-algorithm, 20-adiabatic-equilibrium-conversion, 23-cstr-energy-balance, 10-lab-reactors-data-analysis, 11-pssh-radical-mechanisms, 14-multiple-reactions-net-rates, 17-apparent-order-limiting-cases, 19-energy-balance-enthalpy]
sources: ["Lecture 3.pdf", "Lecture 4.pdf", "Lecture 14.pdf", "2017H Exam  DEC.pdf", "2017H Solution DEC.pdf", "2022H Exam.pdf", "2022H Exam solution.pdf", "2025H Exam.pdf", "2025H Exam solution.pdf"]
---

## Pretest
**Q:** For $2A + B \to 3C$ with $-r_A = 10$ mol/(m³·s), what is $-r_B$?
**A:** 5 mol/(m³·s), from $r_A/(-2) = r_B/(-1)$. [Lecture 3.pdf, slides 21–22]

**Q:** When does a reaction follow an *elementary* rate law?
**A:** When the reaction orders happen to agree with the stoichiometric coefficients of the reaction as written. [Lecture 3.pdf, slide 19]

**Q:** Is a reaction with a large activation energy more or less sensitive to temperature?
**A:** More sensitive. [Lecture 3.pdf, slide 30]

## Mental model
A rate law says how fast a reaction goes as a function of concentrations, temperature and catalyst. It is algebraic and independent of the reactor. [Lecture 1.pdf, slide 31] The power-law form, $-r_A = kC_A^\alpha C_B^\beta$, separates the two effects: concentrations enter through the orders, and temperature enters through $k$. [Lecture 3.pdf, slide 19] Because every species is linked by stoichiometry, you only need one rate law; the others follow from dividing by the coefficients. [Lecture 3.pdf, slides 20–23] For a reversible reaction the net rate is forward minus backward, which can be rewritten with the equilibrium constant so it goes to zero at equilibrium. [Lecture 3.pdf, slide 24] Temperature acts through the Arrhenius equation: only collisions with enough energy (above the activation energy) and the right orientation react. Raising $T$ grows that fraction exponentially, and more so when the barrier $E$ is high. [Lecture 3.pdf, slides 27–33, 39]

## Concepts and definitions
- **Homogeneous / heterogeneous reaction**: homogeneous involves only one phase; heterogeneous involves more than one phase, with reaction at the interface. [Lecture 3.pdf, slide 17]
- **Irreversible / reversible**: irreversible goes in one direction only; reversible goes both ways, depending on the approach to equilibrium. [Lecture 3.pdf, slide 17]
- **Molecularity**: number of atoms, ions or molecules involved in one reaction step (unimolecular, bimolecular, termolecular). [Lecture 3.pdf, slide 17]
- **Elementary reaction**: involves only one bond breaking or formation. A **non-elementary** reaction can involve several elementary steps. [Lecture 3.pdf, slide 17]
- **Power-law model**: $-r_A = kC_A^\alpha C_B^\beta$; $\alpha$ is the order in A, $\beta$ the order in B, $\alpha + \beta$ the overall order. [Lecture 3.pdf, slide 19]
- **Elementary rate law**: orders equal the stoichiometric coefficients as written. For $2A + B \to 3C$: $-r_A = k_AC_A^2C_B$, second order in A, first in B, third overall. [Lecture 3.pdf, slides 19, 23]
- **Relative rates**: for $aA + bB \to cC + dD$, $\dfrac{r_A}{-a} = \dfrac{r_B}{-b} = \dfrac{r_C}{c} = \dfrac{r_D}{d}$. [Lecture 3.pdf, slide 20]
- **Specific reaction rate (rate constant) $k$**: given by the Arrhenius equation; its units depend on the overall order. [Lecture 3.pdf, slides 25, 27–28]
- **Activation energy $E$**: the energy barrier the reactants must overcome. It comes from kinetic energy transferred in collisions and from internal (e.g. vibrational) energy, and is needed to overcome steric and electron repulsion and to stretch bonds. [Lecture 3.pdf, slides 35, 37]
- **Frequency (pre-exponential) factor $A$**: same units as $k$; $k \to A$ as $T \to \infty$; typically $A \approx 10^{13}$ (for first order, per the slide). [Lecture 3.pdf, slides 27–28]
- **Collision theory**: particles must collide; only collisions with proper orientation and enough energy (≥ activation energy) succeed. [Lecture 3.pdf, slides 31–33]
- **Transition state / activated complex**: the highest-energy configuration along the reaction coordinate, e.g. $A{:::}B{:::}C$ for $A + BC \to AB + C$. [Lecture 3.pdf, slides 36–37]
- **Factors determining reaction rate (collision view)**: concentration, temperature, surface area, catalyst. [Lecture 3.pdf, slide 38]
- **Kinetic energy distribution $f(E,T)$**: $f(E,T)\,dE$ is the fraction of molecules with energies between $E$ and $E + dE$. Raising $T$ shifts the distribution to higher energy and increases the fraction above the threshold $E_A$. [Lecture 3.pdf, slides 39–40]
- **Catalyst**: accelerates the reaction by lowering the activation energy; it does not change the thermodynamics. [2025H Exam solution.pdf, p. 10, P6 Q2]

## Visuals
- **Arrhenius plot (semilog)** · plot [Lecture 3.pdf, slide 29]
  - x-axis: $1/T$ (K⁻¹), about 0.0022–0.0032. y-axis: $k$ (s⁻¹), log scale 0.01–10.
  - Two straight lines falling to the right: "High E" (steep) and "Low E" (shallow), crossing near the middle. Label the slope "$-E/R$".
  - Annotated equation above it: $k = Ae^{-E/RT}$, with arrows to "rate constant", "frequency (pre-exponential) factor", "activation energy", "gas constant", "Kelvin temperature". Also show $\ln k = \ln A - \frac{E}{R}\frac{1}{T}$.
  - Highlight: steeper line = larger $E$ = more temperature-sensitive. [Lecture 3.pdf, slide 30]
- **Reaction coordinate (energy diagram)** · curve sketch [Lecture 3.pdf, slide 37]
  - x-axis: Reaction coordinate (reactants → products). y-axis: Potential energy.
  - Curve: valley "A+BC", hump at the top labelled "A–B–C" (transition state), lower valley "AB+C".
  - Arrows: energy barrier $E_B$ from the reactant valley to the top; $\Delta H_{RX}$ between the reactant and product levels (exothermic shown, products lower). Side labels: ($E_A + E_{BC}$) and ($E_{AB} + E_C$).
- **Kinetic energy distribution at two temperatures** · plot [Lecture 3.pdf, slides 39–40]
  - x-axis: $E$ (kcal), 0–50. y-axis: $f(E,T)$ (kcal⁻¹), 0–0.09.
  - Curve $T_1 = 300$ K: sharp peak at about 5 kcal, height 0.083. Curve $T_2 = 500$ K: lower, broader peak at about 20 kcal, height 0.059.
  - Vertical threshold line at $E_A \approx 30$ kcal. Shade the tail above $E_A$: a large tail for 500 K, a tiny tail for 300 K.
  - Annotation from the slide: at 300 K, about 8.3 % of collisions have energies between 5 and 6 kcal.
- **Collision picture of a gas-phase reversible rate** · process diagram [Lecture 3.pdf, slide 34]
  - Box with red and blue diatomic molecules moving with arrows (A, B and C for $A + B = 2C$).
  - Below: $r = k_+\,c_A\,c_B - k_-\,c_C^2$, with callouts: $k_+$ "chance to succeed", $c_A c_B$ "amount of A × chance to meet B", $k_+ c_A c_B$ "forward rate", $k_- c_C^2$ "backward".
- **Example rate laws** · table-as-picture [Lecture 3.pdf, slide 26]
  - Three groups. First order: e.g. $C_2H_6 \to C_2H_4 + H_2$, $-r_A = kC_{C_2H_6}$. Second order: e.g. reversible ester exchange, $-r_A = k[C_AC_B - C_CC_D/K_C]$. Non-elementary: homogeneous $CH_3CHO \to CH_4 + CO$ with $-r = kC^{3/2}$; heterogeneous cumene cracking $-r_C = \dfrac{k(P_C - P_BP_P/K_P)}{1 + K_BP_B + K_CP_C}$.
  - Highlight: the orders of non-elementary reactions do not follow the stoichiometry.
- **Interactive plot**: $k(T) = A\,e^{-E/RT}$ on a log axis vs $T$ from 300 to 500 K, with $A = 10\cdot10^{11}$ m³/(mol·s). Slider: $E$ from 50 to 150 kJ/mol, default 100 kJ/mol. Mark $T = 373$ K ($k \approx 0.0099$) and $T = 473$ K ($k \approx 9$) and print the ratio $k(473)/k(373)$. [2022H Exam.pdf, p. 2; 2022H Exam solution.pdf, pp. 1–2]

## Equations

### Power-law rate law
$$-r_A = k_A C_A^{\alpha} C_B^{\beta}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $-r_A$ | rate of disappearance of A | mol/(dm³·s) |
| $k_A$ | rate constant w.r.t. A | depends on order: (dm³/mol)$^{\alpha+\beta-1}$/s |
| $C_A, C_B$ | concentrations | mol/dm³ |
| $\alpha, \beta$ | orders in A and B | – |
Overall order $\alpha+\beta$. Elementary if the orders equal the stoichiometric coefficients as written. [Lecture 3.pdf, slide 19]

### Relative rates
$$\frac{r_A}{-a} = \frac{r_B}{-b} = \frac{r_C}{c} = \frac{r_D}{d}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $a, b, c, d$ | stoichiometric coefficients of $aA + bB \to cC + dD$ | – |
| $r_j$ | rate of formation of $j$ | mol/(dm³·s) |
[Lecture 3.pdf, slide 20; Lecture 14.pdf, slide 8]

### Rate constants for different species (2A + B → 3C)
$$-r_A = k_AC_A^2C_B,\qquad -r_B = \tfrac{1}{2}k_AC_A^2C_B,\qquad r_C = \tfrac{3}{2}k_AC_A^2C_B$$
So $k_B = k_A/2$ and $k_C = 3k_A/2$. [Lecture 3.pdf, slide 23]

### Reversible elementary rate law
$$-r_A = k_AC_A^2C_B - k_{-A}C_C^3 = k_A\left[C_A^2C_B - \frac{C_C^3}{K_e}\right],\qquad K_e = \frac{k_A}{k_{-A}}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $k_A$, $k_{-A}$ | forward and reverse rate constants | order-dependent |
| $K_e$ | equilibrium constant (concentration basis) | (dm³/mol)$^{\,\sum\text{reactant} - \sum\text{product}}$, here mol/dm³ |
For $2A + B \rightleftharpoons 3C$; the net rate is zero at equilibrium. [Lecture 3.pdf, slide 24] (Unit of $K_e$ from dividing $C_C^3$ by $C_A^2C_B$, i.e. mol/dm³ here.)

### Units of k (example)
For $A + 2B \rightleftharpoons 3C$, first order in A and second in B:
$$[k] = \frac{[-r_A]}{[C_A][C_B]^2} = \frac{\text{mol}/(\text{dm}^3\,\text{s})}{(\text{mol}/\text{dm}^3)^3} = \frac{\text{dm}^6}{\text{mol}^2\,\text{s}}$$
[Lecture 3.pdf, slide 25]

### Arrhenius equation
$$k = A\,e^{-E/RT} \qquad\Longleftrightarrow\qquad \ln k = \ln A - \frac{E}{R}\cdot\frac{1}{T}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $k$ | rate constant | order-dependent |
| $A$ | frequency (pre-exponential) factor | same as $k$ |
| $E$ | activation energy | cal/mol (slides) or J/mol |
| $R$ | gas constant, in units matching $E$ | 1.987 cal/(mol·K) or 8.314 J/(mol·K) |
| $T$ | temperature | K |
Limits: $T\to\infty$ gives $k\to A$; $T\to 0$ gives $k\to 0$. [Lecture 3.pdf, slides 27–29; Lecture 4.pdf, slide 6]

### Arrhenius between two temperatures
$$k(T) = k(T_1)\exp\!\left[\frac{E}{R}\left(\frac{1}{T_1} - \frac{1}{T}\right)\right]$$
The form used in the exercises and exams when $k$ is given at a reference temperature, e.g. $k = 0.133\exp\!\big[\frac{E}{R}(\frac{1}{450} - \frac{1}{T})\big]$. [TKP4110 Exercise 11 2026.docx; 2022H Exam.pdf, p. 4]

## Worked example
**Relative rates, orders, reversibility and units for $2A + B \to 3C$** [Lecture 3.pdf, slides 21–25]
1. Given $-r_A = 10$ mol/(m³·s). Relative rates: $\dfrac{r_A}{-2} = \dfrac{r_B}{-1} = \dfrac{r_C}{3}$. [slide 22]
2. $-r_B = -r_A/2 = 5$ mol/(m³·s). [slide 22]
3. $r_C = -\tfrac{3}{2}r_A = 15$ mol/(m³·s). [slide 22]
4. If the reaction is elementary, $-r_A = k_AC_A^2C_B$: second order in A, first order in B, third order overall. [slide 23]
5. The rate constants for the other species follow: $-r_B = \tfrac{1}{2}k_AC_A^2C_B$ and $r_C = \tfrac{3}{2}k_AC_A^2C_B$. [slide 23]
6. If the reaction is reversible and elementary, add the reverse rate: $-r_A = k_AC_A^2C_B - k_{-A}C_C^3 = k_A\left[C_A^2C_B - C_C^3/K_e\right]$ with $K_e = k_A/k_{-A}$. [slide 24]
7. Units: for a third-order rate law (e.g. $A + 2B$, first in A, second in B), $[k] = \text{dm}^6/(\text{mol}^2\,\text{s})$. [slide 25]

## Faded example
**Rate constant from Arrhenius, then sensitivity to temperature (H2017 P1 and H2022 P1)** [2017H Exam  DEC.pdf, p. 4; 2017H Solution DEC.pdf, p. 1; 2022H Exam solution.pdf, pp. 1–2]
1. H2017 P1: $k = k_0\exp(-E/RT)$ with $k_0 = 7\cdot10^{7}$ min⁻¹, $E = 80$ kJ/mol, $T = 500$ K, $R = 8.314$ J/(mol·K).
2. **(try)** Compute $E/RT$ and $k$.
   → $E/RT = 80000/(8.314\cdot500) = 19.2$; $k = 7\cdot10^7\,e^{-19.2} = 0.307$ min⁻¹. [2017H Solution DEC.pdf, p. 1]
3. H2022 P1: $k = 10\cdot10^{11}\exp(-100000/RT)$ m³/(mol·s). At 373 K the solution uses $k \approx 0.01$ (0.0099). [2022H Exam solution.pdf, p. 1]
4. **(try)** Compute $k$ at 473 K (H2022 1c).
   → $k = 10^{12}\exp\!\big(-100000/(8.314\cdot 473)\big) \approx 9$ m³/(mol·s). [2022H Exam solution.pdf, p. 2]
5. **(try)** By what factor did $k$ increase over these 100 K, and what does that say about $E = 100$ kJ/mol?
   → about 900×. A large activation energy makes the rate very sensitive to temperature, so the gas-phase CSTR at 473 K needs only about 0.09 m³ against 47 m³ at 373 K. [2022H Exam solution.pdf, pp. 1–2; Lecture 3.pdf, slide 30]

## Exam traps
- **"Elementary" is about the rate law, not the reaction equation**: only if the orders equal the coefficients *as written*. Non-elementary reactions (e.g. $CH_3CHO$, order 3/2) do not. [Lecture 3.pdf, slides 19, 26]
- **Which species is $k$ defined for?** $k_A$, $k_B$ and $k_C$ differ by the stoichiometric coefficients. Exams often give $k$ "with respect to Br₂" or similar. Convert with the relative rates. [Lecture 3.pdf, slide 23; 2018H Exam problem DEC.pdf, p. 5]
- **Signs in the relative rates**: reactants carry $-a$, $-b$ in the denominator; products carry $+c$, $+d$. [Lecture 3.pdf, slide 20]
- **Units of $E$ and $R$ must match**: the slides use cal/mol, while H2018/H2023 P3 give $E = 40\,000$ cal/mol, so use $R = 1.987$ cal/(mol·K). Always use $T$ in kelvin. [Lecture 3.pdf, slide 28; 2018H Exam problem DEC.pdf, p. 6]
- **Typeset exponents**: H2017 writes "$k_0 = 7.107$ min⁻¹", meaning $7\cdot10^{7}$; the solution's $k = 0.307$ min⁻¹ only comes out with $10^7$. [2017H Exam  DEC.pdf, p. 4; 2017H Solution DEC.pdf, p. 1]
- **Large $E$ = strong temperature sensitivity**, not a faster reaction: at a given $T$, fewer molecules exceed a high threshold, so the reaction with the higher $E$ is slower. [Lecture 3.pdf, slides 30, 39]
- **Quiz on Lecture 4, slide 7** ("which description is not correct"): the slide gives no answer. Statement 4 claims that fewer molecules above the threshold means a faster reaction, which contradicts the distribution picture on [Lecture 3.pdf, slides 39–40]. So statement 4 is the incorrect one (reasoned, not printed).
- **Catalysts change the rate, not the equilibrium**: they lower $E_a$ and do not change the thermodynamics. [2025H Exam solution.pdf, p. 10, P6 Q2]

## Past exam tasks
- H2016 P2: first-order CSTR with $k$ given at 50 °C and $E = 50$ kJ/mol; Arrhenius needed when the temperature changes (see 23-cstr-energy-balance). [2016H Eksamen.pdf, p. 3]
- H2017 P1: compute $k$ at 500 K from $k_0$ and $E$. P3: reversible $A \rightleftharpoons B$ with $k$ given at 273 K and van't Hoff for $K$. [2017H Exam  DEC.pdf, pp. 4–5]
- H2018 P3 / H2023 P3: $k$ at 100 °C with $E = 40\,000$ cal/mol, and $K_e$ at 120 °C, for a reversible CSTR. [2018H Exam problem DEC.pdf, p. 6; 2023H Exam.pdf, p. 6]
- H2020 P1, P2, P4: $k$ given in Arrhenius form with $E$ = 90, 50 and 80 kJ/mol. [2020H Exam_EngBokmålNynorsk.pdf, pp. 1–2]
- H2022 P1: $k(T)$ at 373 and 473 K; P2: reversible $A + B \rightleftharpoons 2C$ with $k$ at 273 K. [2022H Exam.pdf, pp. 2–4]
- H2024 1(a): reversible $A + B \rightleftharpoons 2C$ rate law, set to zero for $X_{MB}(T)$. [2024H Exam.pdf, p. 3; 2024H Exam solution.pdf, p. 2]
- H2025 P1: second-order $-r_A = kC_AC_B$. P4: reversible $2A \rightleftharpoons B + C$ with $k_1$ at 273 K. P6 Q2 (catalyst lowers $E_a$), Q3 (zero-order batch C–t curve is linear). [2025H Exam.pdf, pp. 1–4]

## Test yourself
**Q:** $A + 2B \to 3C$ is first order in A and second order in B. What are the units of $k$?
**A:** dm⁶/(mol²·s). [Lecture 3.pdf, slide 25]

**Q:** Write the elementary reversible rate law for $2A + B \rightleftharpoons 3C$ in terms of $K_e$.
**A:** $-r_A = k_A\left[C_A^2C_B - C_C^3/K_e\right]$ with $K_e = k_A/k_{-A}$. [Lecture 3.pdf, slide 24]

**Q:** On a plot of $\ln k$ vs $1/T$, what is the slope, and how does a larger $E$ show up?
**A:** Slope $= -E/R$; a larger $E$ gives a steeper line. [Lecture 3.pdf, slide 29]

**Q:** Name the two conditions collision theory puts on a successful collision.
**A:** Proper orientation and enough energy (at least the activation energy). [Lecture 3.pdf, slide 33]

**Q:** For $A \to B$ in a batch reactor, what does the $C_A$–$t$ curve look like for zero-order kinetics?
**A:** Linear. [2025H Exam solution.pdf, p. 10, P6 Q3]

## Sources
- [Lecture 3.pdf, slides 17–40]
- [Lecture 4.pdf, slides 4–8]
- [Lecture 14.pdf, slides 8–9]
- [TKP4110 Exercise 11 2026.docx]
- [2017H Exam  DEC.pdf, pp. 4–5]; [2017H Solution DEC.pdf, p. 1]
- [2022H Exam.pdf, pp. 2–4]; [2022H Exam solution.pdf, pp. 1–2]
- [2016H Eksamen.pdf, p. 3]; [2018H Exam problem DEC.pdf, pp. 5–6]; [2023H Exam.pdf, p. 6]; [2020H Exam_EngBokmålNynorsk.pdf, pp. 1–2]; [2024H Exam.pdf, p. 3]; [2024H Exam solution.pdf, p. 2]
- [2025H Exam.pdf, pp. 1–4]; [2025H Exam solution.pdf, p. 10]
