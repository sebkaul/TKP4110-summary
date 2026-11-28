---
slug: 22-pfr-heat-exchange
title: PFR/PBR with heat exchange — constant Ta, co-current and counter-current coolant
topic: non-isothermal-design
exam_weight: low
exam_weight_note: "0 of 8 exams numerically; MC H2025 Q13 (hot spot) and Q15 (co-current profile); Exercise 11"
builds_on: [19-energy-balance-enthalpy, 20-adiabatic-equilibrium-conversion, 21-interstage-cooling-converters]
used_in: [25-multiple-reactions-heat-effects]
sources: ["Lecture 17 Chapter 11 non-isothermal reactor design.pdf", "Lecture 18 Chapter 8 non-isothemal reactor design.pdf", "Lecture 17 - Equilibrium reaction - polytropic PFR.xlsx", "Lecture 18 - non-isothermal-PFR.xlsx", "TKP4110 Exercise 11 2026.docx", "2025H Exam.pdf", "2025H Exam solution.pdf"]
---

## Pretest
**Q:** Which three coupled ODEs describe a PFR with heat exchange?
**A:** $dX/dV$ (a function of T via Arrhenius and $K_{eq}(T)$), $dT/dV$ (a function of X via $\Delta H_{Rx}$, and of $T_a$), and $dT_a/dV$ (a function of T, or zero for constant $T_a$). [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slides 17, 26]

**Q:** In an exothermic PFR, why does a hot spot typically form?
**A:** Because the reaction rate increases as the temperature rises. [2025H Exam solution.pdf, p. 11, Q13]

**Q:** With a co-current heat exchanger, how does the reactor temperature behave along the length?
**A:** It converges towards the coolant temperature along the reactor. [2025H Exam solution.pdf, p. 11, Q15]

## Mental model
In a cooled tube, each slice of volume gains heat from reaction and loses heat through the wall. The difference changes the temperature of the flowing mixture. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slides 19–22] Near the inlet the reactants are concentrated, so heat generation outruns removal and T climbs. That speeds up the reaction further, which is the positive feedback behind the hot spot. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 22; 2025H Exam solution.pdf, p. 11] Further down, the reactants are used up and generation falls, so the wall wins and T drops back towards the coolant. For an equilibrium reaction this cooling is useful: it raises $X_{eq}$ at the outlet. [Lecture 17 - Equilibrium reaction - polytropic PFR.xlsx] How the coolant itself behaves depends on the layout. A large coolant flow keeps $T_a$ constant. Co-current coolant warms alongside the reactants, so the two temperatures approach each other. Counter-current coolant enters at the far end, which turns the problem into a boundary-value problem: you guess $T_a$ at $V = 0$ and iterate. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slides 23–25, 28]

## Concepts and definitions
- **Heat added to a slice**: $\Delta\dot Q = U\Delta A(T_a - T) = Ua(T_a - T)\Delta V$; $U$ is the overall heat transfer coefficient (kJ/(s·m²·K)). [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 19]
- **$a$**: heat-exchange area per reactor volume. For a tube of diameter D, $a = \Delta A/\Delta V = \pi D\Delta L/(\frac{\pi D^2}{4}\Delta L) = 4/D$ (m⁻¹). [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 18; Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 7]
- **Constant $T_a$**: "ambient", or an infinite amount of coolant. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 18]
- **Rate of heat generation and removal**: $\dot Q_g = (-\Delta H_R)(-r_A)$ and $\dot Q_r = Ua(T - T_a)$ (per volume); $dT/dV = (\dot Q_g - \dot Q_r)/\sum F_iC_{Pi}$. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 22]
- **Co-current vs counter-current**: in co-current flow the coolant and reactants enter at the same end; in counter-current flow they enter at opposite ends. The ΔT profiles differ (sketch on the slide). [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 23]
- **Counter-current solution**: the equations are the same as for co-current except that $dT_a/dV$ changes sign. Guess $T_a$ at $V = 0$, integrate, and check that $T_a$ at $V = V_f$ matches the coolant inlet temperature; if not, re-guess (iterative, shooting). [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slides 25, 28]
- **PBR form**: replace $V$ by $W$ and $Ua$ by $Ua/\rho_b$. For multiple reactions, use molar flows and sum $r_{ij}\Delta H_{Rx,ij}$. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 27]

## Visuals
- **Cooled PFR slice** · cross-section [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slides 17–18]
  - Tube-in-tube: inner tube with $F_A$, $F_i$, $T_R$ flowing right; outer annulus with coolant $\dot m_c$, $H_C$, $T_a$. A slice between $V$ and $V + \Delta V$.
  - Heat arrow across the wall labelled $Ua(T_a - T)\Delta V$. Side annotations: $\Delta A = \pi D\Delta L$, $\Delta V = \frac{\pi D^2}{4}\Delta L$, $a = 4/D$.
