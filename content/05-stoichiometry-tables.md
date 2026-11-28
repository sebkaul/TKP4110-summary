---
slug: 05-stoichiometry-tables
title: Stoichiometry tables and constant-density concentrations
topic: rate-laws-stoichiometry
exam_weight: high
exam_weight_note: "C_j(X) from a stoichiometric table is needed on 7 of 8 exams (all but H2018/H2023 P1's trivial A→B); explicitly asked in H2025 P1.1 and P4.1"
builds_on: [02-design-equations-conversion, 04-rate-laws-arrhenius]
used_in: [06-gas-phase-volume-change-equilibrium, 07-isothermal-design-algorithm, 14-multiple-reactions-net-rates, 20-adiabatic-equilibrium-conversion, 09-semibatch-reactors, 19-energy-balance-enthalpy]
sources: ["Lecture 4.pdf", "Lecture 5.pdf", "Lecture 14.pdf", "2024H Exam.pdf", "2024H Exam solution.pdf", "2016H Eksamen.pdf", "2016H Løsning.pdf", "2022H Exam solution.pdf", "2025H Exam.pdf"]
---

## Pretest
**Q:** For $A + \frac{b}{a}B \to \frac{c}{a}C + \frac{d}{a}D$, what is $N_B$ after conversion $X$ of A?
**A:** $N_B = N_{A0}\left(\Theta_B - \frac{b}{a}X\right)$ with $\Theta_B = N_{B0}/N_{A0}$. [Lecture 4.pdf, slide 10]

**Q:** What does $\delta$ measure?
**A:** The change in the total number of moles per mole of A reacted: $\delta = \frac{d}{a} + \frac{c}{a} - \frac{b}{a} - 1$. [Lecture 4.pdf, slides 13, 19]

**Q:** When can you write $C_A = C_{A0}(1-X)$ for a batch reactor?
**A:** When the volume is constant, $V = V_0$: a liquid-phase reaction, or a gas-phase reaction in a rigid (e.g. steel) batch reactor. [Lecture 4.pdf, slide 14]

## Mental model
The rate law is written in concentrations, but the design equations are written in conversion. The stoichiometric table is the bridge between the two. [Lecture 4.pdf, slides 8–9] Pick the limiting reactant A as the basis. Every other species then changes by its coefficient (divided by $a$) times $N_{A0}X$ (batch) or $F_{A0}X$ (flow). Products are added, reactants subtracted, inerts unchanged. [Lecture 4.pdf, slides 10, 15] Dividing moles by volume (or flows by volumetric flow) gives concentrations. If the density does not change (liquids, rigid batch), $V = V_0$ and $v = v_0$, so every $C_j$ is a simple linear function of $X$. [Lecture 4.pdf, slides 14, 16] Combining $C_j(X)$ with the rate law gives $-r_A = f(X)$, which is exactly what the design equations and the Levenspiel plot need. [Lecture 4.pdf, slides 8, 22]

## Concepts and definitions
- **Three-step route to $-r_A = f(X)$**: (1) rate law $-r_A = g(C_i)$; (2) stoichiometry $C_i = h(X)$; (3) combine. [Lecture 4.pdf, slide 8]
- **Basis**: write the reaction per mole of A, $A + \frac{b}{a}B \to \frac{c}{a}C + \frac{d}{a}D$, with A the limiting reactant. [Lecture 4.pdf, slide 9]
- **$\Theta_i$**: ratio of the initial amount of species $i$ to that of A, $\Theta_i = \dfrac{N_{i0}}{N_{A0}} = \dfrac{C_{i0}v_0}{C_{A0}v_0} = \dfrac{C_{i0}}{C_{A0}} = \dfrac{y_{i0}}{y_{A0}}$ (same with $F$ for flow). [Lecture 4.pdf, slides 13, 15]
- **$\delta$**: change in total number of moles per mole of A reacted, $\delta = \frac{d}{a} + \frac{c}{a} - \frac{b}{a} - 1$. [Lecture 4.pdf, slides 13, 19]
- **Total moles / total flow**: $N_T = N_{T0} + \delta N_{A0}X$; $F_T = F_{T0} + \delta F_{A0}X$. [Lecture 4.pdf, slides 10, 15, 18]
- **Batch concentration**: $C_j = N_j/V$. [Lecture 4.pdf, slide 14]
- **Flow concentration**: $C_A = F_A/v$. [Lecture 4.pdf, slides 15–16]
- **Constant volume**: liquid phase, or gas phase in a rigid batch reactor, gives $V = V_0$. [Lecture 4.pdf, slide 14]
- **Liquid-phase flow**: $v = v_0$. [Lecture 4.pdf, slide 16]
- **$\varepsilon$ (preview)**: $\varepsilon = y_{A0}\delta$ = change in total moles for complete conversion per total moles fed. Used when the density changes (see 06-gas-phase-volume-change-equilibrium). [Lecture 4.pdf, slide 19]
- **Equilibrium conversion $X_e$**: the conversion at which the net rate is zero, $-r_A = 0$. In a constant-volume batch it is written $X_{eb}$. [Lecture 4.pdf, slides 25–29]

