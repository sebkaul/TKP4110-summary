---
slug: 23-cstr-energy-balance
title: Non-isothermal CSTR — energy balance, adiabatic and with heat exchange
topic: non-isothermal-design
exam_weight: high
exam_weight_note: "8 of 8 exams (H2016 P2, H2017 P3.2, H2018 P3, H2020 P2, H2022 P2b–c, H2023 P3, H2024 1d–e, H2025 P4.5)"
builds_on: [19-energy-balance-enthalpy, 20-adiabatic-equilibrium-conversion, 02-design-equations-conversion, 04-rate-laws-arrhenius, 07-isothermal-design-algorithm]
used_in: [24-multiple-steady-states, 25-multiple-reactions-heat-effects]
sources: ["Lecture 18 Chapter 8 non-isothemal reactor design.pdf", "Lecture 18 - non-isothermal-CSTR.xlsx", "TKP4110 Exercise 9 2026.pdf", "TKP4110 Exercise 11 2026.docx", "2016H Eksamen.pdf", "2016H Løsning.pdf", "2022H Exam.pdf", "2022H Exam solution.pdf", "2020H Exam_EngBokmålNynorsk.pdf", "2024H Exam solution.pdf", "2025H Exam solution.pdf"]
---

## Pretest
**Q:** In a CSTR, at which temperature are $k$ and $\Delta H_{rx}$ evaluated?
**A:** At the reactor (= exit) temperature $T$. The tank is perfectly mixed. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slides 15, 20]

**Q:** What does the non-adiabatic parameter $\kappa$ measure?
**A:** $\kappa = UA/(F_{A0}C_{P0})$: the heat-exchange capacity relative to the heat capacity flow of the feed. $\kappa \ll 1$ means nearly adiabatic ($T_c \to T_0$); $\kappa \gg 1$ means $T_c \to T_a$. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 17]

**Q:** If $X$ is given, how do you find $V$ for a non-isothermal CSTR?
**A:** Get T from the energy balance, then $k(T)$, then $V = F_{A0}X/(-r_A)$ at that T. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 23]

## Mental model
A CSTR runs at one temperature, its exit temperature, and that temperature is set by a heat balance. Heat released by reaction plus heat from the exchanger must equal the heat needed to warm the feed from $T_0$ to $T$. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slides 15–17] This gives $X_{EB}(T)$, a straight line in T. The mole balance gives a second relation, $X_{MB}(T)$: an S-shaped curve, because $k$ grows exponentially with T. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slides 28–29] The operating point is where both hold. If X is the design target, it is simple: the energy balance gives T directly, and the mole balance gives V. If V is given, you must find the intersection graphically or by iteration. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 23] Heat exchange tilts and shifts the energy-balance line: the line now pivots around $T_c$, a weighted average of $T_0$ and $T_a$, and becomes steeper by $(1+\kappa)$. That lets you move the operating point where you want it, e.g. heat an endothermic reactor to raise conversion. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slides 17–19; 2024H Exam solution.pdf, pp. 3–4]

## Concepts and definitions
- **Steady-state energy balance, CSTR** ($W_s = 0$): $UA(T_a - T) - F_{A0}X_{EB}\left[\Delta H^0_{rx}(T_\text{Ref}) + \Delta\hat C_p(T - T_\text{Ref})\right] = F_{A0}\sum\Theta_i\tilde C_{pi}(T - T_0)$. $T_a$ is constant (valid for large coolant flow). $U$ is the overall heat transfer coefficient (J/(m²·s·K)), $A$ the heat-exchanger area, $T$ the reactor temperature, $T_0$ the inlet temperature. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 15]
- **$\Delta H^0_{rx}(T_\text{Ref})$**: per mole A reacted; **$\Delta\hat C_p$**: mean total change in heat capacity between $T_R$ and $T$; **$\tilde C_{pi}$**: mean heat capacity of species $i$ between $T_0$ and $T$. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 15]
- **$C_{P0}$**: $\sum\Theta_iC_{Pi} \cong C_{P0}$. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 17]
- **$\kappa$**: $UA/(F_{A0}C_{P0})$, "the non-adiabatic parameter". **$T_c$**: $\dfrac{\kappa T_a + T_0}{1 + \kappa}$. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 17]
- **G(T), heat generated**: $G(T) = -\Delta H^0_{Rx}X$, with X from the mole balance. **R(T), heat removed**: $R(T) = C_{P0}(1+\kappa)(T - T_c)$. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 17] (Used fully on 24-multiple-steady-states.)
- **Effect of $T_0$ on R(T)**: higher $T_0$ shifts the line to the right (parallel). [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 18]
- **Effect of $\kappa$ on R(T)**: larger $\kappa$ steepens the line, pivoting it towards $T_a$; $\kappa = 0$ is adiabatic and $\kappa = \infty$ is vertical at $T_a$. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 19]
- **Effect of τ on G(T)**: a larger space time shifts the S-curve to lower temperatures. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 22]
- **CSTR design algorithm**: X specified → calculate T (energy balance), then $k(T)$, then V. V specified → two equations, two unknowns: plot $X_{MB}$ and $X_{EB}$ vs T and find the intersection. T specified → find X and V. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 23]