- **Co-current vs counter-current temperature profiles** · curve sketch, two panels [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 23]
  - Both: x-axis position x, y-axis T. Upper curve "T hot side", lower curve "T cool side".
  - Co-current: the gap ΔT shrinks steadily along x and the curves converge. Counter-current: the curves stay roughly parallel, with ΔT more uniform.
- **Excel results: cooled exothermic $A \rightleftharpoons B$ PFR** · plot, three small panels [Lecture 17 - Equilibrium reaction - polytropic PFR.xlsx]
  - All: x-axis $l/l_0$ (0–1). y-axes: X (0–1, with $X_{eq}$ dashed) and T, $T_a$ (K).
  - Constant $T_a$ = 340 K, $T_\text{in}$ = 450 K: T rises to a hot spot of 458.6 K at $l/l_0 \approx 0.25$, then falls to 434.5 K. X = 0.748 at the exit.
  - Co-current, $T_{a,0}$ = 390 K, $T_\text{feed}$ = 430 K: T rises to about 450 K while $T_a$ warms to 428 K, and the two converge. X = 0.713.
  - Counter-current, $T_\text{feed}$ = 450 K, coolant leaving at the reactor inlet at 390 K and entering at the end at 250.8 K (found by shooting): hot spot 463.9 K at $l/l_0 \approx 0.28$, exit T 428.6 K. X = 0.746.
  - Reference line: adiabatic from 435 K gives X = 0.655 (page 21).
- **Excel results: endothermic acetone cracking with heating** · plot, four small panels [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slides 10–12; Lecture 18 - non-isothermal-PFR.xlsx]
  - x-axis: volume (L), 0–5. Adiabatic: T falls from 1035 K to about 900 K and X stalls at 25.2 %. $T_a$ = 1050 K constant: X = 94.2 %. Co-current, $T_{a,in}$ = 1050 K: X = 86.3 %. Counter-current, $T_{a,in}$ = 1050 K: X = 88.8 %.
- **Interactive plot**: Lecture 17 exothermic system. $k_1 = 5\cdot10^6e^{-50\,000/RT}$, $k_2 = 10^{12}e^{-100\,000/RT}$, $C_{A0} = 1000$ mol/m³, $F_{A0} = 500$ mol/s, $c_p = 1000$ J/(mol·K), $\Delta_RH = -50$ kJ/mol, $Ua = 4000\cdot 400 = 1.6\cdot10^6$ W/(m³·K), $\dot m_c = 50$ kg/s, $c_{p,C} = 4184$ J/(kg·K), $V$ = 0–0.15 m³. Model: $dX/dV = (k_1(1-X) - k_2X)C_{A0}/F_{A0}$; $dT/dV = [50\,000(-r_A) - Ua(T - T_a)]/(F_{A0}c_p)$; $dT_a/dV = Ua(T - T_a)/(\dot m_cc_{p,C})$ (co-current) or 0 (constant). Controls: mode (constant / co-current), $T_\text{in}$ 400–480 K, $T_a$ (or $T_{a,0}$) 300–420 K, $Ua$ scale 0.1–2×. Plot X, $X_{eq}(T)$, T and $T_a$, and mark the hot spot. Checkpoints: constant mode at 450/340 K gives X = 0.748 and a hot spot at 458.6 K; co-current at 430/390 K gives X = 0.713. [Lecture 17 - Equilibrium reaction - polytropic PFR.xlsx]

## Equations

### Energy balance on a PFR slice
$$\sum F_iH_i\Big|_V - \sum F_iH_i\Big|_{V+\Delta V} + Ua(T_a - T)\Delta V = 0\;\Rightarrow\; -\frac{d\sum F_iH_i}{dV} + Ua(T_a - T) = 0$$
[Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 19]

### Temperature profile
$$\frac{dT}{dV} = \frac{(-\Delta H_R)(-r_A) - Ua(T - T_a)}{\sum F_iC_{Pi}} = \frac{r_A\Delta H_R - Ua(T - T_a)}{F_{A0}\left(\sum\Theta_iC_{Pi} + \Delta C_PX\right)}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $U$ | overall heat transfer coefficient | W/(m²·K) |
| $a$ | heat-exchange area per volume ($4/D$) | m⁻¹ |
| $T_a$ | coolant (or heating medium) temperature | K |
| $\sum F_iC_{Pi}$ | heat capacity flow of the reacting stream | W/K |
Uses $dH_i/dV = C_{Pi}\,dT/dV$, $dF_i/dV = \nu_i(-r_A)$ and $\sum\nu_iH_i = \Delta H_{Rx}$. No phase change, constant $C_{Pi}$. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slides 20–22; Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 9]