## Visuals
- **Stoichiometric table (batch and flow)** · table-as-picture, interactive [Lecture 4.pdf, slides 10, 15; Lecture 14.pdf, slide 10]
  - Columns: Species | Symbol | Initial (feed) | Change | Remaining (effluent). Rows A, B, C, D, Inert, Total.
  - A: $N_{A0}$ | $-N_{A0}X$ | $N_{A0}(1-X)$. B: $N_{A0}\Theta_B$ | $-\frac{b}{a}N_{A0}X$ | $N_{A0}(\Theta_B - \frac{b}{a}X)$. C: $N_{A0}\Theta_C$ | $+\frac{c}{a}N_{A0}X$ | $N_{A0}(\Theta_C + \frac{c}{a}X)$. D likewise with $d$. Inert: $N_{A0}\Theta_I$ | — | $N_{A0}\Theta_I$. Total: $N_{T0}$ | | $N_{T0} + \delta N_{A0}X$.
  - Toggle Batch/Flow to swap $N$ for $F$ and the column headers to "Reactor feed / Change / Reactor effluent".
  - Colour reactant changes red (minus) and product changes green (plus).
- **Decision tree: how to write $C_B$** · flowchart [Lecture 4.pdf, slide 23]
  - Top: $A + \frac{b}{a}B \to \frac{c}{a}C + \frac{d}{a}D$. Split into Liquid phase and Gas phase.
  - Liquid → Flow ($C_B = F_B/v$, $v = v_0$) or Batch ($C_B = N_B/V$, $V = V_0$) → both end in $C_B = C_{A0}(\Theta_B - \frac{b}{a}X)$.
  - Gas → Batch ($V = V_0\frac{N_T}{N_{T0}}\frac{P_0}{P}\frac{T}{T_0}$) or Flow ($v = v_0\frac{F_T}{F_{T0}}\frac{P_0}{P}\frac{T}{T_0}$). Constant-volume gas batch joins the liquid branch. Otherwise follow "no phase change" → $v = v_0(1+\varepsilon X)\frac{P_0}{P}\frac{T}{T_0}$ → isothermal → no pressure drop → $C_B = \dfrac{C_{A0}(\Theta_B - \frac{b}{a}X)}{1+\varepsilon X}$.
  - Side box: $\varepsilon = y_{A0}\delta$, $\delta = \frac{d}{a} + \frac{c}{a} - \frac{b}{a} - 1$, $C_{T0} = P_0/RT_0$, $C_{A0} = y_{A0}C_{T0}$.
  - Highlight the left (constant-density) path, which is this page; grey out the gas path (page 06).
- **Moles vs conversion for $2A \rightleftharpoons B$** · plot [Lecture 4.pdf, slides 27–28]
  - x-axis: $X$ (–), 0–1. y-axis: moles per $N_{A0}$ (–), 0–1.
  - Lines: $N_A/N_{A0} = 1-X$ (falling), $N_B/N_{A0} = X/2$ (rising), $N_T/N_{A0} = 1 - X/2$ (falling slowly; $\delta = -\tfrac12$).
  - Vertical dashed line at $X_{eb} = 0.703$ (for $K_C = 20$ dm³/mol, $C_{A0} = 0.2$ mol/dm³) labelled "equilibrium".