## Visuals
- **$X_{EB}$ and $X_{MB}$ vs T, finding the operating point** · plot [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 29]
  - x-axis: temperature (K), 250–450. y-axis: conversion (–), 0–1.
  - $X_{MB}$: an S-curve rising from ≈ 0 at about 300 K to ≈ 1 at about 420 K. $X_{EB}$: a straight line from (300 K, 0) upwards.
  - The intersection marked "X = 0.87, T = 387 K" (V = 1000 dm³, $T_0$ = 300 K).
- **R(T) family** · curve sketch, two panels [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slides 18–19]
  - Left: parallel R(T) lines crossing the T axis at $T_{c1}(T_{01})$, $T_{c2}(T_{02})$, … with an arrow "increasing $T_0$".
  - Right: lines through a common pivot rotating from κ = 0 (shallow, crossing at $T_0$) to κ = ∞ (vertical at $T_a$), with an arrow "increase κ"; $T_a$ and $T_0$ marked on the axis.
- **CSTR design algorithm** · flowchart [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 23]
  - Top: example $A \to B$, elementary, liquid, given $F_{A0}$, $C_{A0}$, E, $k_0$, $C_{PA}$, $\Delta H_{Rx}$, $\Delta C_P = 0$, $\Theta_I = 0$. Box: design equation, rate law, stoichiometry, combined $V = \frac{F_{A0}X}{kC_{A0}(1-X)}$.
  - Branch "X specified" → "Calculate T: $T = \dfrac{F_{A0}X(-\Delta H_{Rx}) + UAT_a + F_{A0}C_{PA}T_0}{UA + F_{A0}C_{PA}}$" → "Calculate k" → "Calculate V".
  - Branch "V specified" → "$X_{MB} = \frac{\tau k}{1 + \tau k}$, $X_{EB} = \frac{UA(T - T_0)/F_{A0} + C_{PA}(T - T_0)}{-\Delta H^0_{Rx}}$" → "Plot X vs T, read the crossing".
  - Side note: "Or T specified: find X and V".
- **Heating an endothermic CSTR (H2024 1e)** · plot [2024H Exam solution.pdf, p. 4]
  - x-axis: T (K), 273–473. y-axis: X (–), 0–1. Rising $X_{MB}$ (endothermic). $X_{EB,\text{adia}}$: a line falling left from 423 K. $X_{EB,UA}$: a steeper line with a shifted intercept $T_c$, crossing $X_{MB}$ at higher X.
- **Interactive plot**: Lecture 18 adiabatic CSTR, second-order $A \to B$ in solvent S. $C_{A0}$ = 4 mol/dm³, $v_0$ = 10 dm³/min, $k(300\text{ K})$ = 0.0005 dm³/(mol·min), E = 15 000 cal/mol, $\Delta H_{rx}$ = −3300 cal/mol, $\sum\Theta_iC_{Pi} = C_{PA} + C_{PS}$ = 33 cal/(mol·K). Draw $X_{MB}(T) = \dfrac{(2\tau kC_{A0} + 1) - \sqrt{4\tau kC_{A0} + 1}}{2\tau kC_{A0}}$ and $X_{EB}(T) = \dfrac{33(1+\kappa)(T - T_c)}{3300}$. Sliders: V from 100 to 2000 dm³ (default 1000), $T_0$ from 270 to 320 K (default 300), κ from 0 to 3 with $T_a$ from 260 to 400 K (default κ = 0). Mark all intersections. Checkpoint: V = 1000, $T_0$ = 300, κ = 0 gives X = 0.87, T = 387 K. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slides 25–29]

## Equations