### Coolant balance
$$\text{Constant: } \frac{dT_a}{dV} = 0\qquad \text{Co-current: } \frac{dT_a}{dV} = \frac{Ua(T - T_a)}{\dot m_cC_{Pc}},\ T_a(0) = T_{a0}\qquad \text{Counter-current: } \frac{dT_a}{dV} = \frac{Ua(T_a - T)}{\dot m_cC_{Pc}},\ T_a(V_f) = T_{a0}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $\dot m_c$ | coolant mass flow | kg/s |
| $C_{Pc}$ | coolant heat capacity | J/(kg·K) |
[Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slides 24–25, 28; Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 9]

### PBR in terms of catalyst weight
$$\frac{dT}{dW} = \frac{r_A'\Delta H_{Rx}(T) - \frac{Ua}{\rho_b}(T - T_a)}{\sum F_iC_{Pi}}$$
For multiple reactions, replace $r_A'\Delta H_{Rx}$ by $\sum_i r_{ij}\Delta H_{Rx,ij}$. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 27]

## Worked example
**Lecture 17 Excel: exothermic $A \rightleftharpoons B$ in a cooled PFR (constant $T_a$)** [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slides 18–22, 28; Lecture 17 - Equilibrium reaction - polytropic PFR.xlsx, sheet "PFR_cooling_Ta-const."]
Given: $T_\text{in}$ = 450 K, $T_a$ = 340 K, $U$ = 4000 W/(m²·K), $a$ = 400 m⁻¹, $F_{A0}$ = 500 mol/s, $C_{A0}$ = 1000 mol/m³, $c_p$ = 1000 J/(mol·K) for A and B, $\Delta_RH$ = −50 kJ/mol, kinetics as above, V = 0.15 m³.
1. **Mole balance**: $\dfrac{dX}{dV} = \dfrac{-r_A}{F_{A0}}$ with $-r_A = C_{A0}[k_1(1-X) - k_2X]$.
2. **Energy balance**: $\Delta C_P = 0$ (equal $c_p$), so $\sum F_iC_{Pi} = F_{A0}c_p = 5\cdot10^5$ W/K. Then $\dfrac{dT}{dV} = \dfrac{50\,000(-r_A) - 1.6\cdot10^6(T - 340)}{5\cdot10^5}$.
3. **Coolant**: constant, $T_a$ = 340 K.
4. **Solve** with Euler steps of ΔV = 0.001 m³ (as in the sheet).
5. **Near the inlet**: $-r_A$ is large, so generation > removal and T rises to a **hot spot of 458.6 K at V ≈ 0.037 m³** (X ≈ 0.45).
6. **Downstream**: the reactant is depleted, removal wins, and T falls to 434.5 K at the exit, where $X_{eq}$ = 0.837.
7. **Result**: X = 0.748. That is higher than one adiabatic PFR (0.655) and slightly above three adiabatic stages with interstage cooling (0.729) of the same total volume. [Lecture 17 - Equilibrium reaction - polytropic PFR.xlsx]

## Faded example
**Exercise 11(d): ODEs for an adiabatic-turned-cooled PBR, first-order gas-phase $A \to B + C$** [TKP4110 Exercise 11 2026.docx]
Given: pure A, 20 dm³/s at 10 bar and 450 K; $\Delta P = 0$; $C_{PA}$ = 40, $C_{PB}$ = 25, $C_{PC}$ = 15 J/(mol·K); $H^0_A$ = −70, $H^0_B$ = −50, $H^0_C$ = −40 kJ/mol (273 K); $k = 0.133\exp\!\left[\frac{E}{R}\left(\frac{1}{450} - \frac{1}{T}\right)\right]$ dm³/(s·kg cat), E = 31.4 kJ/mol; coolant at 50 °C; $Ua/\rho_B$ = 0.8 J/(s·K·kg cat).
> GAP: no solution for Exercise 11 in the files; the setup below is derived here with the course equations.
1. **(try)** $\Delta H_{rx}$ and $\Delta C_P$.
   → $\Delta H_{rx} = -50 - 40 - (-70) = -20$ kJ/mol (exothermic); $\Delta C_P = 25 + 15 - 40 = 0$.
2. **(try)** $C_{A0}$, $F_{A0}$ and $\varepsilon$.
   → $C_{A0} = P/RT = 10/(0.082\cdot 450) = 0.271$ mol/dm³; $F_{A0} = 20\cdot 0.271 = 5.42$ mol/s; $\varepsilon = 1\cdot(1 + 1 - 1) = 1$.
3. **(try)** Mole balance.
   → $\dfrac{dX}{dW} = \dfrac{-r_A'}{F_{A0}}$ with $-r_A' = kC_{A0}\dfrac{1-X}{1+X}\dfrac{T_0}{T}$.
4. **(try)** Energy balance.
   → $\dfrac{dT}{dW} = \dfrac{(-r_A')(20\,000) - 0.8(T - 323)}{F_{A0}C_{PA}}$, with $\sum\Theta_iC_{Pi} = C_{PA} = 40$ and $\Delta C_P = 0$.
5. Initial conditions: $X = 0$, $T = 450$ K at $W = 0$. Integrate until X = 0.8 (optional Python part). For the adiabatic case (a), drop the $Ua/\rho_B$ term, which gives $T = 450 + 500X$. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slides 3, 27]

## Exam traps
- **Sign convention**: the heat-removal term is $-Ua(T - T_a)$, which is positive heat *added* when $T_a > T$. Write the generation term as $(-\Delta H_R)(-r_A)$ so that both are positive for an exothermic reaction. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slides 19, 22]
- **Counter-current is a boundary-value problem**: the coolant inlet temperature is known at $V_f$, not at $V = 0$. You must guess $T_a(0)$ and iterate. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slides 25, 28]
- **The co-current $dT_a/dV$ sign flips for counter-current**: $(T - T_a)$ becomes $(T_a - T)$. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slides 24–25]
- **Hot spot comes from Arrhenius feedback**, not axial dispersion or feed fluctuations. [2025H Exam solution.pdf, p. 11, Q13]
- **Compare like with like**: in the Lecture 17 workbook the co-current case uses $T_\text{feed}$ = 430 K while the constant-$T_a$ and counter-current cases use 450 K. Their conversions (0.713 vs 0.748, 0.746) do not isolate the coolant layout. [Lecture 17 - Equilibrium reaction - polytropic PFR.xlsx]
- **PBR: divide $Ua$ by the bulk density**: on a catalyst-weight basis the heat term is $\frac{Ua}{\rho_b}(T - T_a)$. Exercise 11 gives $Ua/\rho_B$ directly. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 27; TKP4110 Exercise 11 2026.docx]

