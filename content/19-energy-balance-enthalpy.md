---
slug: 19-energy-balance-enthalpy
title: Steady-state energy balance and reaction enthalpy
topic: non-isothermal-design
exam_weight: high
exam_weight_note: "the steady-state energy balance is needed on 8 of 8 exams (non-isothermal CSTR or adiabatic task every year); MC H2025 Q11"
builds_on: [01-mole-balances-ideal-reactors, 05-stoichiometry-tables, 04-rate-laws-arrhenius]
used_in: [20-adiabatic-equilibrium-conversion, 21-interstage-cooling-converters, 22-pfr-heat-exchange, 23-cstr-energy-balance, 24-multiple-steady-states, 25-multiple-reactions-heat-effects]
sources: ["Lecture 15 Chapter 11 non-isothemal reactor design.pdf", "Lecture 16 Chapter 11 non-isothemal reactor design.pdf", "TKP4110 Exercise 8 2026.pdf", "2025H Exam.pdf", "2025H Exam solution.pdf"]
---

## Pretest
**Q:** In the energy balance $\Delta E = Q - W$, what sign convention is used for $W$?
**A:** $W$ is the work done *by* the system on the surroundings, hence the minus sign. [Lecture 15 Chapter 11 non-isothemal reactor design.pdf, slide 18; Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 4]

**Q:** At which temperature is $\Delta H_{rx}(T)$ evaluated in the steady-state balance?
**A:** At $T$, normally the exit temperature. [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slides 8, 10]

**Q:** In an adiabatic reactor, what primarily causes the temperature change?
**A:** The reaction enthalpy. [2025H Exam solution.pdf, p. 11, Q11]

## Mental model
Up to now the reactors were isothermal: whatever heat the reaction released or absorbed was assumed to be carried away or supplied. [Lecture 15 Chapter 11 non-isothemal reactor design.pdf, slide 17] Temperature matters because $k$, $K_{eq}$ and gas concentrations all depend on it. To know $T$ you need a second balance, on energy, alongside the mole balance. [Lecture 15 Chapter 11 non-isothemal reactor design.pdf, slide 16; Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 3] The energy balance is the first law for an open system: heat added, minus shaft work, plus the enthalpy carried in by the streams, minus that carried out, equals accumulation. [Lecture 15 Chapter 11 non-isothemal reactor design.pdf, slides 18–20] Writing the outlet flows with conversion splits the enthalpy difference into two parts. One is the sensible heat needed to bring the feed from $T_0$ to $T$. The other is the heat released by the reaction, $\Delta H_{rx}F_{A0}X$. [Lecture 15 Chapter 11 non-isothemal reactor design.pdf, slides 21–22; Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 8] With constant heat capacities this becomes a simple algebraic link between $T$ and $X$. For an adiabatic reactor it is a straight line: exothermic heats up as $X$ rises, endothermic cools down. [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slides 11–14]