### CSTR energy balance, solved for X ($\Delta\hat C_p \approx 0$)
$$X_{EB} = \frac{\frac{UA}{F_{A0}}(T - T_a) + \sum\Theta_iC_{Pi}(T - T_0)}{-\Delta H^0_{Rx}} = \frac{C_{P0}(1+\kappa)(T - T_c)}{-\Delta H^0_{Rx}}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $UA$ | heat-exchanger conductance | J/(s·K) |
| $T_a$ | coolant / heating medium temperature | K |
| $C_{P0}$ | $\sum\Theta_iC_{Pi}$ | J/(mol·K) |
| $\kappa$ | $UA/(F_{A0}C_{P0})$ | – |
| $T_c$ | $(\kappa T_a + T_0)/(1+\kappa)$ | K |
[Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slides 15–17, 23]

### CSTR energy balance, solved for T (X given)
$$T = T_c + \frac{(-\Delta H^0_{Rx})X}{C_{P0}(1+\kappa)} = \frac{F_{A0}X(-\Delta H_{Rx}) + UAT_a + F_{A0}C_{PA}T_0}{UA + F_{A0}C_{PA}}$$
[Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slides 17, 23]

### Mole balance, first-order irreversible liquid CSTR
$$X_{MB} = \frac{\tau k(T)}{1 + \tau k(T)},\qquad \tau = \frac{V}{v_0},\qquad k(T) = k(T_1)\exp\!\left[\frac{E}{R}\left(\frac{1}{T_1} - \frac{1}{T}\right)\right]$$
[Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slides 20–21, 23]

### Mole balance, second-order irreversible liquid CSTR
$$\tau kC_{A0} = \frac{X}{(1-X)^2}\;\Rightarrow\; X_{MB} = \frac{(2\tau kC_{A0} + 1) - \sqrt{4\tau kC_{A0} + 1}}{2\tau kC_{A0}}$$
[Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 28]

### Liquid energy balance on a volume basis (H2016, Exercise 9)
$$Q = v\rho C_P(T - T_0) - (-\Delta H_{rx})C_{A0}vX$$
| Symbol | Meaning | Unit |
|---|---|---|
| $\rho C_P$ | volumetric heat capacity of the liquid | kJ/(m³·K) |
| $Q$ | heat that must be added | kJ/h |
Same balance with $F_{A0}\sum\Theta_iC_{Pi}$ replaced by $v\rho C_P$. [2016H Løsning.pdf, p. 4; TKP4110 Exercise 9 2026.pdf, p. 1]

## Worked example
**H2016 P2: first-order CSTR at fixed T, required heat, then adiabatic** [2016H Eksamen.pdf, p. 4; 2016H Løsning.pdf, pp. 4–6]
Given: V = 0.5 m³, $v$ = 0.7 m³/h, $T_0$ = 20 °C, $C_{A0}$ = 3 mol/L; k = 0.4 h⁻¹ at 50 °C; E = 50 kJ/mol; $\Delta H$ = −40 kJ/mol; ρ = 900 kg/m³; $C_P$ = 2 kJ/(kg·K).
1. **(a) Mole balance at 50 °C**: $vC_{A0} - vC_{A0}(1 - X) - VkC_{A0}(1 - X) = 0$, so $X = 1 - \dfrac{v}{v + Vk} = 1 - \dfrac{0.7}{0.7 + 0.5\cdot 0.4} = 0.22$.
2. **(b) Energy balance**: heat added = sensible heat of the feed − heat released: $Q = v\rho C_P(T - T_0) - (-\Delta H)C_{A0}vX$.
3. Numbers: $Q = 0.7\cdot 900\cdot 2\cdot(50 - 20) + (-40)\cdot 3000\cdot 0.7\cdot 0.22 = 37\,800 - 18\,600 = 19\,200$ kJ/h ≈ **5.3 kW**.
4. **(c) Steam off, adiabatic**: solve the mole and energy balances simultaneously. Without the heater the reactor must run *below* 50 °C. The released heat alone cannot warm the feed that far, so the answer lies between 20 and 50 °C, nearer 20.
5. Iterate. Start at 20 °C: $k_{20} = 0.4e^{-1.9} = 0.06$ h⁻¹, so $X = 1 - \frac{0.7}{0.7 + 0.5\cdot 0.06} = 0.041$. Energy balance: $T - 20 = \frac{40\cdot 3000\cdot 0.041}{900\cdot 2} \approx 3$, so T ≈ 23 °C.
6. Recompute at 23 °C: $\ln(k_{50}/k_{23}) = 1.7$, so $k_{23} = 0.073$ h⁻¹, and so on. This converges to **T ≈ 23.4 °C, X ≈ 0.05** (fixed point checked here).

