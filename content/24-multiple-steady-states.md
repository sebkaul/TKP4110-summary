---
slug: 24-multiple-steady-states
title: Multiple steady states, stability and ignition–extinction in the CSTR
topic: non-isothermal-design
exam_weight: low
exam_weight_note: "2 of 8 exams as full tasks (H2018 P3, H2023 P3 — same problem); MC H2025 Q14; Exercise 10"
builds_on: [23-cstr-energy-balance, 19-energy-balance-enthalpy]
used_in: []
sources: ["Lecture 18 Chapter 8 non-isothemal reactor design.pdf", "Lecture 19 Chapter 8 non-isothemal reactor design.pdf", "Lecture 18 - non-isothermal-CSTR.xlsx", "TKP4110 Exercise 10 2026.pdf", "2018H Exam problem DEC.pdf", "2018H Solution DEC.pdf", "2023H Exam.pdf", "2023H Exam solution.pdf", "2025H Exam.pdf", "2025H Exam solution.pdf"]
---

## Pretest
**Q:** Where are the steady states of a CSTR on a G(T)–R(T) diagram?
**A:** Where the heat-generation curve G(T) and the heat-removal line R(T) intersect. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slides 5, 10–11]

**Q:** Of three steady states (low, middle, high T), which are stable?
**A:** The upper and lower are stable; the middle one is unstable. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slides 31–32]

**Q:** In the MC graphic with points P1, P2, P3, which statement holds?
**A:** P3 is a stable operation point. [2025H Exam solution.pdf, p. 11, Q14]

## Mental model
At steady state the heat made by reaction must equal the heat carried off by the flow and the cooler. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slides 5, 10] Heat removal grows linearly with T: that is the R line. Heat generation follows conversion, which is S-shaped in T: almost nothing at low T, a steep rise around the ignition region, then saturation once conversion approaches 1 (or, for a reversible exothermic reaction, a fall as equilibrium sets in). [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slide 11; 2018H Solution DEC.pdf, p. 3] A line can cut an S-curve up to three times. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 31; Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slide 7] Stability follows from what happens after a small upward kick in T. If removal then exceeds generation, the reactor cools back (stable). If generation exceeds removal, it runs away to the next intersection (unstable). [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slide 9] Sliding the feed temperature moves the R line sideways. Following the steady state as $T_0$ goes up and then down traces a hysteresis loop: the reactor *ignites* to the upper branch at one $T_0$ and only *extinguishes* at a lower one. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slides 8–9]

## Concepts and definitions
- **G(T), heat generated**: $G(T) = X\cdot(-\Delta H^0_{Rx})$, with X from the mole balance (combined with the rate law and stoichiometry). [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slides 5, 10–11]
- **R(T), heat removed**: $R(T) = C_{P0}(1+\kappa)(T - T_C)$, with $\kappa = \frac{UA}{F_{A0}C_{P0}}$ and $T_C = \frac{T_0 + \kappa T_a}{1 + \kappa}$. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slides 5, 10]
- **Steady state**: $dT/dt = 0$, i.e. $G(T) = R(T)$. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slide 10]
- **Parameters needed to plot G and R**: τ, $-\Delta H_{Rx}$, $k_1$, E, R, $T_1$, $T_C$, κ, $C_{P0}$. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slide 11]
- **Multiple steady states (MSS)**: several (T, X) pairs satisfy both the mole and energy balances. Example: X ≈ 0.05 at 286 K (stable), X ≈ 0.40 at 325 K (unstable), X ≈ 0.70 at 350 K (stable). [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 31]
- **Stability by local comparison**: just above a steady state, if R > G the reactor cools back (stable); if G > R it heats further (unstable). The slide marks regions "G > R" and "R > G" around $T_{S7}$, $T_{S8}$, $T_{S9}$. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slide 9]
- **Ignition–extinction curve**: steady-state temperature $T_S$ vs feed temperature $T_0$. Upper steady states, lower steady states, and a dashed branch of unstable steady states between them, forming a hysteresis loop. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slide 9]
- **Strategies for higher conversion (reversible exothermic, H2018)**: increase U (steeper heat-removal line) or reduce $T_a$ (shift the line to lower T, same slope). Both cross the MB curve at higher conversion. [2018H Solution DEC.pdf, p. 5]

