---
slug: 06-gas-phase-volume-change-equilibrium
title: Gas-phase volume change (ε, δ) and flow equilibrium conversion
topic: rate-laws-stoichiometry
exam_weight: high
exam_weight_note: "gas-phase ε needed on 6 of 8 exams (H2017 P1, H2020 P1, H2022 1c, H2023 P1, H2024 2d–e, H2025 P1); MC H2025 Q6"
builds_on: [05-stoichiometry-tables, 02-design-equations-conversion, 04-rate-laws-arrhenius]
used_in: [07-isothermal-design-algorithm, 08-pbr-pressure-drop, 14-multiple-reactions-net-rates]
sources: ["Lecture 4.pdf", "Lecture 5.pdf", "Lecture 6.pdf", "Lecture 14.pdf", "TKP4110 Exercise 2 2026-1.pdf", "2017H Exam  DEC.pdf", "2017H Solution DEC.pdf", "2023H Exam solution.pdf", "2024H Exam.pdf", "2024H Exam solution.pdf", "2025H Exam.pdf", "2025H Exam solution.pdf"]
---

## Pretest
**Q:** Pure A reacts as $2A \rightleftharpoons B$ in the gas phase. What is $\varepsilon$?
**A:** $\delta = \tfrac12 - 1 = -\tfrac12$ and $y_{A0} = 1$, so $\varepsilon = y_{A0}\delta = -\tfrac12$. [Lecture 4.pdf, slide 35; Lecture 5.pdf, slide 7]

**Q:** In an isothermal gas-phase PFR without pressure drop, is $C_A = C_{A0}(1-X)$ or $C_A = C_{A0}(1-X)/(1+\varepsilon X)$?
**A:** $C_A = C_{A0}(1-X)/(1+\varepsilon X)$, because the volumetric flow changes as moles are created or destroyed. [Lecture 6.pdf, slide 8; Lecture 4.pdf, slide 21]

**Q:** On what does $\varepsilon$ depend: $\Delta n$, the activation energy, or the temperature?
**A:** $\Delta n$, the change in number of moles. [2025H Exam solution.pdf, p. 10, P6 Q6]

## Mental model
A gas fills whatever volume it is given at its pressure and temperature. If the reaction changes the number of moles, the volumetric flow changes along the reactor, even at constant $T$ and $P$. [Lecture 4.pdf, slides 17–18] More moles mean more volume. That dilutes every species, so concentrations, and therefore the rate, are lower than the liquid-phase formula would predict. Fewer moles do the opposite. [Lecture 5.pdf, slide 28] The ideal gas law turns this into one correction factor: $v = v_0(1+\varepsilon X)\frac{P_0}{P}\frac{T}{T_0}$, where $\varepsilon$ is the fractional change in total moles at complete conversion. [Lecture 4.pdf, slides 18–19] Every concentration then picks up $1/(1+\varepsilon X)$, and $\frac{P}{P_0}\frac{T_0}{T}$ if $T$ or $P$ change. [Lecture 4.pdf, slide 20] The same correction moves the equilibrium: for $2A \rightleftharpoons B$, shrinking gas volume raises concentrations, so the flow equilibrium conversion is higher than in a rigid batch. [Lecture 4.pdf, slide 36]