## Faded example
**Lecture 18: adiabatic CSTR, second-order $A \to B$ in solvent** [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slides 25–29]
Given: $C_{A0}$ = 4 M (A and S equimolar, so $\Theta_S$ = 1), $v_0$ = 10 dm³/min, $T_0$ = 300 K, Q = 0. $\Delta H_{rx}(300\text{ K})$ = −3300 cal/mol; $C_{PA} = C_{PB}$ = 15, $C_{PS}$ = 18 cal/(mol·°C); k(300 K) = 0.0005 dm³/(mol·min); E = 15 000 cal/mol; R = 1.987 cal/(mol·K).
1. **(try)** (a) X = 0.8 is given. What do you compute first?
   → T from the energy balance: $\Delta\hat C_p = 0$ and $\sum\Theta_iC_{Pi} = 15 + 18 = 33$, so $T = 300 + \dfrac{3300\cdot 0.8}{33} = 380$ K.
2. **(try)** k at 380 K.
   → $k = 0.0005\exp\!\left[\frac{15\,000}{1.987}\left(\frac{1}{300} - \frac{1}{380}\right)\right] = 0.1$ dm³/(mol·min).
3. **(try)** Volume.
   → $V = \dfrac{v_0X}{kC_{A0}(1-X)^2} = \dfrac{10\cdot 0.8}{0.1\cdot 4\cdot 0.04} = 500$ dm³.
4. **(try)** (b) Now V = 1000 dm³ is given. Write $X_{EB}(T)$ and $X_{MB}(T)$.
   → $X_{EB} = \dfrac{33(T - 300)}{3300}$; $X_{MB} = \dfrac{(2\tau kC_{A0} + 1) - \sqrt{4\tau kC_{A0} + 1}}{2\tau kC_{A0}}$ with $\tau = 100$ min and $k = k(T)$.
5. Plot both vs T; the crossing is **X = 0.87, T = 387 K**. [slide 29]

## Exam traps
- **X given → no iteration needed**: the energy balance gives T directly. Only when V is given do you need to intersect $X_{EB}$ and $X_{MB}$. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 23]
- **ΔH per mole of A**: for $2A \rightleftharpoons B + C$ use −20, not −40 kJ/mol, in $X_{EB}$. The H2025 solution's 503 K and 0.02 L rest on this slip; with per-mole-A ΔH, T = 403 K and V ≈ 0.69 L (see page 20). [2025H Exam solution.pdf, p. 8; Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 15]
- **Use $C_{P0}$ of the whole feed**: include solvent and inerts ($\Theta_S C_{PS}$). Lecture 18 uses 15 + 18 = 33, not 15. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slides 25–26]
- **Volume-based heat capacities**: H2016 gives ρ and $C_P$ per kg; Exercise 9 gives $C_P$ in kJ/(m³·K). Use $v\rho C_P$ or $vC_P$, not $F_{A0}C_P$. [2016H Løsning.pdf, p. 4; TKP4110 Exercise 9 2026.pdf, p. 1]
- **Sign of the exchanger term**: $UA(T_a - T)$ is heat *added*. With heating ($T_a > T$), κ > 0 still, but $T_c$ moves towards $T_a$. Check the direction against the physics. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slides 15, 17; 2024H Exam solution.pdf, p. 3]
- **A tiny exchanger barely matters**: in H2022 2c, UA = 2 m² · 10 J/(s·m²·K) = 20 W/K with $F_{A0}$ = 200 mol/s gives κ ≈ 0.0025. T = 699 K vs 700 K adiabatic, and V = 8.16 vs 8.0 dm³: "the heat exchange seems poorly designed". [2022H Exam solution.pdf, p. 5]
- **Endothermic adiabatic CSTRs run below $T_0$**: H2020 P2 and H2024 1d. You need heat to get reasonable rates. [2020H Exam_EngBokmålNynorsk.pdf, p. 2; 2024H Exam solution.pdf, p. 3]