## Visuals
- **G(T) and R(T) with three intersections** · curve sketch [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slides 6–7, 9]
  - x-axis: T. y-axis: R(T), G(T).
  - S-shaped G(T) curve; straight R(T) line crossing it at three points: lower (7), middle (8), upper (9).
  - Small vertical probes around each point, labelled "G > R" or "R > G" as on the slide: left of 7 "G > R"; between 7 and 8 "R > G"; between 8 and 9 "G > R"; right of 9 "R > G".
  - Colour 7 and 9 green (stable) and 8 red (unstable).
- **R lines for varying $T_0$** · curve sketch [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slide 8; Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 18]
  - One S-curve "y" and six parallel R lines a–f shifting right with increasing $T_0$. Intersections numbered 1–12: lines a and b give single low states (1, 2); c–e give three states each (4/5/6, 7/8/9, 10/…); f gives a single high state (12).
- **Ignition–extinction hysteresis** · curve sketch [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slide 9]
  - x-axis: $T_0$ ($T_{01}$…$T_{06}$). y-axis: $T_S$.
  - Lower branch 1–2–4–7–10, upper branch 3–6–9–11–12, dashed unstable branch 3–5–8–10.
  - Vertical jumps: up at $T_{05}$ (10 → 11, ignition) and down at $T_{02}$ (3 → 2, extinction). Arrows show the loop direction.
  > GAP: the slide figures are textbook (Fogler) drawings; describe them in words.
- **H2018/H2023 P3: bell-shaped $X_{MB}$ and the energy-balance line** · plot [2018H Solution DEC.pdf, pp. 3, 5]
  - x-axis: temperature (K), 300–500. y-axis: conversion, −0.2–1.6.
  - $X_{MB}$ is bell-shaped: ≈ 0 below 330 K, rising to ≈ 0.98 at 390 K, falling to ≈ 0 by 440 K (reversible exothermic). $X_{EB}$ is a straight line from (309 K, 0) with slope ≈ 0.0059 K⁻¹.
  - Three intersections labelled: X = 0, T = 310 K; X = 0.22, T = 350 K; X = 0.6, T = 412 K.
- **Interactive plot**: Exercise 10 CO post-combustion CSTR (adiabatic, first order). $k = 5.67\cdot10^{13}e^{-25\,000/T}$ s⁻¹; V = 0.1 m³; 1 mol/s gas with $v = 0.02242\cdot T/273$ m³/s, so $\tau(T) = 1217.6/T$ s; $\Delta T_\text{max}$ = 300 K. Left panel: $G(T) = 300\cdot X_{MB}(T)$ and $R(T) = T - T_0$ (both in K) vs T (600–1100 K), with $X_{MB} = \frac{k\tau}{1 + k\tau}$. Slider: $T_0$ from 550 to 750 K. Right panel: the steady-state T vs $T_0$ (hysteresis), with the current $T_0$ marked and the solution branch tracked as the slider moves (stay on the current branch until it disappears). Expected: three states for 568 K < $T_0$ < 698 K. [TKP4110 Exercise 10 2026.pdf, p. 1] (Thresholds computed here.)

## Equations

### Heat generation and removal
$$G(T) = -\Delta H^0_{Rx}\cdot X_{MB}(T),\qquad R(T) = C_{P0}(1+\kappa)(T - T_C)$$
$$\kappa = \frac{UA}{F_{A0}C_{P0}},\qquad T_C = \frac{T_0 + \kappa T_a}{1 + \kappa}$$
| Symbol | Meaning | Unit |
|---|---|---|
| G | heat generated per mole A fed | J/mol |
| R | heat removed per mole A fed | J/mol |
| $C_{P0}$ | $\sum\Theta_iC_{Pi}$ | J/(mol·K) |
| κ | non-adiabatic parameter | – |
| $T_C$ | weighted feed/coolant temperature | K |
[Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slides 5, 10–11]

### $X_{MB}$ for a first-order irreversible CSTR
$$X_{MB} = \frac{\tau k}{1 + \tau k},\qquad k = k_1\exp\!\left[\frac{E}{R}\left(\frac{1}{T_1} - \frac{1}{T}\right)\right]$$
[Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slide 11]