## Concepts and definitions
- **Gas-phase stoichiometry**: from the compressibility-factor equation of state with $Z = Z_0$: $C_T = P/(ZRT)$ and $F_T = C_Tv$. [Lecture 4.pdf, slide 17]
- **Volumetric flow in a gas flow reactor**: $v = v_0\dfrac{F_T}{F_{T0}}\dfrac{P_0}{P}\dfrac{T}{T_0}$. [Lecture 4.pdf, slide 17]
- **$\delta$**: change in total number of moles per mole of A reacted, $\delta = \frac{d}{a} + \frac{c}{a} - \frac{b}{a} - 1$. [Lecture 4.pdf, slide 19]
- **$\varepsilon$**: change in total number of moles for complete conversion per total moles fed to the reactor, $\varepsilon = y_{A0}\delta$. [Lecture 4.pdf, slide 19]
- **$\nu_j$ (stoichiometric number)**: $-1$ for A, $-b/a$ for B, $+c/a$ for C, $+d/a$ for D. [Lecture 5.pdf, slide 4]
- **Liquid phase**: $\varepsilon = 0$. [Lecture 5.pdf, slide 4]
- **Gas batch**: $V = V_0\dfrac{N_T}{N_{T0}}\dfrac{P_0}{P}\dfrac{T}{T_0}$. At constant volume (rigid vessel), $C_A = C_{A0}(1-X)$ even for gases. [Lecture 4.pdf, slides 14, 23; Lecture 6.pdf, slide 9]
- **$C_{T0}$ and $C_{A0}$**: $C_{T0} = P_0/(RT_0)$, $C_{A0} = y_{A0}C_{T0}$. [Lecture 4.pdf, slide 23]
- **$X_{eb}$ vs $X_{ef}$**: equilibrium conversion in a constant-volume batch vs in a flow reactor at constant $T$ and $P$. [Lecture 4.pdf, slides 30–36]

## Visuals
- **Effect of $\delta$ on volumetric flow along a PFR (H2024 2e)** · curve sketch [2024H Exam.pdf, p. 15; 2024H Exam solution.pdf, p. 7]
  - x-axis: reactor volume $V$. y-axis: $v/v_0$ (–), 0.5–2.0, with dashed asymptotes at 2.0 and 0.5.
  - Curve (a): rises from 1 towards 2.0, for $A \to 2B$, $\delta = 1$. Curve (b): flat at 1, for $A \to B$, $\delta = 0$. Curve (c): falls from 1 towards 0.5, for $2A \to B$, $\delta = -\tfrac12$.
  - Highlight the formula $v = v_0(1+\varepsilon X)$ and that the asymptote is $1 + \varepsilon$ at $X \to 1$ (pure A feed).
- **Effect of $\delta$ on conversion along a PFR** · curve sketch [Lecture 5.pdf, slide 28; Lecture 6.pdf, slide 5]
  - x-axis: $V$. y-axis: $X$. Four rising curves, all starting at 0, ordered top to bottom: $\delta = -0.5$ ($A \to \tfrac12 B$), $\delta = 0$ ($A \to B$), $\delta = 1$ ($A \to 2B$), $\delta = 2$ ($A \to 3B$).
  - Downward arrow labelled "$\delta$ increases". Reason: more moles means larger $v$, which means lower $C_A$, lower rate and lower $X$ at the same $V$.
- **Decision tree for $C_j$** (reuse from page 05, this time highlighting the gas branch) · flowchart [Lecture 4.pdf, slide 23]
  - Gas flow: $v = v_0\frac{F_T}{F_{T0}}\frac{P_0}{P}\frac{T}{T_0}$ → (no phase change) $v = v_0(1+\varepsilon X)\frac{P_0}{P}\frac{T}{T_0}$ → (isothermal) → (no pressure drop) $C_B = \dfrac{C_{A0}(\Theta_B - \frac{b}{a}X)}{1+\varepsilon X}$.
- **$X_{eb}$ vs $X_{ef}$ for $2A \rightleftharpoons B$** · plot [Lecture 4.pdf, slides 29, 36]
  - x-axis: $X$ (0–1). y-axis: the equilibrium function. Curve 1: $X/(1-X)^2$ (batch). Curve 2: $X(1+\varepsilon X)/(1-X)^2$ with $\varepsilon = -0.5$ (flow). Horizontal line at $2K_CC_{A0} = 8$.
  - Intersections at $X_{eb} = 0.703$ and $X_{ef} = 0.757$. Caption: the gas contracts in the flow reactor, so concentrations rise and equilibrium shifts further.