- **Interactive plot**: equilibrium conversion $X_{eb}$ for $2A \rightleftharpoons B$ in a constant-volume batch, from $\dfrac{X_e}{(1-X_e)^2} = 2K_CC_{A0}$. Sliders: $K_C$ from 1 to 100 dm³/mol (default 20) and $C_{A0}$ from 0.05 to 1 mol/dm³ (default 0.2). Show $X_{eb}$ and the root on a plot of $X/(1-X)^2$ vs $X$ with a horizontal line at $2K_CC_{A0}$. [Lecture 4.pdf, slides 25–29]

## Equations

### Batch stoichiometric table (per mole A)
$$N_A = N_{A0}(1-X),\quad N_B = N_{A0}\left(\Theta_B - \tfrac{b}{a}X\right),\quad N_C = N_{A0}\left(\Theta_C + \tfrac{c}{a}X\right),\quad N_D = N_{A0}\left(\Theta_D + \tfrac{d}{a}X\right),\quad N_I = N_{A0}\Theta_I$$
$$N_T = N_{T0} + \delta N_{A0}X$$
| Symbol | Meaning | Unit |
|---|---|---|
| $N_{j0}$, $N_j$ | initial / remaining moles of $j$ | mol |
| $\Theta_j$ | $N_{j0}/N_{A0}$ | – |
| $a,b,c,d$ | stoichiometric coefficients | – |
| $\delta$ | change in total moles per mole A reacted | – |
[Lecture 4.pdf, slides 10–13]

### Flow stoichiometric table
$$F_A = F_{A0}(1-X),\quad F_B = F_{A0}\left(\Theta_B - \tfrac{b}{a}X\right),\quad F_C = F_{A0}\left(\Theta_C + \tfrac{c}{a}X\right),\quad F_D = F_{A0}\left(\Theta_D + \tfrac{d}{a}X\right),\quad F_I = F_{A0}\Theta_I$$
$$F_T = F_{T0} + \delta F_{A0}X$$
| Symbol | Meaning | Unit |
|---|---|---|
| $F_{j0}$, $F_j$ | feed / effluent molar flow of $j$ | mol/s |
[Lecture 4.pdf, slide 15; Lecture 14.pdf, slide 10]

### Definitions of $\Theta$ and $\delta$
$$\Theta_i = \frac{N_{i0}}{N_{A0}} = \frac{F_{i0}}{F_{A0}} = \frac{C_{i0}}{C_{A0}} = \frac{y_{i0}}{y_{A0}},\qquad \delta = \frac{d}{a} + \frac{c}{a} - \frac{b}{a} - 1$$
| Symbol | Meaning | Unit |
|---|---|---|
| $y_{i0}$ | inlet mole fraction of $i$ | – |
[Lecture 4.pdf, slides 13, 15, 19]

### Constant-density concentrations (liquid, or rigid gas batch)
$$C_A = C_{A0}(1-X),\qquad C_B = C_{A0}\left(\Theta_B - \tfrac{b}{a}X\right),\qquad C_C = C_{A0}\left(\Theta_C + \tfrac{c}{a}X\right)\ \text{etc.}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $C_{A0}$ | initial / inlet concentration of A | mol/dm³ |
Valid when $V = V_0$ (batch) or $v = v_0$ (flow). [Lecture 4.pdf, slides 14, 16]

### Equilibrium conversion, constant-volume batch, $2A \rightleftharpoons B$
$$-r_A = k_A\left[C_A^2 - \frac{C_B}{K_C}\right] = 0 \;\Rightarrow\; K_C = \frac{C_{Be}}{C_{Ae}^2} = \frac{X_e}{2C_{A0}(1-X_e)^2}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $K_C$ | equilibrium constant (concentration basis), $k_A/k_B$ | dm³/mol |
| $X_e$ ($X_{eb}$) | equilibrium conversion in the batch | – |
[Lecture 4.pdf, slides 25–29]

