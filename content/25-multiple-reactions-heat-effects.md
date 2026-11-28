---
slug: 25-multiple-reactions-heat-effects
title: Multiple reactions with heat effects (PFR/PBR and CSTR)
topic: non-isothermal-design
exam_weight: low
exam_weight_note: "0 of 8 exams; lecture-only (Lecture 19, slides 12–25) with Excel model"
builds_on: [14-multiple-reactions-net-rates, 22-pfr-heat-exchange, 23-cstr-energy-balance, 13-selectivity-parallel-series, 19-energy-balance-enthalpy]
used_in: []
sources: ["Lecture 19 Chapter 8 non-isothemal reactor design.pdf", "Lecture 19 - multiple-reactions-non-isothermal-PFR.xlsx"]
---

## Pretest
**Q:** With two reactions, how many terms does the heat-generation term $Q_g$ have?
**A:** One per reaction: $Q_g = \sum_i r_{ij}\Delta H_{Rij}$, e.g. $r_{1A}\Delta H_{R1A} + r_{2A}\Delta H_{R2A}$. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slide 14]

**Q:** In the mole balances for multiple reactions, do you use conversion X?
**A:** No. Write a mole balance for every species in terms of $F_j$ ("no conversion basis!"). [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slide 15]

**Q:** In $r_{ij}\Delta H_{Rij}$, what must "match"?
**A:** The species j: the rate and the heat of reaction must be given per mole of the same species. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slides 14, 16]

## Mental model
With several reactions the energy balance just sums heat sources: every reaction releases (or absorbs) heat at its own rate, and each contribution is $(\text{rate of reaction } i \text{ per mole of } j)\times(\Delta H \text{ per mole of } j)$. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slides 13–14, 16] Because the reactions share the species, conversion of one reactant no longer describes the system. You integrate $F_A, F_B, F_C, F_D$ and T (plus $T_a$) together. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slides 15, 19–22] Temperature now does double duty. It sets the overall speed, and through the different activation energies it also shifts which reaction wins, so the hot spot directly affects selectivity. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slides 17, 24–25] The heat-exchange options (adiabatic, constant $T_a$, co-current, counter-current) are the same as for a single reaction; only $Q_g$ changes. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slide 23]

## Concepts and definitions
- **$Q_g$, heat generated**: $Q_g = \sum_i r_{ij}\Delta H_{Rij}$ (with $r_{ij} < 0$ and $\Delta H < 0$ for exothermic, the product is positive). [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slides 14, 16]
- **$Q_r$, heat removed**: $Q_r = Ua(T - T_a)$. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slides 14, 22]
- **Solution algorithm**: (1) mole balances for every species; (2) rate laws plus relative and net rates; (3) stoichiometry with $C_j = C_{T0}\frac{F_j}{F_T}\frac{T_0}{T}y$ (gas) or with y = 1 if there is no pressure drop; (4) heat effects. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slides 15–16, 21–22]
- **Relative rates per reaction**: for $aA + bB \to cC$, $\frac{r_{1A}}{-a} = \frac{r_{1B}}{-b} = \frac{r_{1C}}{c}$. Used to express each $r_{ij}$ through one reference rate. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slide 20]
- **Net rate**: $r_j = \sum_i r_{ij}$, e.g. $r_A = r_{1A} + r_{2A}$. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slide 19]
- **Selectivity in the example**: $S_{C/D} = F_C/F_D$. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slides 18, 23]
- **Design questions**: is the reactor volume optimal? What if T must stay below a limit (materials, product stability)? [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slide 25]

## Visuals
- **Flow-rate profiles, co-current vs counter-current** · two-panel plot [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slide 24]
  - x-axis: V (PFR) [L], 0–10. y-axis: F [mol min⁻¹], 0–10.
  - Co-current: $F_B$ starts at 10 and $F_A$ at 5; both drop sharply at V ≈ 3 L to ≈ 0.3 and ≈ 0. $F_C$ rises to ≈ 4.6; $F_D$ stays ≈ 0.1.
  - Counter-current: same shape, but the drop happens at V ≈ 1 L.