- **Interactive plot**: first-order gas-phase PFR, isothermal, no $\Delta P$: $k\tau = (1+\varepsilon)\ln\frac{1}{1-X} - \varepsilon X$. Plot $X$ vs $\tau$ (0–20 s). Sliders: $\varepsilon$ from −0.5 to 2 (default 1) and $k$ from 0.05 to 0.5 s⁻¹ (default 0.24 s⁻¹, from H2023 P1). Show the $\varepsilon = 0$ curve as a dashed reference. [Lecture 5.pdf, slide 13; 2023H Exam solution.pdf, p. 1]

## Equations

### Volumetric flow, gas phase
$$v = v_0\frac{F_T}{F_{T0}}\frac{P_0}{P}\frac{T}{T_0} = v_0(1+\varepsilon X)\frac{P_0}{P}\frac{T}{T_0}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $v$, $v_0$ | volumetric flow at position / inlet | dm³/s |
| $F_T$, $F_{T0}$ | total molar flow at position / inlet | mol/s |
| $P$, $P_0$ | pressure at position / inlet | atm or bar |
| $T$, $T_0$ | temperature at position / inlet | K |
| $\varepsilon$ | $y_{A0}\delta$ | – |
Assumes $Z = Z_0$ and no phase change. Derived via $F_T = F_{T0} + \delta F_{A0}X$. [Lecture 4.pdf, slides 17–18]

### $\delta$ and $\varepsilon$
$$\delta = \frac{d}{a} + \frac{c}{a} - \frac{b}{a} - 1,\qquad \varepsilon = \left(\frac{d}{a} + \frac{c}{a} - \frac{b}{a} - 1\right)\frac{N_{A0}}{N_{T0}} = y_{A0}\delta$$
| Symbol | Meaning | Unit |
|---|---|---|
| $y_{A0}$ | inlet mole fraction of A (inerts included in the total) | – |
[Lecture 4.pdf, slide 19]

### Concentration in a gas flow system
$$C_j = \frac{F_j}{v} = \frac{C_{A0}(\Theta_j + \nu_jX)}{1+\varepsilon X}\frac{T_0}{T}\frac{P}{P_0}$$
$$C_A = \frac{C_{A0}(1-X)}{1+\varepsilon X}\frac{T_0}{T}\frac{P}{P_0},\qquad C_B = \frac{C_{A0}(\Theta_B - \frac{b}{a}X)}{1+\varepsilon X}\frac{T_0}{T}\frac{P}{P_0}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $\nu_j$ | stoichiometric number ($-1$, $-b/a$, $c/a$, $d/a$) | – |
| $C_{A0}$ | $y_{A0}P_0/(RT_0)$ | mol/dm³ |
Isothermal and no pressure drop: the $T$ and $P$ ratios equal 1. Liquid: $\varepsilon = 0$. [Lecture 4.pdf, slides 20–21; Lecture 5.pdf, slide 4; Lecture 14.pdf, slide 12]

### Gas batch reactor volume
$$V = V_0\frac{N_T}{N_{T0}}\frac{P_0}{P}\frac{T}{T_0}$$
At constant $V$ (rigid vessel), $C_A = C_{A0}(1-X)$; at constant $P$ and $T$, $V = V_0(1+\varepsilon X)$. [Lecture 4.pdf, slide 23]

### First-order, isothermal gas PFR
$$k\tau = (1+\varepsilon)\ln\frac{1}{1-X} - \varepsilon X$$
[Lecture 5.pdf, slide 13]

### Second-order ($-r_A = kC_A^2$), isothermal gas PFR
$$kC_{A0}\tau = 2\varepsilon(1+\varepsilon)\ln(1-X) + \varepsilon^2X + \frac{(1+\varepsilon)^2X}{1-X}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $\tau$ | $V/v_0$, based on the inlet flow | s |
[Lecture 5.pdf, slides 13, 27]

### First-order, isothermal gas CSTR
$$V = \frac{F_{A0}X}{-r_A} = \frac{v_0X(1+\varepsilon X)}{k(1-X)}$$
Follows from $C_A = C_{A0}(1-X)/(1+\varepsilon X)$ at the exit. [2017H Solution DEC.pdf, p. 1; 2023H Exam solution.pdf, p. 1]