### $X_{MB}$ for a first-order reversible CSTR ($A \rightleftharpoons B$, pure A feed)
$$X_{MB} = \frac{kC_{A0}\left[(1-X) - \frac{X}{K_e}\right]V}{F_{A0}}\;\Rightarrow\; X_{MB} = \frac{\tau k}{1 + \tau k\left(1 + 1/K_e\right)}$$
$$k = k_{100}\exp\!\left[\frac{E_a}{R}\left(\frac{1}{373} - \frac{1}{T}\right)\right],\qquad K_e = K_{e,120}\exp\!\left[\frac{\Delta H_{RX}}{R}\left(\frac{1}{393} - \frac{1}{T}\right)\right]$$
The solution gives the implicit form; the explicit form is rearranged here. [2018H Solution DEC.pdf, p. 4]

### $X_{EB}$ with a jacket
$$X_{EB} = \frac{UA(T_a - T) - F_{A0}\tilde C_{PA}(T - T_0)}{\Delta H_{RX}F_{A0}}$$
[2018H Solution DEC.pdf, pp. 4–5]

## Worked example
**H2018 P3 / H2023 P3: jacketed CSTR with reversible exothermic $A \rightleftharpoons B$** [2018H Exam problem DEC.pdf, p. 6; 2018H Solution DEC.pdf, pp. 3–5; 2023H Exam solution.pdf]
Given: pure A at 27 °C (300 K); k(100 °C) = 1.25 min⁻¹, E = 40 000 cal/mol; $K_e$(120 °C) = 75; UA = 4000 cal/(min·K); $T_a$ = 37 °C; $C_{PA} = C_{PB}$ = 45 cal/(mol·K); $\Delta H_{Rx}$ = −75 kcal/mol A; V = 100 L, $v_0$ = 10 L/min, $F_{A0}$ = 10 mol/min.
1. **(a) Mole balance**: $V = F_{A0}X_{MB}/(-r_A)$ with $-r_A = k(C_A - C_B/K_e) = kC_{A0}[(1-X) - X/K_e]$, so $X_{MB} = \dfrac{kC_{A0}[(1-X) - X/K_e]V}{F_{A0}}$, with $k(T)$ from Arrhenius and $K_e(T)$ from van't Hoff.
2. Shape: as T rises, k rises (X up) but $K_e$ falls (X capped), so $X_{MB}$ is **bell-shaped**, peaking at ≈ 0.98 near 390 K.
3. **(b) Energy balance**: $UA(T_a - T) - F_{A0}\tilde C_{PA}(T - T_0) - \Delta H_{RX}F_{A0}X_{EB} = 0$, so $X_{EB} = \dfrac{UA(T_a - T) - F_{A0}\tilde C_{PA}(T - T_0)}{\Delta H_{RX}F_{A0}}$.
4. In κ form: $\kappa = 4000/(10\cdot 45) = 8.9$; $T_C = (300 + 8.9\cdot 310)/9.9 = 309$ K; slope $45\cdot 9.9/75\,000 = 0.0059$ K⁻¹ (computed here).
5. Plot both: **three steady states**, at X = 0, T = 310 K; X = 0.22, T = 350 K; X = 0.6, T = 412 K (official, read from the graph). A numerical solve here gives (309 K, ≈ 0), (349 K, 0.24) and (410 K, 0.60).
6. **(c) Higher conversion**: increase U (steeper removal line) or lower $T_a$ (line shifted to lower T, same slope). Either way the line crosses the falling side of the bell at higher X.

## Faded example
**Lecture 18 example (c): adiabatic second-order CSTR, feed cooled from 300 K to 280 K** [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slides 25–32]
Given: as on page 23 (V = 1000 dm³, $v_0$ = 10 dm³/min, $C_{A0}$ = 4 M, $\sum\Theta_iC_{Pi}$ = 33 cal/(mol·K), $\Delta H$ = −3300 cal/mol, k(300) = 0.0005 dm³/(mol·min), E = 15 000 cal/mol), now with $T_0$ = 280 K.
1. **(try)** How does the $X_{EB}$ line change when $T_0$ drops from 300 to 280 K?
   → Same slope (33/3300 K⁻¹), shifted 20 K to the left: $X_{EB} = 0.01(T - 280)$.
2. **(try)** Does $X_{MB}(T)$ change?
   → No. $X_{MB}$ depends only on τ and k(T), not on $T_0$.
3. **(try)** Read the intersections from the plot.
   → X ≈ 0.05 at 286 K, X ≈ 0.40 at 325 K, X ≈ 0.70 at 350 K. [slide 31]