## Past exam tasks
- H2025 P6 Q13: cause of the hot spot in an exothermic non-isothermal PFR (rate increases with T). [2025H Exam.pdf, p. 5]
- H2025 P6 Q15: PFR temperature profile with a co-current heat exchanger (converges towards the coolant temperature). [2025H Exam.pdf, p. 5]
- Exercise 11: X and T vs catalyst mass in an adiabatic PBR, adiabatic CSTR, CSTR with UA = 500 J/(s·K), PBR ODEs with $Ua/\rho_B$ = 0.8, optional Python solution. [TKP4110 Exercise 11 2026.docx]

## Test yourself
**Q:** For a tube of 2.4 cm diameter, what is $a$?
**A:** $a = 4/D = 4/0.024 \approx 167$ m⁻¹. Lecture 18 uses $a$ = 150 m⁻¹ for its 2.4 cm tubes; the slide prints both. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 18; Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 7]

**Q:** Write $dT/dV$ for a PFR with constant $T_a$ and $\Delta C_P = 0$.
**A:** $\dfrac{dT}{dV} = \dfrac{(-\Delta H_R)(-r_A) - Ua(T - T_a)}{F_{A0}\sum\Theta_iC_{Pi}}$. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 22]

**Q:** Why does the endothermic acetone reactor reach 94.2 % with $T_a$ = 1050 K but only 25.2 % adiabatically?
**A:** Adiabatically the temperature falls as the reaction absorbs heat, which kills the rate. Heating at 1050 K keeps T high, so k stays large. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slides 10–11]

**Q:** In the counter-current Lecture 17 case, what coolant inlet temperature at the reactor end was needed to give 390 K at the reactor inlet?
**A:** About 250.8 K, found iteratively. [Lecture 17 - Equilibrium reaction - polytropic PFR.xlsx, sheet "PFR_cooling_counter-current"]

## Sources
- [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slides 3, 15–28]
- [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slides 5–12]
- [Lecture 17 - Equilibrium reaction - polytropic PFR.xlsx, sheets PFR_cooling_Ta-const., PFR_cooling_co-current, PFR_cooling_counter-current]
- [Lecture 18 - non-isothermal-PFR.xlsx]
- [TKP4110 Exercise 11 2026.docx]
- [2025H Exam.pdf, p. 5]; [2025H Exam solution.pdf, p. 11]