### Flow equilibrium conversion, $2A \rightleftharpoons B$, pure A, isothermal and isobaric
$$\frac{X_e(1+\varepsilon X_e)}{(1-X_e)^2} = 2K_CC_{A0},\qquad \varepsilon = -\tfrac12$$
[Lecture 4.pdf, slides 34–36]

## Worked example
**H2025 P1: gas-phase $A + B \to C$, CSTR and PFR for $X = 0.60$** [2025H Exam.pdf, p. 1; 2025H Exam solution.pdf, p. 1]
Given: isothermal, no $\Delta P$; $C_{A0} = 1.0$ mol/L; $C_{B0} = 5.0$ mol/L; $T = 600$ K; $P = 10$ bar; $\phi_0 = 0.50$ L/s; $-r_A = kC_AC_B$ with $k = 0.20$ L/(mol·s).
1. $\Theta_B = C_{B0}/C_{A0} = 5$. $\delta = 1 - 1 - 1 = -1$. $y_{A0} = 1/(1+5) = 1/6$, so $\varepsilon = y_{A0}\delta = -1/6$.
2. **(1) Concentrations**: $C_A = C_{A0}\dfrac{1-X}{1+\varepsilon X}$, $C_B = C_{A0}\dfrac{\Theta_B - X}{1+\varepsilon X}$. With numbers: $C_A = \dfrac{1-X}{1-X/6}$, $C_B = \dfrac{5-X}{1-X/6}$.
3. The solution then treats B as being in excess, $C_B \approx C_{B0} = 5$ mol/L, giving a pseudo-first-order rate $-r_A \approx kC_{B0}C_A$.
4. **(2) CSTR**: at the exit, $1 + \varepsilon X = 1 - 0.6/6 = 0.9$, so $C_{A,\text{out}} = 0.4/0.9 = 0.4444$ mol/L.
5. $-r_A = 0.20\cdot 5\cdot 0.4444 = 0.4444$ mol/(L·s); $F_{A0} = \phi_0C_{A0} = 0.50$ mol/s.
6. $V_\text{CSTR} = \dfrac{F_{A0}X}{-r_A} = \dfrac{0.50\cdot 0.60}{0.4444} \approx 0.675$ L.
7. **(3) PFR**: $V = \dfrac{F_{A0}}{kC_{B0}C_{A0}}\displaystyle\int_0^X\frac{1+\varepsilon x}{1-x}dx = \dfrac{F_{A0}}{kC_{B0}C_{A0}}\left[(1+\varepsilon)\ln\frac{1}{1-X} - \varepsilon X\right]$.
8. Numbers: $kC_{B0}C_{A0} = 1$; $(1+\varepsilon) = 5/6$; $\ln(1/0.4) = 0.91629$.
9. $V_\text{PFR} = 0.5\left[\tfrac56\cdot 0.91629 + \tfrac16\cdot 0.6\right] = 0.5(0.7636 + 0.1000) \approx 0.432$ L.

## Faded example
**H2017 P1: gas-phase $A \to B + C$, first order, CSTR vs PFR for 85 %** [2017H Exam  DEC.pdf, p. 4; 2017H Solution DEC.pdf, pp. 1–2]
Given: isothermal at 500 K, no $\Delta P$; $v_0 = 2$ dm³/min; $C_{A0} = 1$ M (pure A); $k = 0.307$ min⁻¹ at 500 K (from page 04); $X = 0.85$.
1. **(try)** Find $\delta$, $y_{A0}$ and $\varepsilon$.
   → $\delta = 1 + 1 - 1 = 1$, $y_{A0} = 1$, so $\varepsilon = 1$.
2. **(try)** Write $-r_A$ in terms of $X$.
   → $-r_A = kC_A = kC_{A0}\dfrac{1-X}{1+X}$.
