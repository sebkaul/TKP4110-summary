---
slug: 12-michaelis-menten-inhibition
title: Enzyme kinetics, Michaelis–Menten and inhibition
topic: mechanisms-bio
exam_weight: low
exam_weight_note: "0 of 8 exams; only Exercise 5 P2 and lecture quizzes"
builds_on: [11-pssh-radical-mechanisms, 10-lab-reactors-data-analysis]
used_in: [15-catalysis-basics-adsorption]
sources: ["Lecture 8.pdf", "Lecture 9.pdf", "TKP4110 Exercise 5 2026.pdf"]
---

## Pretest

**Q:** What is $K_M$, physically?
**A:** The substrate concentration at which the rate is half the maximum rate: $K_M = S_{1/2}$. [Lecture 8.pdf, slide 37]

**Q:** On a Lineweaver–Burk plot ($1/-r_S$ vs $1/S$), what are the slope and intercept?
**A:** Slope $K_M/V_\text{max}$, intercept $1/V_\text{max}$. [Lecture 8.pdf, slide 38]

**Q:** Which type of inhibition changes the slope but not the intercept of the Lineweaver–Burk plot?
**A:** Competitive inhibition. [Lecture 8.pdf, slide 45]

## Mental model

An enzyme is a catalyst that binds the substrate into a complex, E·S, which then turns into product and releases the enzyme. [Lecture 8.pdf, slides 28, 31] The complex is an active intermediate, so the PSSH from page 11 applies. Add a balance on the total enzyme ($E_t = E + E\cdot S$), and the rate becomes $V_\text{max}S/(K_M + S)$. [Lecture 8.pdf, slides 34–35] At low $S$ most enzyme is free and the rate is first order in $S$. At high $S$ the enzyme is saturated and the rate levels off at $V_\text{max}$. [Lecture 8.pdf, slide 37] Inhibitors lock up some enzyme in inactive complexes. Depending on whether they bind the free enzyme, the complex, or both, they make the enzyme look less attracted to the substrate (higher apparent $K_M$), slower at saturation (lower apparent $V_\text{max}$), or both. [Lecture 8.pdf, slides 40–52] The Lineweaver–Burk straight line makes these effects visible as changes in slope or intercept. [Lecture 8.pdf, slides 38, 45, 50, 52]

## Concepts and definitions

- **Enzymes**: protein-like substances with catalytic properties. They provide a pathway for the substrate to react faster (S → P slow; via E·S fast), and a given enzyme catalyses only one reaction (e.g. urea decomposed by urease). [Lecture 8.pdf, slides 27–28, 31]
- **Catalyst effect**: a catalyst changes the activation barrier of the reaction, not the free energy or the equilibrium constant. [Lecture 8.pdf, slide 26 (quiz); 2025H Exam solution.pdf, p. 10, Q2]
- **Mechanism (urease)**: $E + S \xrightarrow{k_1} E\cdot S$; $E\cdot S \xrightarrow{k_2} E + S$; $E\cdot S + W \xrightarrow{k_3} P + E$ (W = water). [Lecture 8.pdf, slides 31, 33]
- **Total enzyme balance**: $E_t = (E) + (E\cdot S)$. [Lecture 8.pdf, slide 34]
- **$V_\text{max}$**: maximum rate, $V_\text{max} = k_\text{cat}E_t$. [Lecture 8.pdf, slide 36]
- **Turnover number $k_\text{cat}$**: number of substrate molecules converted to product per enzyme molecule per unit time. E.g. catalase converts 40 000 000 H₂O₂ molecules per second per enzyme molecule. [Lecture 8.pdf, slide 36]
- **Michaelis constant $K_M$**: substrate concentration at which $-r_S = V_\text{max}/2$. [Lecture 8.pdf, slide 37]
- **Lineweaver–Burk plot**: $1/(-r_S)$ vs $1/S$. Linear, with slope $K_M/V_\text{max}$ and intercept $1/V_\text{max}$. [Lecture 8.pdf, slide 38]
- **Competitive inhibition**: $E + I \rightleftharpoons I\cdot E$ (inactive). The inhibitor competes with the substrate for the free enzyme. [Lecture 8.pdf, slides 40, 42]
- **Uncompetitive inhibition**: $E\cdot S + I \rightleftharpoons I\cdot E\cdot S$ (inactive). The inhibitor only has affinity for the enzyme–substrate complex. [Lecture 8.pdf, slides 40, 47]
- **Non-competitive (mixed) inhibition**: the inhibitor binds both: $E\cdot S + I \rightleftharpoons I\cdot E\cdot S$ and $I\cdot E + S \rightleftharpoons I\cdot E\cdot S$ (both inactive). [Lecture 8.pdf, slides 40, 52]
- **$K_I$**: inhibition constant, $K_I = k_5/k_4$. [Lecture 8.pdf, slides 43, 48]