4. **(try)** Which are stable?
   → 286 K and 350 K are stable; 325 K is unstable. [slides 31–32]
5. Compare with $T_0$ = 300 K (page 23): only one steady state, X = 0.87 at 387 K. Cooling the feed by 20 K opened the MSS window. [slide 29]

## Exam traps
- **Count all intersections**: draw $X_{EB}$ over the full T range. H2018 asks "how many steady states are possible"; the answer is 3, including the trivial X ≈ 0 at the lowest T. [2018H Solution DEC.pdf, p. 5]
- **The middle state is unstable**, even though it satisfies both balances. A small disturbance sends the reactor to the upper or lower state. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 32; Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slide 9]
- **Reversible exothermic gives a bell, not an S**: at high T, $K_e$ falls and $X_{MB}$ drops again. "Heat more" is not always better. [2018H Solution DEC.pdf, pp. 3, 5]
- **Changing $T_0$ shifts R(T) in parallel; changing κ pivots it** (around $T_a$). Know which knob does which. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slides 18–19; Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slides 7–8]
- **History matters (hysteresis)**: at the same $T_0$, a reactor that was hot stays on the upper branch, and one that started cold stays low. Exercise 10 asks for this explicitly (questions 3 vs 4). [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slide 9; TKP4110 Exercise 10 2026.pdf, p. 1]
- **In gas-phase CSTRs, τ depends on T**: Exercise 10 hints to compute $v$ at reactor conditions (molar volume 22.42 L at STP). τ then shrinks as T rises. [TKP4110 Exercise 10 2026.pdf, p. 1]

## Past exam tasks
- H2018 P3 / H2023 P3: equation behind the $X_{MB}$ plot; energy balance; number and location of steady states; two strategies for higher conversion. [2018H Exam problem DEC.pdf, p. 6; 2023H Exam.pdf, p. 6]
- H2025 P6 Q14: which of P1, P2, P3 is a stable operation point (P3). [2025H Exam.pdf, p. 5]
- Exercise 10: CO afterburner CSTR. X at 795 K, adiabatic X at $T_0$ = 715 K, what happens when $T_0$ drifts to 655 K, X with $T_0$ = 655 K from the start, ignition temperature. [TKP4110 Exercise 10 2026.pdf, p. 1]

## Test yourself
**Q:** Exercise 10.1: X at a constant 795 K?
**A:** $v = 22.42\cdot 795/273 = 65.3$ L/s, so τ = 1.53 s. $k(795) = 5.67\cdot10^{13}e^{-25\,000/795} = 1.25$ s⁻¹, so $X = \frac{1.91}{2.91} \approx 0.66$. (Computed here; no solution in the files.)

**Q:** Exercise 10.2–10.4: adiabatic with $T_0$ = 715 K, then $T_0$ lowered slowly to 655 K. What happens? And what if the feed had always been at 655 K?
**A:** At 715 K there is one, ignited state: X ≈ 0.999, T ≈ 1015 K. Lowering $T_0$ to 655 K keeps the reactor on the upper branch (X ≈ 0.997, T ≈ 954 K), because extinction only happens below ≈ 568 K. Starting cold at 655 K it sits on the lower branch: X ≈ 0.003, T ≈ 656 K. (Computed here.)

**Q:** Exercise 10.5: at roughly which feed temperature does the reactor jump from low to high conversion when $T_0$ is raised slowly?
**A:** About 698 K, where the lower and middle steady states merge and disappear. (Computed here.)

**Q:** In H2018, why does lowering $T_a$ raise the high-temperature steady-state conversion?
**A:** It shifts the heat-removal line to lower T without changing its slope, so it meets the falling side of the bell-shaped $X_{MB}$ at a higher conversion. [2018H Solution DEC.pdf, p. 5]

**Q:** What condition defines a steady state on the G–R diagram, and what defines stability?
**A:** Steady state: G(T) = R(T). Stable if, just above the point, R > G (and just below, G > R). [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slides 9–10]

## Sources
- [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slides 17–19, 24–32]
- [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slides 3–11]
- [TKP4110 Exercise 10 2026.pdf, p. 1]
- [2018H Exam problem DEC.pdf, p. 6]; [2018H Solution DEC.pdf, pp. 3–5]
- [2023H Exam.pdf, p. 6]; [2023H Exam solution.pdf]
- [2025H Exam.pdf, p. 5]; [2025H Exam solution.pdf, p. 11]