3. **(try)** CSTR volume.
   → $V = \dfrac{F_{A0}X}{-r_A} = \dfrac{v_0X(1+X)}{k(1-X)} = \dfrac{2\cdot 0.85\cdot 1.85}{0.307\cdot 0.15} \approx 68$ dm³.
4. **(try)** PFR volume, using $k\tau = (1+\varepsilon)\ln\frac{1}{1-X} - \varepsilon X$.
   → $V = \dfrac{v_0}{k}\left[2\ln\frac{1}{0.15} - 0.85\right] = \dfrac{2}{0.307}(3.794 - 0.85) \approx 19$ dm³.
5. Compare: without the $\varepsilon$ correction (liquid formulas), the CSTR would be $2\cdot 0.85/(0.307\cdot 0.15) \approx 37$ dm³. Ignoring the expansion underestimates the volume by almost half.

## Exam traps
- **$y_{A0}$ counts everything in the feed**: inerts and excess reactants included. H2025 has $\varepsilon = (1/6)(-1)$ because B is 5/6 of the feed, not $\varepsilon = \delta = -1$. [2025H Exam solution.pdf, p. 1; Lecture 4.pdf, slide 19]
- **Constant-volume gas batch has no $(1+\varepsilon X)$**: a rigid vessel keeps $V = V_0$, so $C_A = C_{A0}(1-X)$ and the *pressure* changes instead. Use $(1+\varepsilon X)$ for flow reactors and constant-pressure batches. [Lecture 6.pdf, slides 8–9; Lecture 4.pdf, slide 23]
- **Integration error in Lecture 5, slide 30**: it states $\frac{1}{1-X} = kC_{A0}t$ for $\int_0^X dX/(1-X)^2$. The correct result is $\frac{X}{1-X} = kC_{A0}t$, as given in [Lecture 6.pdf, slide 12]. The quoted $t = 155$ s (for $X = 0.9$, $kC_{A0} = 0.058$ s⁻¹) only follows from the corrected form. [Lecture 5.pdf, slide 30; Lecture 6.pdf, slides 10–12]
- **Unstated excess-reactant approximation**: the H2025 solution sets $C_B \approx C_{B0} = 5$, which drops both $-X$ and $(1+\varepsilon X)$. At $X = 0.6$ the exact value is $C_B = 4.4/0.9 = 4.89$ mol/L, about 2 % off. State the assumption if you use it. [2025H Exam solution.pdf, p. 1]
- **Same data, different answer**: H2023 P1 (gas, $A \to 2B$, $\varepsilon = 1$) gives $k = 0.24$ s⁻¹ where H2018 P1 (no volume change) gives 0.15 s⁻¹. [2023H Exam solution.pdf, p. 1; 2018H Solution DEC.pdf, p. 1]
- **Equilibrium also shifts with $\varepsilon$**: for $2A \rightleftharpoons B$ the flow value ($X_{ef} = 0.757$) differs from the batch value ($X_{eb} = 0.703$) at the same $K_C$ and $C_{A0}$. [Lecture 4.pdf, slide 36]
- **H2025 P1 wording**: the problem calls the reaction "reversible" but gives an irreversible rate law, and the solution treats it as irreversible. [2025H Exam.pdf, p. 1; 2025H Exam solution.pdf, p. 1]

## Past exam tasks
- H2017 P1: CSTR and PFR volume for 85 %, $A \to B + C$ gas, $\varepsilon = 1$. [2017H Exam  DEC.pdf, p. 4]
- H2020 P1: catalyst mass for ethanol steam reforming $C_2H_5OH + H_2O = 2CO + 4H_2$, gas feed, with and without $\Delta P$ (see 08-pbr-pressure-drop). [2020H Exam_EngBokmålNynorsk.pdf, p. 1]
- H2022 1c: same reaction as 1a, now gas phase at 473 K in a CSTR ($\varepsilon = y_{A0}\cdot 1$). [2022H Exam.pdf, p. 3; 2022H Exam solution.pdf, p. 2]
- H2023 P1a–d: recycle reactor, $A \to 2B$ gas, $\varepsilon = 1$. [2023H Exam.pdf, p. 5]
- H2024 2(d)–(e): define $\delta$; compute it for $A \to B$, $2A \to B$, $A \to 2B$; match each to a $v/v_0$ vs $V$ curve. [2024H Exam.pdf, pp. 14–15]
- H2025 P1.1–3: $C_A(X)$, $C_B(X)$ with $\varepsilon = -1/6$; CSTR and PFR for $X = 0.6$. P6 Q6: what $\varepsilon$ depends on. [2025H Exam.pdf, pp. 1, 4]