## Visuals

- **Enzyme catalytic cycle** · process diagram [Lecture 8.pdf, slides 28, 31–33]
  - A circle: E + S → E·S ($k_1$); E·S → E + S ($k_2$, back arrow); E·S + W → P + E ($k_3$), with E returning to the start.
  - Side label: "S → P slow" (direct, dashed) vs "via E·S fast". Example label: urea + urease → 2NH₃ + CO₂.
- **Michaelis–Menten curve** · plot [Lecture 8.pdf, slide 37]
  - x-axis: $C_S$ (mol/dm³). y-axis: $-r_S$ (mol/(dm³·s)).
  - Hyperbola rising from 0 and flattening towards a dashed asymptote at $V_\text{max}$. Dashed guide lines at $V_\text{max}/2$ and $S_{1/2} = K_M$.
  - Annotate the low-$S$ region "≈ first order, $V_\text{max}S/K_M$" and the high-$S$ region "≈ zero order, $V_\text{max}$".
- **Lineweaver–Burk plots for the three inhibition types** · plot, three panels [Lecture 8.pdf, slides 38, 45, 50, 52]
  - All panels: x-axis $1/C_S$, y-axis $1/(-r_S)$. The black line "No inhibition": slope $K_M/V_\text{max}$, intercept $1/V_\text{max}$.
  - Competitive: lines with _the same intercept_ and increasing slope as $C_I$ increases.
  - Uncompetitive: _parallel_ lines (same slope) with the intercept rising as $C_I$ increases.
  - Non-competitive: both slope and intercept increase; lines fan out from a point on the negative $1/C_S$ axis.
  - Caption for each: "Intercept does not change, slope increases" / "Slope remains the same but intercept changes" / "Both slope and intercept change".
- **Interactive plot**: MM curve and Lineweaver–Burk line side by side. Defaults: $K_M = 0.042$ mol/L and $V_\text{max} = 9.7\times10^{-4}$ mol/(L·min), from a fit to the Exercise 5 H₂O₂ data (computed here, not an official solution). Controls: an inhibition-type selector (none / competitive / uncompetitive / non-competitive) and a slider for $C_I/K_I$ from 0 to 5, using the three rate laws below. Show how the apparent $K_M$ and $V_\text{max}$ move.
  > GAP: no inhibitor data or $K_I$ values are in the files; the slider is dimensionless. [TKP4110 Exercise 5 2026.pdf; Lecture 8.pdf, slides 44, 49, 52]

## Equations

### Michaelis–Menten equation

$$-r_S = r_P = \frac{V_\text{max}C_S}{K_M + C_S}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $-r_S$ | rate of substrate consumption | mol/(dm³·s) |
| $C_S$ ($S$) | substrate concentration | mol/dm³ |
| $V_\text{max}$ | maximum rate, $k_\text{cat}E_t$ | mol/(dm³·s) |
| $K_M$ | Michaelis constant | mol/dm³ |
From PSSH on E·S and the total enzyme balance. For the urease mechanism, $V_\text{max} = k_3W\,E_t$ and $K_M = (k_2 + k_3W)/k_1$ (read off from the derivation, with W = water). [Lecture 8.pdf, slides 34–37]

### Lineweaver–Burk form

$$\frac{1}{-r_S} = \frac{1}{V_\text{max}} + \frac{K_M}{V_\text{max}}\frac{1}{C_S}$$
[Lecture 8.pdf, slide 38]

### Competitive inhibition

$$-r_S = \frac{V_\text{max}C_S}{C_S + K_M\left(1 + \frac{C_I}{K_I}\right)},\qquad \frac{1}{-r_S} = \frac{1}{V_\text{max}} + \frac{K_M}{V_\text{max}}\left(1 + \frac{C_I}{K_I}\right)\frac{1}{C_S}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $C_I$ | inhibitor concentration | mol/dm³ |
| $K_I$ | $k_5/k_4$, inhibition constant | mol/dm³ |
Apparent $K_M$ increases; $V_\text{max}$ unchanged. [Lecture 8.pdf, slides 43–45]

### Uncompetitive inhibition