- **Temperature profiles, co-current vs counter-current** · two-panel plot [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slide 24]
  - x-axis: V [L]. y-axis: T [K], 0–1500.
  - Co-current: $T_R$ rises from 300 K, spikes to ≈ 1450 K at V ≈ 3 L, then decays to ≈ 480 K. $T_a$ starts at 325 K and rises to ≈ 480 K, meeting $T_R$.
  - Counter-current: spike ≈ 1530 K at V ≈ 1 L; $T_R$ decays to ≈ 325 K. $T_a$ is ≈ 480–490 K at V = 0 and falls to 325 K at V = 10 (coolant inlet).
- **Four heat-exchange cases compared** · table or bar chart [Lecture 19 - multiple-reactions-non-isothermal-PFR.xlsx]

  | Case | ignition at V ≈ (L) | $T_{max}$ (K, Excel) | $T_{out}$ (K) | $S_{C/D}$ (Excel) | $S_{C/D}$ (fine solver, computed here) |
  |---|---|---|---|---|---|
  | adiabatic | 3.3 | 1551 | 1551 | 55.9 | 47.3 |
  | constant $T_a$ = 325 K | 2.9 | 1447 | 325 | 56.6 | 48.8 |
  | co-current | 3.0 | 1447 | 481 | 56.6 | 48.8 |
  | counter-current | 1.0 | 1533 | 325 | 56.4 | 46.2 |

- **Interactive plot**: Lecture 19 liquid PFR, A + 2B → C and 2A + 3C → D.
  - Parameters: $k_{1A}$(300 K) = 40 (dm³/mol)²/min with $E_1$ = 8000 cal/mol; $k_{2C}$(300 K) = 2 (dm³/mol)⁴/min with $E_2$ = 12 000 cal/mol; $\Delta H_{Rx1,B}$ = −15 kcal/mol B; $\Delta H_{Rx2,A}$ = −10 kcal/mol A (slide; the Excel uses −12); $C_{T0}$ = 0.2 mol/dm³; $F_{A0}$ = 5, $F_{B0}$ = 10 mol/min; $C_{P}$ = 10/12/14/16 cal/(mol·K) for A/B/C/D; $T_0$ = 300 K; Ua = 80 cal/(dm³·min·K); $\dot m_c$ = 50 mol/min; $C_{P,cool}$ = 10 cal/(mol·K); V = 0–10 dm³.
  - Toggle: adiabatic / constant $T_a$ / co-current / counter-current. Sliders: $T_{a0}$ 300–400 K, Ua 0–200.
  - Top panel: $F_A, F_B, F_C, F_D$ vs V. Bottom panel: T and $T_a$ vs V. Readouts: $T_{max}$, its location, $S_{C/D}$.
  - For counter-current, shoot on $T_a(V=0)$ so that $T_a(V=10) = T_{a0}$. With 325 K the answer is ≈ 489 K (computed here); the Excel guessed 483.3 K.
  - Use a stiff ODE solver, not fixed-step Euler.
  - [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slides 17–24; Lecture 19 - multiple-reactions-non-isothermal-PFR.xlsx]

## Equations

### PFR/PBR energy balance, multiple reactions
$$\frac{dT}{dV} = \frac{Ua(T_a - T) + \sum_{i=1}^{n} r_{ij}\,\Delta H_{Rx,ij}}{\sum_{j=1}^{m} F_j C_{P,j}} = \frac{Q_g - Q_r}{\sum_j F_jC_{Pj}}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $r_{ij}$ | rate of reaction i, per mole of species j | mol/(dm³·min) |
| $\Delta H_{Rx,ij}$ | heat of reaction i, per mole of j | J/mol j |
| Ua | heat-transfer coefficient × area per volume | J/(dm³·min·K) |
| $F_j$, $C_{P,j}$ | molar flow and heat capacity of species j | mol/min, J/(mol·K) |
Valid for steady state and no shaft work, with every reaction's rate and ΔH referred to the same species. For a PBR, replace V by W and Ua by $Ua/\rho_b$. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slides 13–14, 16]