## Worked example
**Equilibrium conversion of $2A \rightleftharpoons B$ in a constant-volume batch reactor** [Lecture 4.pdf, slides 25–29]
Given: elementary, $K_C = 20$ dm³/mol, $C_{A0} = 0.2$ mol/dm³, pure A initially.
1. Mole balance: $\dfrac{dX}{dt} = \dfrac{-r_AV}{N_{A0}}$. [slide 26]
2. Rate law: $-r_A = k_AC_A^2 - k_BC_B = k_A\left[C_A^2 - C_B/K_C\right]$ with $K_C = k_A/k_B$. [slide 26]
3. Per mole of A: $A \to \tfrac12 B$. Table: A: $N_{A0} \to N_{A0}(1-X)$; B: $0 \to N_{A0}X/2$; total: $N_{T0} = N_{A0} \to N_T = N_{A0} - N_{A0}X/2$. [slides 27–28]
4. Constant volume ($V = V_0$): $C_A = C_{A0}(1-X)$ and $C_B = C_{A0}X/2$. [slides 27–28]
5. At equilibrium $-r_A = 0$: $K_C = \dfrac{C_{Be}}{C_{Ae}^2} = \dfrac{C_{A0}X_e/2}{[C_{A0}(1-X_e)]^2} = \dfrac{X_e}{2C_{A0}(1-X_e)^2}$. [slide 29]
6. Rearrange: $\dfrac{X_e}{(1-X_e)^2} = 2K_CC_{A0} = 2\cdot 20\cdot 0.2 = 8$. [slide 29]
7. Solve the quadratic $8X_e^2 - 17X_e + 8 = 0$ and take the root below 1: $X_{eb} = 0.703$. [slide 29]

## Faded example
**H2024 1(a): equilibrium conversion of $A + B \rightleftharpoons 2C$ in a liquid CSTR, equimolar feed** [2024H Exam.pdf, p. 3; 2024H Exam solution.pdf, p. 2]
Given: liquid phase, $C_{A0} = C_{B0} = 1$ mol/L, no C in the feed, $K_C(298\text{ K}) = 10^{-2}$.
1. Rate law: $-r_A = k_1C_AC_B - k_{-1}C_C^2 = k_1\left[C_AC_B - C_C^2/K_C\right]$.
2. **(try)** Build the table and write $C_A$, $C_B$, $C_C$ in terms of $X$. ($\Theta_B$ = ? $\delta$ = ?)
   → $\Theta_B = 1$, $\delta = 2 - 1 - 1 = 0$; liquid so $v = v_0$: $C_A = C_{A0}(1-X)$, $C_B = C_{A0}(1-X)$, $C_C = 2C_{A0}X$.
3. **(try)** Set $-r_A = 0$ and simplify.
   → $K_CC_{A0}^2(1-X)^2 = 4C_{A0}^2X^2 \;\Rightarrow\; K_C(1-X)^2 = 4X^2$.
4. **(try)** Solve for the physically meaningful root ($0 \le X \le 1$).
   → $X^2(4-K_C) + 2K_CX - K_C = 0$ gives $X_{MB} = X_{e} = \dfrac{-K_C + 2\sqrt{K_C}}{4 - K_C}$.