$$-r_S = \frac{V_\text{max}C_S}{K_M + C_S\left(1 + \frac{C_I}{K_I}\right)},\qquad \frac{1}{-r_S} = \frac{K_M}{V_\text{max}}\frac{1}{C_S} + \frac{1}{V_\text{max}}\left(1 + \frac{C_I}{K_I}\right)$$
Same slope; intercept increases. [Lecture 8.pdf, slides 47–50]

### Non-competitive (mixed) inhibition

$$-r_S = \frac{V_\text{max}C_S}{(K_M + C_S)\left(1 + \frac{C_I}{K_I}\right)},\qquad \frac{1}{-r_S} = \frac{1}{V_\text{max}}\left(1 + \frac{C_I}{K_I}\right) + \frac{K_M}{V_\text{max}}\frac{1}{C_S}\left(1 + \frac{C_I}{K_I}\right)$$
Both slope and intercept increase. [Lecture 8.pdf, slide 52]

### Batch reactor with MM kinetics (integrated)

$$t = \frac{K_M}{V_\text{max}}\ln\frac{C_{S0}}{C_S} + \frac{C_{S0} - C_S}{V_\text{max}}$$
From $-dC_S/dt = V_\text{max}C_S/(K_M + C_S)$. Used to combine "the design equation, the data and the MM equation" in Exercise 5 P2. (Integration done here; the form is not printed in the lecture slides.) [TKP4110 Exercise 5 2026.pdf]

## Worked example

**Derive Michaelis–Menten kinetics for urea decomposition by urease** [Lecture 8.pdf, slides 31–37]

1. Mechanism: $E + S \xrightarrow{k_1} E\cdot S$; $E\cdot S \xrightarrow{k_2} E + S$; $E\cdot S + W \xrightarrow{k_3} P + E$. [slide 33]
2. Product rate: $r_P = k_3(E\cdot S)(W)$. [slide 34]
3. PSSH on the complex: $r_{E\cdot S} = 0 = k_1(E)(S) - k_2(E\cdot S) - k_3W(E\cdot S)$, so $(E\cdot S) = \dfrac{k_1(E)(S)}{k_2 + k_3W}$. [slide 34]
4. Total enzyme: $E_t = (E) + (E\cdot S)$, which gives $(E) = \dfrac{E_t}{1 + \frac{k_1S}{k_2 + k_3W}}$. [slide 34]
5. Substitute: $r_P = \dfrac{k_3W\,E_t\,S}{\frac{k_2 + k_3W}{k_1} + S} = \dfrac{V_\text{max}S}{K_M + S}$, with $V_\text{max} = k_3WE_t$ and $K_M = \frac{k_2 + k_3W}{k_1}$. [slide 35]
6. Meaning of $K_M$: set $-r_S = V_\text{max}/2$ at $S = S_{1/2}$. Then $\frac{V_\text{max}}{2} = \frac{V_\text{max}S_{1/2}}{K_M + S_{1/2}}$, so $K_M = S_{1/2}$. [slide 37]
7. Linearise: $\dfrac{1}{-r_S} = \dfrac{1}{V_\text{max}} + \dfrac{K_M}{V_\text{max}}\dfrac{1}{S}$. A plot of $1/(-r_S)$ vs $1/S$ gives $V_\text{max}$ from the intercept and $K_M$ from the slope. [slide 38]

## Faded example

**Exercise 5 P2: $V_\text{max}$ and $K_M$ for enzymatic H₂O₂ decomposition from batch data** [TKP4110 Exercise 5 2026.pdf]
Data (pH 6.8, 30 °C): $t$ = 0, 10, 20, 50, 100 min; $C_{H_2O_2}$ = 0.0375, 0.033, 0.0291, 0.0187, 0.0075 mol/L.

> GAP: no official solution for Exercise 5 in the files. The numbers below are computed here from the exercise data.

1. Batch mole balance with MM: $-\dfrac{dC_S}{dt} = \dfrac{V_\text{max}C_S}{K_M + C_S}$.
2. **(try)** Separate and integrate from $C_{S0}$ at $t = 0$.
   → $t = \dfrac{K_M}{V_\text{max}}\ln\dfrac{C_{S0}}{C_S} + \dfrac{C_{S0} - C_S}{V_\text{max}}$.
3. **(try)** Rearrange into a straight line.
   → $\dfrac{1}{t}\ln\dfrac{C_{S0}}{C_S} = \dfrac{V_\text{max}}{K_M} - \dfrac{1}{K_M}\cdot\dfrac{C_{S0} - C_S}{t}$. Plot y vs x: slope $-1/K_M$, intercept $V_\text{max}/K_M$.