### Coolant balance
$$\text{co-current: } \frac{dT_a}{dV} = \frac{Ua(T - T_a)}{\dot m_c C_{P,c}},\qquad \text{counter-current: } \frac{dT_a}{dV} = \frac{Ua(T_a - T)}{\dot m_c C_{P,c}}$$
Constant $T_a$: $dT_a/dV = 0$. Counter-current needs shooting on $T_a(0)$. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slide 22; Lecture 19 - multiple-reactions-non-isothermal-PFR.xlsx]

### CSTR energy balance, multiple reactions
$$UA(T_a - T) - F_{A0}\sum_{j=1}^{m}\Theta_jC_{P,j}(T - T_0) + V\sum_{i=1}^{n} r_{ij}\,\Delta H_{Rx,ij} = 0$$
Slide 13 prints this without V. V is needed for dimensional consistency (r is per volume). Solve together with the CSTR mole balances $F_{j0} - F_j + r_jV = 0$ for every species. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slide 13]

### Stoichiometry (liquid, or gas without Δp)
$$C_j = C_{T0}\frac{F_j}{F_T}\frac{T_0}{T}y,\quad F_T = \sum_j F_j;\qquad \text{liquid: } C_j = C_{T0}\frac{F_j}{F_T}$$
The liquid form is what the Excel model uses. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slides 15, 21; Lecture 19 - multiple-reactions-non-isothermal-PFR.xlsx]

## Worked example
**Lecture 19 liquid PFR: A + 2B → C (1) and 2A + 3C → D (2), co-current cooling** [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slides 17–24]
1. **Mole balances**: $dF_j/dV = r_j$ for j = A, B, C, D. [slide 19]
2. **Rate laws**: $r_{1A} = -k_{1A}C_AC_B^2$ and $r_{2C} = -k_{2C}C_A^2C_C^3$, each with $k = k(300)\exp\left[\frac{E}{R}\left(\frac{1}{300} - \frac{1}{T}\right)\right]$. [slides 17, 19]
3. **Relative rates**: $r_{1B} = 2r_{1A}$ and $r_{1C} = -r_{1A}$ (reaction 1); $r_{2A} = \tfrac{2}{3}r_{2C}$ and $r_{2D} = -\tfrac{1}{3}r_{2C}$ (reaction 2). [slide 20]
4. **Net rates**: $r_A = r_{1A} + r_{2A}$, $r_B = r_{1B}$, $r_C = r_{1C} + r_{2C}$, $r_D = r_{2D}$. [slide 19]
5. **Stoichiometry**: liquid, so $C_j = C_{T0}F_j/F_T$ with $C_{T0}$ = 0.2 mol/dm³. [slide 21; Excel]
6. **Heat generation**: ΔH₁ is given per mole B and ΔH₂ per mole A, so $Q_g = r_{1B}\Delta H_{Rx1,B} + r_{2A}\Delta H_{Rx2,A} = 2r_{1A}(-15\,000) + \tfrac{2}{3}r_{2C}(-10\,000)$ cal/(dm³·min). [slides 17, 22; Excel uses the same pairing]
7. **Energy and coolant**: $\frac{dT}{dV} = \frac{Q_g - Ua(T - T_a)}{\sum F_jC_{Pj}}$ and $\frac{dT_a}{dV} = \frac{Ua(T - T_a)}{\dot m_cC_{P,c}}$, with $T(0)$ = 300 K and $T_a(0)$ = 325 K. [slide 22]
8. **Integrate to V = 10 dm³**. Results:
   - Ignition near V ≈ 3 L; T spikes to ≈ 1450 K, then the coolant pulls T and $T_a$ together at ≈ 480 K.
   - $F_A \to 0$, $F_B \to$ 0.33–0.37, $F_C \approx$ 4.5–4.6, $F_D \approx$ 0.08–0.09.
   - [slide 24; Excel]
9. **Selectivity**: Excel $S_{C/D}$ = 56.6. A fine-step solver gives ≈ 48.8 (computed here; the Excel uses explicit Euler with ΔV = 0.005 L, too coarse across the ignition front).

## Faded example
**Same reactor, counter-current coolant** [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slides 22–24; Lecture 19 - multiple-reactions-non-isothermal-PFR.xlsx]
1. **(try)** What changes in the coolant ODE?
   → The sign flips: $dT_a/dV = Ua(T_a - T)/(\dot m_cC_{P,c})$.