## Past exam tasks
- H2016 P2: X at 50 °C, steam heat needed, adiabatic operating temperature (worked example). [2016H Eksamen.pdf, p. 4]
- H2017 P3.2: adiabatic CSTR at X = 0.5 (T = 636 K, V = 0.12 dm³). [2017H Solution DEC.pdf, p. 5]
- H2018 P3 / H2023 P3: reversible first-order liquid CSTR with heat exchange; operating points and multiple steady states (page 24). [2018H Exam problem DEC.pdf, p. 6; 2023H Exam.pdf, p. 6]
- H2020 P2: endothermic first-order liquid CSTR, 50 % conversion: (a) adiabatic, (b) with UA = 4000 J/(min·K) and $T_a$ = 380 K. [2020H Exam_EngBokmålNynorsk.pdf, p. 2]
- H2022 P2b–c: adiabatic CSTR at X = 0.7 (V = 8.0 dm³), then with a heat exchanger (A = 2 m², U = 10 J/(s·m²·K), $T_a$ = 17 °C), giving T = 699 K and V = 8.16 dm³. [2022H Exam.pdf, p. 4; 2022H Exam solution.pdf, pp. 4–5]
- H2024 1d–e: CSTR at 50 % of the adiabatic equilibrium conversion (T = 371 K); heat or cool to shrink V. [2024H Exam.pdf, p. 8; 2024H Exam solution.pdf, pp. 3–4]
- H2025 P4.5: adiabatic CSTR at X = 0.3 (see the trap above). [2025H Exam.pdf, p. 2]

## Test yourself
**Q:** H2022 2c: write the energy balance with the exchanger and solve for T ($F_{A0}$ = 200 mol/s, $\sum\Theta C_P$ = 40, $-\Delta H$ = 20 kJ/mol, X = 0.7, $T_0$ = 350 K, UA = 20 W/K, $T_a$ = 290 K).
**A:** $0.1(290 - T) + 20\,000\cdot 0.7 = 40(T - 350)$, so T = 699 K. [2022H Exam solution.pdf, p. 5]

**Q:** Exercise 9.1 (irreversible, adiabatic, X = 0.7, $T_0$ = 20 °C, $C_P$ = 8000 kJ/(m³·K), $F_{A0}$ = 8 kmol/min, $C_{A0}$ = 5 kmol/m³, $-\Delta H$ = 75.312 kJ/mol, $k_1 = \exp(17.3 - E_1/RT)$, $E_1$ = 48.534 kJ/mol). Find T and V.
**A:** $v_0 = 1.6$ m³/min; $1.6\cdot 8000\,\Delta T = 75\,312\cdot 8\cdot 0.7$, so ΔT ≈ 33 K and T ≈ 326 K. Then $k_1 \approx 0.55$ min⁻¹ and $V = \frac{v_0X}{k(1-X)} \approx 6.8$ m³. (Computed here; no solution in the files.) [TKP4110 Exercise 9 2026.pdf, p. 1]

**Q:** What happens to $T_c$ and the slope of R(T) when κ increases?
**A:** $T_c$ moves from $T_0$ towards $T_a$, and the slope $C_{P0}(1+\kappa)$ increases. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slides 17, 19]

**Q:** H2016 2(b): why is the heat duty positive (heat added) although the reaction is exothermic?
**A:** At 50 °C and X = 0.22 the reaction releases only 18 600 kJ/h, while warming the feed from 20 to 50 °C needs 37 800 kJ/h. [2016H Løsning.pdf, p. 4]

**Q:** In the CSTR algorithm, which variable do you calculate first when X is specified?
**A:** T, from the energy balance. Then $k(T)$, then V. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 23]

## Sources
- [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slides 14–29]
- [Lecture 18 - non-isothermal-CSTR.xlsx]
- [TKP4110 Exercise 9 2026.pdf, p. 1]; [TKP4110 Exercise 11 2026.docx]
- [2016H Eksamen.pdf, p. 4]; [2016H Løsning.pdf, pp. 4–6]
- [2017H Solution DEC.pdf, p. 5]
- [2018H Exam problem DEC.pdf, p. 6]; [2023H Exam.pdf, p. 6]
- [2020H Exam_EngBokmålNynorsk.pdf, p. 2]
- [2022H Exam.pdf, p. 4]; [2022H Exam solution.pdf, pp. 4–5]
- [2024H Exam.pdf, p. 8]; [2024H Exam solution.pdf, pp. 3–4]
- [2025H Exam.pdf, p. 2]; [2025H Exam solution.pdf, p. 8]