## Concepts and definitions
- **Two questions of reaction engineering**: what change is possible (thermodynamics: equilibrium) and how fast (kinetics: rate constant). [Lecture 15 Chapter 11 non-isothemal reactor design.pdf, slide 4]
- **Temperature dependencies in the rate equation**: the rate constant $k(T)$ (Arrhenius), the equilibrium constant $K_{eq}(T)$ (van't Hoff, with assumptions), and gas concentrations through $T_0/T$. [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 3]
- **First law, open system**: $\frac{d\hat E_\text{sys}}{dt} = \dot Q - \dot W + F_\text{in}E_\text{in} - F_\text{out}E_\text{out}$. [Lecture 15 Chapter 11 non-isothemal reactor design.pdf, slide 18]
- **Work split**: shaft work $\dot W_s$ (e.g. stirring (−) or turbine (+)) and flow work $-\sum F_iV_iP|_\text{in} + \sum F_iV_iP|_\text{out}$, the work needed to get mass in and out; $V_i$ is the molar volume. [Lecture 15 Chapter 11 non-isothemal reactor design.pdf, slide 19; Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 5]
- **$E_i \approx U_i$**: kinetic and potential energies are normally negligible in a reactor context. [Lecture 15 Chapter 11 non-isothemal reactor design.pdf, slide 19]
- **Enthalpy**: a state function, $H = U + PV$. [Lecture 15 Chapter 11 non-isothemal reactor design.pdf, slide 20; Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 6]
- **Inerts** contribute to the energy balance through their inflow ($H_{I0}F_{I0}$) and outflow ($H_IF_I$). [Lecture 15 Chapter 11 non-isothemal reactor design.pdf, slide 21]
- **$E_\text{in} - E_\text{out}$** accounts for the thermal energy of the streams, composition changes due to conversion, and the heat released or consumed by reaction. [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 8]
- **Reaction enthalpy**: $\Delta H_{rx}(T) = \frac{d}{a}H_D + \frac{c}{a}H_C - \frac{b}{a}H_B - H_A$, in J per mol A reacted. [Lecture 15 Chapter 11 non-isothemal reactor design.pdf, slide 22; Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slides 8, 10]
- **Species enthalpy**: $H_i(T) = H_i^0(T_\text{Ref}) + \Delta H_{Q,i}$, where $H_i^0$ is the enthalpy of formation at the reference temperature and $\Delta H_{Q,i} = \int_{T_\text{Ref}}^{T}C_{p,i}\,dT$ (no phase change). [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 10]
- **$\Delta\hat C_p$**: change in heat capacity per mole of A reacted, $\Delta\hat C_p = \frac{d}{a}C_{p,D} + \frac{c}{a}C_{p,C} - \frac{b}{a}C_{p,B} - C_{p,A}$. [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 11]
- **$X_{EB}$**: the conversion linked to the *energy* balance, as opposed to the mole balance ($X_{MB}$). [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 13]
- **Adiabatic**: $\dot Q \equiv 0$ (and $W_s$ neglected). [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slides 9, 13]

## Visuals
- **Open system for the energy balance** · process diagram [Lecture 15 Chapter 11 non-isothemal reactor design.pdf, slides 6, 18–20]
  - A reactor box. Inlet arrow "$F_{i0}$, $H_{i0}$, $T_0$"; outlet arrow "$F_i$, $H_i$, $T$". Wavy arrow in from the top "$\dot Q$ (heat added)"; shaft symbol out "$\dot W_s$ (shaft work by system)".
  - Inside: "Generation: $\Delta H_{rx}F_{A0}X$". Under it: $\dot Q - \dot W_s + \sum F_{i0}H_{i0} - \sum F_iH_i = dE/dt$, with "= 0 at steady state" highlighted.
- **Enthalpy dissection: from the inlet balance to the user-friendly form** · flowchart [Lecture 15 Chapter 11 non-isothemal reactor design.pdf, slides 21–23; Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slides 7–11]
  - Step 1: $\sum F_{i0}H_{i0} - \sum F_iH_i$. Step 2: insert $F_i = F_{A0}(\Theta_i + \nu_iX)$. Step 3: split into "$F_{A0}\sum\Theta_i(H_{i0} - H_i)$ (sensible heat of the streams)" and "$-\Delta H_{rx}(T)F_{A0}X$ (reaction)". Step 4: $H_i = H_i^0(T_R) + \tilde C_{p,i}(T - T_R)$. Step 5: the final equation (below).
  - Side note from slide 23: "If there is phase change, you have to use this one!" pointing at Step 3.
- **Adiabatic T–X lines** · plot [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 14]
  - x-axis: $T$ (K). y-axis: $X_{EB}$ (–), 0–1.
  - Line rising from $(T_0, 0)$ to the right, labelled "exothermic, $-\Delta H^0_{rx} > 0$". Mirror line rising to the left from $T_0$, labelled "endothermic".
  - Equation: $T = T_0 + \dfrac{-\Delta H^0_{rx}(T_R)X}{\sum\Theta_iC_{p,i}}$.
- **Temperature influence on real reactors** · picture reference [Lecture 15 Chapter 11 non-isothemal reactor design.pdf, slides 14–15]
  - The slide shows industrial fixed-bed reactor designs (Eigenberger & Ruppel, Ullmann's) under the question "Why are real reactors looking so complicated?".
  > GAP: the reactor drawings on slide 15 are copyrighted figures; describe them in words only. [Lecture 15 Chapter 11 non-isothemal reactor design.pdf, slide 15]
- **Interactive plot**: adiabatic temperature vs conversion, $T = T_0 + \dfrac{-\Delta H^0_{rx}X}{\sum\Theta_i\tilde C_{p,i}}$ ($\Delta\hat C_p = 0$), X from 0 to 1. Sliders: $\Delta H^0_{rx}$ from −150 to +150 kJ/mol (default +100), $\sum\Theta_i\tilde C_{p,i}$ from 50 to 300 J/(mol·K) (default 140 = 80 + 60), $T_0$ from 300 to 600 K (default 423 K). Values from H2024 P1. [2024H Exam solution.pdf, pp. 2–3]

## Equations

### Steady-state energy balance (general, flow system)
$$\dot Q - \dot W_s + \sum_{i=1}^{n}F_{i0}H_{i0} - \sum_{i=1}^{n}F_iH_i = 0$$
| Symbol | Meaning | Unit |
|---|---|---|
| $\dot Q$ | heat added to the system | J/s |
| $\dot W_s$ | shaft work done by the system | J/s |
| $F_{i0}$, $F_i$ | molar flows in / out | mol/s |
| $H_{i0}$, $H_i$ | molar enthalpies in / out | J/mol |
[Lecture 15 Chapter 11 non-isothemal reactor design.pdf, slide 20; Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 6]

### Balance with conversion
$$\dot Q - \dot W_s + F_{A0}\sum_{i=1}^{n}\Theta_i(H_{i0} - H_i) - \Delta H_{rx}(T)F_{A0}X = 0$$
| Symbol | Meaning | Unit |
|---|---|---|
| $\Theta_i$ | $F_{i0}/F_{A0}$ | – |
| $\Delta H_{rx}(T)$ | reaction enthalpy per mol A at $T$ | J/mol A |
| $X$ | conversion of A | – |
Must be used in this form if there is a phase change. [Lecture 15 Chapter 11 non-isothemal reactor design.pdf, slides 22–23; Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 8]

### Reaction enthalpy and its temperature dependence
$$\Delta H_{rx}(T) = \frac{d}{a}H_D + \frac{c}{a}H_C - \frac{b}{a}H_B - H_A = \Delta H^0_{rx}(T_R) + \Delta\hat C_p(T - T_R)$$
$$\Delta\hat C_p = \frac{d}{a}C_{p,D} + \frac{c}{a}C_{p,C} - \frac{b}{a}C_{p,B} - C_{p,A}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $\Delta H^0_{rx}(T_R)$ | standard reaction enthalpy at the reference temperature | J/mol A |
| $\Delta\hat C_p$ | change in heat capacity per mole A reacted | J/(mol·K) |
| $T_R$ | reference temperature | K |
Constant heat capacities assumed. [Lecture 15 Chapter 11 non-isothemal reactor design.pdf, slide 22; Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slides 10–11]

### "User-friendly" steady-state energy balance ($\dot W_s \approx 0$, constant $\tilde C_{p,i}$)
$$\dot Q - F_{A0}\sum_{i=1}^{n}\Theta_i\tilde C_{p,i}(T - T_{i0}) - \left[\Delta H^0_{rx}(T_R) + \Delta\hat C_p(T - T_R)\right]F_{A0}X_{EB} = 0$$
[Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slides 11, 13]

### Adiabatic: conversion from the energy balance
$$X_{EB} = \frac{\sum_{i=1}^{n}\Theta_i\tilde C_{p,i}(T - T_0)}{-\left[\Delta H^0_{rx}(T_R) + \Delta\hat C_p(T - T_R)\right]}\qquad\xrightarrow{\Delta\hat C_p \approx 0}\qquad T = T_0 + \frac{-\Delta H^0_{rx}(T_R)X}{\sum_{i=1}^{n}\Theta_i\tilde C_{p,i}}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $T_0$ | feed temperature | K |
| $\sum\Theta_i\tilde C_{p,i}$ | heat capacity of the feed per mole A (inerts included) | J/(mol·K) |
[Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slides 13–14]

### Temperature dependence of $k$ and $K_{eq}$ (used together with the energy balance)
$$k(T) = k(T_1)\,e^{\frac{E_a}{R}\left(\frac{1}{T_1} - \frac{1}{T}\right)},\qquad K_{eq}(T) = K_{eq}(T_2)\,e^{\frac{\Delta H_{Rx}}{R}\left(\frac{1}{T_2} - \frac{1}{T}\right)}$$
[Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 3]

## Worked example
**Lecture 16: reaction enthalpy of $N_2 + 3H_2 \to 2NH_3$ at 150 °C** [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 12]
Given: $\Delta H_f^0(NH_3, 25\,°C) = -46.11$ kJ/mol; average $C_p$: N₂ 29.22, H₂ 29.25, NH₃ 37.32 J/(mol·K).
> GAP: the slide poses the problem but prints no answer; the numbers below are computed here with the course formulas [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slides 10–11].
1. Choose the basis A = N₂ (coefficient $a = 1$): $N_2 + 3H_2 \to 2NH_3$.
2. $\Delta H^0_{rx}(298\text{ K}) = 2\cdot(-46.11) - 0 - 0 = -92.22$ kJ/mol N₂ (elements have zero enthalpy of formation).
3. $\Delta\hat C_p = 2\cdot 37.32 - 3\cdot 29.25 - 29.22 = 74.64 - 87.75 - 29.22 = -42.33$ J/(mol N₂·K).
4. $T - T_R = 423.15 - 298.15 = 125$ K.
5. $\Delta H_{rx}(423\text{ K}) = -92.22 + (-42.33\cdot 125)/1000 = -92.22 - 5.29 \approx -97.5$ kJ/mol N₂, i.e. ≈ −48.8 kJ per mol NH₃ formed.
6. Check the size of the correction: $\Delta\hat C_p(T - T_R)$ is about 6 % of $\Delta H^0_{rx}$ here.

## Faded example
**Exercise 8 P3: $\Delta C_p$ for $A + 2B \to 3C + D$** [TKP4110 Exercise 8 2026.pdf, p. 1]
Given: $C_{pA} = 219$, $C_{pB} = 63$, $C_{pC} = 18$, $C_{pD} = 269$ J/(mol·K).
> GAP: no solution for Exercise 8 in the files; computed here.
1. **(try)** (a) Define $\Delta C_p$ in words.
   → The change in total heat capacity when one mole of A reacts: products' heat capacity minus reactants', per mole A. It sets how $\Delta H_{rx}$ changes with temperature. [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 11]
2. **(try)** Compute it (basis A, $a = 1$).
   → $\Delta C_p = 3\cdot 18 + 269 - 2\cdot 63 - 219 = 54 + 269 - 126 - 219 = -22$ J/(mol·K).
3. **(try)** (b) Why might you neglect it?
   → $\Delta\hat C_p(T - T_R)$ is small relative to $\Delta H^0_{rx}$: e.g. −22 J/(mol·K) × 100 K = −2.2 kJ/mol, compared with typical reaction enthalpies of tens to hundreds of kJ/mol. The lectures allow $\Delta\hat C_p = 0$ "or small relative to the reaction enthalpy". [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 14]

## Exam traps
- **Reaction enthalpy per mole of A**: divide the reaction by $a$ first. $\Delta H_{rx}$ and $\Delta\hat C_p$ are per mole of the basis species, consistent with $F_{A0}X$. [Lecture 15 Chapter 11 non-isothemal reactor design.pdf, slide 22; Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 11]
- **Include inerts and excess reactants in $\sum\Theta_iC_{p,i}$**: they absorb heat without reacting. [Lecture 15 Chapter 11 non-isothemal reactor design.pdf, slide 21]
- **Sign of $\Delta H$**: exothermic means $\Delta H_{rx} < 0$, so $T$ rises with $X$ in an adiabatic reactor; endothermic means $T$ falls (H2024: ≈ −100 °C at 14 % conversion). [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 14; 2024H Exam solution.pdf, p. 3]
- **$X_{EB}$ is not $X_{MB}$**: the energy-balance relation alone does not fix the conversion. It gives $T$ for each $X$; you still need the mole balance (or equilibrium) to find the operating point. [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 13]
- **Work sign convention**: $\dot W_s$ is work done by the system, so stirring is negative. Normally neglected. [Lecture 15 Chapter 11 non-isothemal reactor design.pdf, slide 19; Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slides 5, 11]
- **Units**: $\Delta H$ is usually given in kJ/mol and $C_p$ in J/(mol·K). Convert before dividing.
- **Phase change**: the user-friendly form assumes no phase change. Otherwise use the general $\sum\Theta_i(H_{i0} - H_i)$ form. [Lecture 15 Chapter 11 non-isothemal reactor design.pdf, slide 23; Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 10]

## Past exam tasks
- Every exam from H2016 to H2025 uses the steady-state energy balance in a non-isothermal task:
  - H2016 P2: CSTR with heat duty and adiabatic temperature.
  - H2017 P3: adiabatic equilibrium conversion and CSTR.
  - H2018 P3 / H2023 P3: jacketed CSTR and multiple steady states.
  - H2020 P2: endothermic CSTR, adiabatic vs heat exchange.
  - H2022 P2: adiabatic $X_e$, then CSTR with heat exchanger.
  - H2024 P1c: adiabatic temperature change from $X_{EB}$.
  - H2025 P4: adiabatic equilibrium and CSTR.
  - Details are on pages 20 and 23.
- H2025 P6 Q11: in an adiabatic reactor, the temperature change is primarily caused by the reaction enthalpy. [2025H Exam.pdf, p. 5]
- Exercise 8: derive the energy balance (P1); definitions of enthalpy of formation, adiabatic, isothermal, and the adiabatic endothermic PFR (P2); $\Delta C_p$ (P3). [TKP4110 Exercise 8 2026.pdf, p. 1]

## Test yourself
**Q:** Exercise 8 P2: in an adiabatic PFR with an endothermic reaction, what happens to $T$ along the reactor, and how does that affect conversion?
**A:** $T$ falls as $X$ rises ($T = T_0 + (-\Delta H)X/\sum\Theta C_p$ with $\Delta H > 0$). The falling temperature slows the rate, so conversion levels off. (Reasoned from [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 14].)

**Q:** Write the adiabatic T–X relation with $\Delta\hat C_p = 0$.
**A:** $T = T_0 + \dfrac{-\Delta H^0_{rx}(T_R)X}{\sum\Theta_i\tilde C_{p,i}}$. [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 14]

**Q:** H2024 P1: $\Delta H_{rx} = +100$ kJ/mol, $C_{pA} + C_{pB} = 140$ J/(mol·K), $T_0 = 423$ K. Write $X_{EB}(T)$.
**A:** $X_{EB} = \dfrac{140(T - 423)}{-100\,000} = 0.0014\,\text{K}^{-1}(423 - T)$, a straight line through (423 K, 0) and (273 K, 0.21). [2024H Exam solution.pdf, p. 3]

**Q:** Why is $\Delta H_{rx}$ in the balance evaluated at the exit temperature?
**A:** Because the outlet stream leaves at $T$. The derivation splits $\sum F_{i0}H_{i0} - \sum F_iH_i$ into sensible heat between $T_0$ and $T$ plus the reaction term at $T$. [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slides 8, 10]

**Q:** Name the two parts of the work term and say which is usually neglected.
**A:** Shaft work $\dot W_s$ (stirring, turbines) and flow work ($\sum F_iV_iP$). The flow work is absorbed into the enthalpy $H = U + PV$, and the shaft work is usually neglected. [Lecture 15 Chapter 11 non-isothemal reactor design.pdf, slides 19–20; Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 11]

## Sources
- [Lecture 15 Chapter 11 non-isothemal reactor design.pdf, slides 4–23]
- [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slides 3–14]
- [TKP4110 Exercise 8 2026.pdf, p. 1]
- [2024H Exam solution.pdf, pp. 2–3]
- [2025H Exam.pdf, p. 5]; [2025H Exam solution.pdf, p. 11]