5. At 298 K: $X_e = \dfrac{-0.01 + 0.2}{3.99} \approx 0.048$. (The temperature dependence of $K_C$ via van't Hoff is on 20-adiabatic-equilibrium-conversion.)

## Exam traps
- **A must be the limiting reactant**: if not, $\Theta_B - \frac{b}{a}X$ turns negative before $X = 1$. [Lecture 4.pdf, slide 9]
- **Divide by $a$ first**: the changes are $\frac{b}{a}$, $\frac{c}{a}$, $\frac{d}{a}$ times $N_{A0}X$, not $b$, $c$, $d$. E.g. for $2A \rightleftharpoons C + D$, $C_C = C_{A0}X/2$. [Lecture 4.pdf, slide 10; 2016H Løsning.pdf, p. 1]
- **Inerts and products in the feed**: inerts count in $N_{T0}$ (and in $y_{A0}$) but never change; products already in the feed give $\Theta_C \ne 0$. [Lecture 4.pdf, slides 10, 15]
- **Constant density only applies to liquids and rigid batch reactors**: a gas batch at *constant pressure* changes volume. Exercise 2 asks both cases (a: constant V, b: constant P) for $2N_2O \to 2N_2 + O_2$. [Lecture 4.pdf, slide 14; TKP4110 Exercise 2 2026-1.pdf, p. 1]
- **Quiz on Lecture 4, slide 24**: is $C_A = F_A/v = C_{A0}(1-X)$ valid for $A + B \to C + D$ in liquid only, gas only, or both? The slide gives no answer. Here $\delta = 0$, so $\varepsilon = 0$ and $v = v_0$ also in an isothermal gas flow without pressure drop, so it is valid for both under those conditions (reasoned from [Lecture 4.pdf, slides 18–19]).
- **Typo in the H2024 solution**: it writes "$C_C = 2C_{C0}(1+X)$" before using the correct $C_C = 2C_{A0}X$. [2024H Exam solution.pdf, p. 2]
- **Excess reactant**: $C_B \approx C_{B0}$ only when $\Theta_B \gg X$. [Lecture 5.pdf, slide 18; 2022H Exam solution.pdf, p. 1]

## Past exam tasks
- H2016 P1.1: equilibrium conversion of $2A \rightleftharpoons C + D$ (liquid CSTR), $C_C = C_D = C_{A0}X/2$, giving $X_e = 0.8888$. [2016H Eksamen.pdf, p. 3; 2016H Løsning.pdf, p. 1]
- H2022 1a: $C_B = C_{A0}(\theta - X)$ with $\theta = 15$. 2a: $A + B \rightleftharpoons 2C$, $\delta = 0$, $\varepsilon = 0$. [2022H Exam solution.pdf, pp. 1–3]
- H2024 1(a): $X_{MB}$ for $A + B \rightleftharpoons 2C$, liquid, equimolar. [2024H Exam.pdf, p. 3]
- H2025 P1.1: derive $C_A(X)$ and $C_B(X)$ for $A + B \to C$, gas phase (with $\varepsilon$, see page 06). [2025H Exam.pdf, p. 1]
- H2025 P4.1: expression for $X_{eq}$ as a function of $K_c$ for $2A \rightleftharpoons B + C$ (liquid). [2025H Exam.pdf, p. 2]

## Test yourself
**Q:** For $2A + B \to 3C$ in a liquid flow reactor with $\Theta_B = 2$, write $C_B$ and $C_C$ in terms of $X$.
**A:** Per mole A: $A + \tfrac12 B \to \tfrac32 C$. So $C_B = C_{A0}(2 - \tfrac12 X)$ and $C_C = \tfrac32 C_{A0}X$. [Lecture 4.pdf, slides 10, 16]

**Q:** Compute $\delta$ for $2N_2O \to 2N_2 + O_2$.
**A:** Per mole N₂O: $N_2O \to N_2 + \tfrac12 O_2$, so $\delta = 1 + \tfrac12 - 1 = \tfrac12$. [Lecture 4.pdf, slide 19; TKP4110 Exercise 2 2026-1.pdf, p. 1]

**Q:** Why does the table use $\Theta_i = y_{i0}/y_{A0}$ as well as $C_{i0}/C_{A0}$?
**A:** They are the same ratio; mole fractions are convenient for gas feeds, concentrations for liquids. [Lecture 4.pdf, slides 13, 15]

**Q:** $2A \rightleftharpoons B$, constant-volume batch, $2K_CC_{A0} = 8$. What is $X_{eb}$?
**A:** Solve $X/(1-X)^2 = 8$, which gives $X_{eb} = 0.703$. [Lecture 4.pdf, slide 29]

**Q:** H2016 P1: $2A \rightleftharpoons C + D$, $K_C = 16$. Write the equilibrium condition in terms of $X$.
**A:** $C_{A0}^2(1-X)^2 = C_{A0}^2X^2/64$ (since $C_CC_D/K_C = (C_{A0}X/2)^2/16$), so $1 - X = X/8$ and $X_e = 0.8888$. [2016H Løsning.pdf, p. 1]

## Sources
- [Lecture 4.pdf, slides 8–16, 19, 23–29]
- [Lecture 5.pdf, slide 18]
- [Lecture 14.pdf, slide 10]
- [TKP4110 Exercise 2 2026-1.pdf, p. 1]
- [2016H Eksamen.pdf, p. 3]; [2016H Løsning.pdf, p. 1]
- [2022H Exam solution.pdf, pp. 1–3]
- [2024H Exam.pdf, p. 3]; [2024H Exam solution.pdf, p. 2]
- [2025H Exam.pdf, pp. 1–2]