4. **(try)** Compute the points and fit.
   → (x, y) ≈ (4.5·10⁻⁴, 0.0128), (4.2·10⁻⁴, 0.0127), (3.8·10⁻⁴, 0.0139), (3.0·10⁻⁴, 0.0161). Linear fit: slope ≈ −23.7, intercept ≈ 0.0230. So $K_M \approx 0.042$ mol/L and $V_\text{max} \approx 9.7\times10^{-4}$ mol/(L·min).
5. Check: integrating with these values gives $C_S$ = 0.0331, 0.0290, 0.0186, 0.0076 mol/L at 10, 20, 50 and 100 min, close to the data.
6. Part (b): doubling $E_t$ doubles $V_\text{max}$ (since $V_\text{max} = k_\text{cat}E_t$), which gives $C_S(20\text{ min}) \approx 0.022$ mol/L.

## Exam traps

- **$K_M$ is not an equilibrium constant**: it contains the product-forming constant, $K_M = (k_2 + k_3W)/k_1$. [Lecture 8.pdf, slide 35]
- **$V_\text{max}$ scales with enzyme amount**: $V_\text{max} = k_\text{cat}E_t$. Doubling the enzyme doubles $V_\text{max}$ but leaves $K_M$ unchanged. [Lecture 8.pdf, slide 36; TKP4110 Exercise 5 2026.pdf]
- **Reading Lineweaver–Burk plots**: competitive keeps the intercept; uncompetitive keeps the slope (parallel lines); non-competitive changes both. Mixing these up is the classic quiz error. [Lecture 8.pdf, slides 45, 50, 52]
- **Catalysts do not shift equilibrium**: an enzyme lowers the activation barrier; free energy and $K$ are unchanged. [Lecture 8.pdf, slide 26; 2025H Exam solution.pdf, p. 10, Q2]
- **Batch data need the integrated form**: do not plug concentrations straight into $1/(-r_S)$ vs $1/S$. First get rates (differentiate) or use the integrated MM equation. [Lecture 7.pdf, slides 24–29; TKP4110 Exercise 5 2026.pdf]

## Past exam tasks

- None of the 8 exams (H2016–H2025) has an enzyme-kinetics task.
- Related: H2025 P6 Q2, catalyst lowers $E_a$, does not change thermodynamics. [2025H Exam.pdf, p. 4]
- Exercise 5 P2: $V_\text{max}$ and $K_M$ from batch H₂O₂ data; Python plot of $C_S(t)$ for normal and doubled enzyme. [TKP4110 Exercise 5 2026.pdf]

## Test yourself

**Q:** Write the competitive-inhibition rate law and say which apparent parameter changes.
**A:** $-r_S = \dfrac{V_\text{max}C_S}{C_S + K_M(1 + C_I/K_I)}$. The apparent $K_M$ grows by $(1 + C_I/K_I)$; $V_\text{max}$ is unchanged. [Lecture 8.pdf, slide 44]

**Q:** In uncompetitive inhibition, why does the inhibitor _lower_ the apparent $V_\text{max}$?
**A:** It binds only the E·S complex, removing enzyme that would otherwise turn over, even at saturating substrate. The intercept $\frac{1}{V_\text{max}}(1 + C_I/K_I)$ rises. [Lecture 8.pdf, slides 47–50]

**Q:** What is the turnover number $k_\text{cat}$?
**A:** The number of substrate molecules converted to product per enzyme molecule per unit time (molecules/molecule/time). [Lecture 8.pdf, slide 36]

**Q:** At $C_S \ll K_M$, what order is the MM rate in $C_S$?
**A:** First order: $-r_S \approx (V_\text{max}/K_M)C_S$. (Follows from the MM equation.) [Lecture 8.pdf, slide 37]

**Q:** Which of these does a catalyst change: free energy of reaction, activation barrier, or equilibrium constant?
**A:** The activation barrier. [Lecture 8.pdf, slide 26; 2025H Exam solution.pdf, p. 10]

## Sources

- [Lecture 8.pdf, slides 25–52]
- [Lecture 9.pdf, slides 5–10]
- [Lecture 7.pdf, slides 24–29]
- [TKP4110 Exercise 5 2026.pdf]
- [2025H Exam.pdf, p. 4]; [2025H Exam solution.pdf, p. 10]