## Test yourself
**Q:** H2024 2(d): give $\delta$ for $A \to B$, $2A \to B$ and $A \to 2B$, and which $v/v_0$ curve each gives in a PFR.
**A:** 0 (flat at 1), $-\tfrac12$ (falling towards 0.5), $+1$ (rising towards 2). [2024H Exam solution.pdf, p. 7]

**Q:** Lecture 5 NOCl example: $2A \to 2B + C$, pure A, gas PFR, $-r_A = kC_A^2$, $k = 0.29$ dm³/(mol·s), $C_{A0} = 0.2$ mol/L, $v_0 = 10$ dm³/s, $X = 0.9$. Find $\varepsilon$, $\tau$ and $V$.
**A:** $\varepsilon = 1\cdot(1 + \tfrac12 - 1) = \tfrac12$. $kC_{A0}\tau = 17.02$, so $\tau = 17.02/0.058 \approx 294$ s and $V \approx 2940$ L. [Lecture 5.pdf, slides 25–27]

**Q:** Why is $X_{ef}$ larger than $X_{eb}$ for $2A \rightleftharpoons B$?
**A:** In the flow reactor at constant $P$ the gas contracts ($\varepsilon = -\tfrac12$), which raises the concentrations. For a reaction with fewer moles on the product side this favours conversion. Mathematically, the extra factor $(1+\varepsilon X_e)$ appears in the equilibrium relation. [Lecture 4.pdf, slides 34–36]

**Q:** For a gas-phase reaction in a constant-volume batch reactor, which form is correct: $C_A = C_{A0}(1-X)$ or $C_A = C_{A0}(1-X)/(1+\varepsilon X)$?
**A:** $C_A = C_{A0}(1-X)$, since $V = V_0$. [Lecture 6.pdf, slide 9]

**Q:** Exercise 2(b): $2N_2O \to 2N_2 + O_2$ in a batch at constant $P = 1$ atm, pure N₂O. What is $\varepsilon$, and how does the volume change?
**A:** $\delta = 1 + \tfrac12 - 1 = \tfrac12$ and $y_{A0} = 1$, so $\varepsilon = \tfrac12$ and $V = V_0(1 + \tfrac12X)$. (Derived from [Lecture 4.pdf, slides 19, 23]; the exercise has no solution in the files.) [TKP4110 Exercise 2 2026-1.pdf, p. 1]

## Sources
- [Lecture 4.pdf, slides 17–23, 30–36]
- [Lecture 5.pdf, slides 4, 6–7, 13, 25–30]
- [Lecture 6.pdf, slides 5, 7–12]
- [Lecture 14.pdf, slides 11–12]
- [TKP4110 Exercise 2 2026-1.pdf, p. 1]
- [2017H Exam  DEC.pdf, p. 4]; [2017H Solution DEC.pdf, pp. 1–2]
- [2018H Solution DEC.pdf, p. 1]; [2023H Exam solution.pdf, p. 1]
- [2020H Exam_EngBokmålNynorsk.pdf, p. 1]; [2022H Exam.pdf, p. 3]; [2022H Exam solution.pdf, p. 2]
- [2024H Exam.pdf, pp. 14–15]; [2024H Exam solution.pdf, p. 7]
- [2025H Exam.pdf, pp. 1, 4]; [2025H Exam solution.pdf, pp. 1, 10]