2. **(try)** What is unknown at V = 0?
   → $T_a(0)$. The coolant enters at V = 10 with $T_a$ = 325 K, so you guess $T_a(0)$ and iterate until $T_a(10)$ = 325 K (shooting).
3. **(try)** The Excel guess is $T_a(0)$ = 483.3 K. Why does the reactor ignite earlier (V ≈ 1 L) than co-current (≈ 3 L)?
   → At the inlet the coolant is hot (≈ 480–490 K) and heats the feed instead of cooling it, so the rate takes off sooner.
4. Result: $T_{max}$ ≈ 1530 K at V ≈ 1 L; outlet T ≈ 325 K; $S_{C/D}$ ≈ 56 in the Excel and ≈ 46 with the fine solver, the lowest of the four cases. (Computed here: the shooting value with the fine solver is $T_a(0)$ ≈ 489 K.)

## Exam traps
- **Matching species in $r_{ij}\Delta H_{ij}$**: in the example ΔH₁ is per mol **B** and ΔH₂ per mol **A**, so you need $r_{1B} = 2r_{1A}$ and $r_{2A} = \tfrac23 r_{2C}$, not $r_{1A}$ and $r_{2C}$. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slides 14, 17, 20]
- **No conversion variable**: with multiple reactions, X is ambiguous. Balance every $F_j$, and get $F_T$ from the sum. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slide 15]
- **Selectivity vs temperature**: $E_2$ (12 000) > $E_1$ (8000) cal/mol, so high temperature favours the side reaction to D. Hot spots cost selectivity, and the case with the highest $T_{max}$ (counter-current) has the lowest $S_{C/D}$. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slide 17; Excel; fine-solver values computed here]
- **Sign of the coolant ODE** in co- vs counter-current, and shooting for counter-current. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slide 22]
- **Ua units**: slide 18 writes cal/(m³·min·K), but the Excel integrates over V in L with Ua = 80 cal/(min·K) per L. Check that the volume unit matches. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slide 18; Excel]
- **Slide/Excel inconsistencies**: ΔH₂ is −10 kcal/mol A on the slide and −12 in the Excel. The CSTR form on slide 13 lacks the factor V. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slides 13, 17; Excel]
> GAP: no past exam or exercise in the files sets a multiple-reaction energy-balance problem; no solved CSTR multiple-reaction example.

## Past exam tasks
> GAP: no past-exam task (H2016–H2025) on multiple reactions with heat effects.

## Test yourself
**Q:** Write $Q_g$ for the Lecture 19 example in terms of $r_{1A}$ and $r_{2C}$.
**A:** $Q_g = 2r_{1A}\Delta H_{Rx1,B} + \tfrac23 r_{2C}\Delta H_{Rx2,A}$. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slides 17, 20, 22]

**Q:** Why does the adiabatic case end at ≈ 1550 K while the cooled cases end near 325 or 480 K?
**A:** With no heat removal, all the reaction heat stays in the stream ($Q_r$ = 0), so T plateaus once the reactants are used up. With cooling, $Q_r$ pulls T back toward $T_a$ after ignition. [Lecture 19 - multiple-reactions-non-isothermal-PFR.xlsx]

**Q:** The reactions are complete by V ≈ 3 L in the co-current case. What does that say about the design?
**A:** About 7 of the 10 L do nothing useful except cool the stream. That raises slide 25's question of whether the reactor volume is optimal. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slides 24–25]

**Q:** For a CSTR with two reactions, what extra equations do you need beyond the energy balance?
**A:** A mole balance $F_{j0} - F_j + r_jV = 0$ for every species, with net rates from the rate laws and relative rates. Solve everything simultaneously. [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slides 13, 15]

## Sources
- [Lecture 19 Chapter 8 non-isothemal reactor design.pdf, slides 12–25]
- [Lecture 19 - multiple-reactions-non-isothermal-PFR.xlsx, sheets PFR_adiabatic, PFR_heating-Ta-const, PFR_heating-co-current, PFR_heating-coounter-current]
