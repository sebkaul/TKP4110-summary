---
slug: 14-multiple-reactions-net-rates
title: Multiple reactions — net rates and reactor design
topic: multiple-reactions
exam_weight: low
exam_weight_note: "no stand-alone exam task in 8 exams; the net-rate bookkeeping is used inside PSSH problems (H2018/H2023 P2, H2020 P3, H2025 P2) and Exercise 4 P2"
builds_on: [04-rate-laws-arrhenius, 05-stoichiometry-tables, 07-isothermal-design-algorithm, 13-selectivity-parallel-series, 06-gas-phase-volume-change-equilibrium]
used_in: [11-pssh-radical-mechanisms, 25-multiple-reactions-heat-effects]
sources: ["Lecture 9.pdf", "Lecture 10.pdf", "Lecture 14.pdf", "TKP4110 Exercise 4 2026.pdf"]
---

## Pretest
**Q:** What is the net rate of formation of A when A takes part in reactions 1 and 2?
**A:** The sum over all reactions: $r_A = \sum_i r_{iA} = r_{1A} + r_{2A}$. [Lecture 9.pdf, slide 15]

**Q:** For how many species in each reaction do you need to write a rate law?
**A:** One species per reaction. The others follow from the relative rates. [Lecture 10.pdf, slide 19]

**Q:** In a gas-phase multiple-reaction PFR, how is $C_A$ written without using conversion?
**A:** $C_A = C_{T0}\dfrac{F_A}{F_T}\dfrac{P}{P_0}\dfrac{T_0}{T}$. [Lecture 9.pdf, slide 15; Lecture 10.pdf, slide 29]

## Mental model
With several reactions, one conversion cannot describe the system, so you track every species by its molar flow (or moles). [Lecture 9.pdf, slides 11, 14] The algorithm is the same as before, with more bookkeeping. First, number the reactions and write one mole balance per species. Next, write one rate law per reaction, for a chosen reference species. Then use relative rates to get every species' rate in every reaction, and sum them into net rates. [Lecture 10.pdf, slides 17–21] Stoichiometry now converts flows to concentrations directly. For a liquid that is $C_j = F_j/\varphi_{v0}$. For a gas it is $C_j = C_{T0}F_j/F_T$ (times $P/P_0$, $T_0/T$), with $F_T$ summed over all species. [Lecture 10.pdf, slides 22, 28–29] The result is a set of coupled ODEs (PFR, batch) or algebraic equations (CSTR). An ODE solver handles them, and selectivities come out as ratios of the computed flows. [Lecture 10.pdf, slides 23–24, 30]

## Concepts and definitions
- **Notation $r_{ij}$**: rate of formation of species $j$ in reaction $i$. [Lecture 9.pdf, slide 16; Lecture 14.pdf, slide 25]
- **Mole balance on each species**: flow $dF_j/dV = r_j$; batch $dN_j/dt = r_jV$. [Lecture 9.pdf, slide 14; Lecture 14.pdf, slide 26]
- **Rates, three parts**: (1) a rate law for each reaction, $r_{ij} = k_{ij}f(C_A, C_B, \dots)$; (2) relative rates within each reaction, $\frac{r_{iA}}{-a_i} = \frac{r_{iB}}{-b_i} = \frac{r_{iC}}{c_i} = \frac{r_{iD}}{d_i}$; (3) net rates $r_j = \sum_i r_{ij}$. [Lecture 9.pdf, slide 15; Lecture 10.pdf, slide 3; Lecture 14.pdf, slide 27]
- **Liquid stoichiometry**: $C_j = F_j/\varphi_{v0}$. [Lecture 10.pdf, slide 22]
- **Gas stoichiometry**: $C_j = C_{T0}\frac{F_j}{F_T}\frac{P}{P_0}\frac{T_0}{T}$ with $F_T = \sum F_j$; for no ΔP and isothermal, $y = 1$. [Lecture 10.pdf, slides 28–30]
- **Selectivity in a simulation**: $S_{C/D} = F_C/F_D$, coded with an IF statement so it is not evaluated at $V = 0$, where $F_D = 0$. [Lecture 10.pdf, slides 23–24]

## Visuals
- **The multiple-reaction algorithm** · flowchart [Lecture 10.pdf, slides 17–23]
  - Step 1 "Number each reaction" → Step 2 "Mole balance on each and every species" → Step 3 "Rates": a) net rates, b) rate laws (one species per reaction), c) relative rates, d) combine → Step 4 "Stoichiometry: $C_j = F_j/\varphi_{v0}$ (liquid) or $C_{T0}F_j/F_T$ (gas)" → Step 5 "Parameters" → Step 6 "ODE solver" → output: $F_j(V)$, $S_{C/D}(V)$.
  - Footprint icons "Following the algorithm" as in the slides.
- **Rate matrix for Exercise 4 P2** · table-as-picture [TKP4110 Exercise 4 2026.pdf]
  - Rows: reactions 1, 2, 3. Columns: A, B, C, D, E. Each cell holds $r_{ij}$ (mol/(dm³·min)), coloured red when negative and green when positive. Bottom row: net rates $r_j$.
  - Values computed in the worked example below.
- **Lecture 10 Example A: molar flows along the PFR** · plot [Lecture 10.pdf, slides 16, 23]
  - x-axis: $V$ (dm³), 0–50. y-axis: $F_j$ (mol/min), 0–200. Curves: $F_A$ from 200 falling to about 66; $F_B$ from 200 falling to about 11; $F_C$ rising to a maximum of about 57 near $V \approx 4$ dm³, then falling to about 35; $F_D$ rising to about 20.
  - Second y-axis: $S_{C/D} = F_C/F_D$, falling from about 5 at 10 dm³ to about 1.8 at 50 dm³.
  - These numbers were computed here by integrating the slide-23 ODEs; the slides do not print the Polymath plot.
- **Interactive plot**: Example A, liquid PFR: $A + 2B \to C$ ($-r_{1A} = k_{1A}C_AC_B^2$), $3C + 2A \to D$ ($-r_{2C} = k_{2C}C_C^3C_A^2$), $F_{A0} = F_{B0} = 200$ mol/min, $\varphi_{v0} = 100$ dm³/min, $V$ = 0–50 dm³. Sliders: $k_{1A}$ from 2 to 20 (default 10) and $k_{2C}$ from 3 to 30 (default 15), in the lecture's units. Plot $F_A$–$F_D$ and $S_{C/D}$ vs $V$. [Lecture 10.pdf, slides 16, 22–23]

## Equations

### Mole balances
$$\text{PFR: } \frac{dF_j}{dV} = r_j\qquad \text{Batch: } \frac{dN_j}{dt} = r_jV\qquad \text{CSTR: } V = \frac{F_{j0} - F_j}{-r_j}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $F_j$ | molar flow of species $j$ | mol/min |
| $r_j$ | net rate of formation of $j$ | mol/(dm³·min) |
[Lecture 9.pdf, slide 14; Lecture 1.pdf, slide 35]

### Relative rates within reaction $i$
$$\frac{r_{iA}}{-a_i} = \frac{r_{iB}}{-b_i} = \frac{r_{iC}}{c_i} = \frac{r_{iD}}{d_i}$$
[Lecture 9.pdf, slide 15]

### Net rate
$$r_j = \sum_{i=1}^{q} r_{ij}$$
[Lecture 9.pdf, slide 15; Lecture 10.pdf, slide 18]

### Concentrations from flows
$$\text{Liquid: } C_j = \frac{F_j}{\varphi_{v0}}\qquad \text{Gas: } C_j = C_{T0}\frac{F_j}{F_T}\frac{P}{P_0}\frac{T_0}{T} = C_{T0}\frac{F_j}{F_T}y\ (\text{isothermal}),\qquad F_T = \sum_j F_j$$
| Symbol | Meaning | Unit |
|---|---|---|
| $C_{T0}$ | total inlet concentration $P_0/RT_0$ | mol/dm³ |
| $y$ | $P/P_0$ | – |
[Lecture 10.pdf, slides 22, 28–29]

### Example A: net rates in concentrations
$$\begin{aligned}
r_A &= r_{1A} + r_{2A} = -k_{1A}C_AC_B^2 - \tfrac{2}{3}k_{2C}C_C^3C_A^2\\
r_B &= r_{1B} = -2k_{1A}C_AC_B^2\\
r_C &= r_{1C} + r_{2C} = k_{1A}C_AC_B^2 - k_{2C}C_C^3C_A^2\\
r_D &= r_{2D} = \tfrac{1}{3}k_{2C}C_C^3C_A^2
\end{aligned}$$
For $A + 2B \to C$ (1) and $3C + 2A \to D$ (2), elementary. [Lecture 10.pdf, slides 19–21]

## Worked example
**Exercise 4 P2: individual and net rates in a CSTR, then the reactor volume** [TKP4110 Exercise 4 2026.pdf]
Reactions (liquid, 325 K): (1) $3A \to B + C$, $-r_{1A} = k_{1A}C_A$, $k_{1A} = 0.8$ min⁻¹. (2) $2C + A \to 3D$, $r_{2D} = k_{2D}C_C^2C_A$, $k_{2D} = 0.45$ dm⁶/(mol²·min). (3) $4D + 3C \to 3E$, $r_{3E} = k_{3E}C_DC_C$, $k_{3E} = 0.3$ dm³/(mol·min). In the reactor: $C_A = 0.20$, $C_B = 0.9$, $C_C = 0.50$, $C_D = 0.0065$ mol/dm³.
> GAP: no official solution for Exercise 4 in the files; the numbers below are computed here.
1. **Reaction 1**: $r_{1A} = -0.8\cdot 0.20 = -0.16$. Relative rates $\frac{r_{1A}}{-3} = \frac{r_{1B}}{1} = \frac{r_{1C}}{1}$, so $r_{1B} = r_{1C} = 0.0533$ mol/(dm³·min).
2. **Reaction 2**: $r_{2D} = 0.45\cdot 0.50^2\cdot 0.20 = 0.0225$. From $\frac{r_{2C}}{-2} = \frac{r_{2A}}{-1} = \frac{r_{2D}}{3}$: $r_{2A} = -0.0075$, $r_{2C} = -0.015$, $r_{2B} = 0$.
3. **Reaction 3**: $r_{3E} = 0.3\cdot 0.0065\cdot 0.50 = 9.75\times10^{-4}$. From $\frac{r_{3D}}{-4} = \frac{r_{3C}}{-3} = \frac{r_{3E}}{3}$: $r_{3C} = -9.75\times10^{-4}$, $r_{3D} = -1.3\times10^{-3}$, $r_{3A} = r_{3B} = 0$.
4. **(a)–(c)**: $r_{1A}, r_{2A}, r_{3A}$ = −0.16, −0.0075, 0. $r_{1B}, r_{2B}, r_{3B}$ = 0.0533, 0, 0. $r_{1C}, r_{2C}, r_{3C}$ = 0.0533, −0.015, −0.000975 (all in mol/(dm³·min)).
5. **(d) Net rates**: $r_A = -0.1675$; $r_B = 0.0533$; $r_C = 0.0533 - 0.015 - 0.000975 = 0.0374$ mol/(dm³·min).
6. **(e) Volume** from the A balance with $\varphi_{v0} = 200$ dm³/min and $C_{A0} = 3$ mol/dm³: $V = \dfrac{\varphi_{v0}(C_{A0} - C_A)}{-r_A} = \dfrac{200\cdot 2.8}{0.1675} \approx 3.3\times10^3$ dm³.
7. Cross-check with B (none in the feed): $V = \varphi_{v0}C_B/r_B = 200\cdot 0.9/0.0533 \approx 3.4\times10^3$ dm³. This agrees within the rounding of the given concentrations.

## Faded example
**Lecture 10 Example A: liquid-phase PFR, $A + 2B \to C$, $3C + 2A \to D$** [Lecture 10.pdf, slides 16–24]
Given: equimolar feed, $F_{A0} = F_{B0} = 200$ mol/min, $\varphi_{v0} = 100$ dm³/min, $V = 50$ dm³, $k_{1A} = 10$, $k_{2C} = 15$ (units as on slide 16).
1. **Number the reactions**: (1) $A + 2B \to C$; (2) $3C + 2A \to D$. [slide 17]
2. **Mole balances**: $dF_j/dV = r_j$ for A, B, C, D. [slide 17]
3. **(try)** Rate laws, one species per reaction.
   → $r_{1A} = -k_{1A}C_AC_B^2$ and $r_{2C} = -k_{2C}C_C^3C_A^2$. [slide 19]
4. **(try)** Relative rates.
   → Reaction 1: $r_{1B} = 2r_{1A}$, $r_{1C} = -r_{1A}$. Reaction 2: $r_{2A} = \tfrac23r_{2C}$, $r_{2D} = -\tfrac13r_{2C}$. [slide 20]
5. **(try)** Net rates in concentrations.
   → See the "Example A" equations above. [slide 21]
6. **(try)** Stoichiometry (liquid) and the final ODEs.
   → $C_j = F_j/\varphi_{v0}$, so $\dfrac{dF_A}{dV} = -\dfrac{k_{1A}}{\varphi_{v0}^3}F_AF_B^2 - \dfrac{2k_{2C}}{3\varphi_{v0}^5}F_C^3F_A^2$ and so on. Initial condition at $V = 0$: $F_A = F_B = 200$, $F_C = F_D = 0$. [slides 22–23]
7. Integrate to 50 dm³ with an ODE solver; $S_{C/D} = F_C/F_D$ (IF statement for $V > 0$). Computed here: $F_A \approx 66$, $F_B \approx 11$, $F_C \approx 35$, $F_D \approx 20$ mol/min, $S_{C/D} \approx 1.8$ at the exit. [slides 23–24]

## Exam traps
- **One rate law per reaction, not per species**: pick one species, then use relative rates. Writing independent rate laws for each species double-counts. [Lecture 10.pdf, slide 19]
- **Watch which species $k$ refers to**: $k_{2C}$ is defined on C, so $r_{2A} = \tfrac23r_{2C}$, not $r_{2C}$. [Lecture 10.pdf, slide 20]
- **Typo on Lecture 10, slide 26**: the gas-phase version prints $r_A = -k_{1A}C_AC_B^2 - \tfrac32k_{2C}C_C^3C_A^2$. The relative rates of reaction 2 ($\frac{r_{2A}}{-2} = \frac{r_{2C}}{-3}$) give $\tfrac23$, as on the liquid-phase slide 21.
- **Gas phase: $F_T$ changes**: in $C_j = C_{T0}F_j/F_T$, $F_T$ is the sum of all species' flows and must be updated at every step. [Lecture 10.pdf, slides 28–29]
- **Selectivity at the inlet**: $F_C/F_D$ is undefined at $V = 0$. Start slightly downstream, or use an IF statement. [Lecture 10.pdf, slide 24]
- **Check a CSTR volume with a second species**: with given (rounded) concentrations, two species should give nearly the same $V$. A big mismatch usually means a sign or stoichiometry error. (Computed check in the worked example.)

## Past exam tasks
- No stand-alone multiple-reaction design task in H2016–H2025. The net-rate bookkeeping is required inside the PSSH problems: H2018/H2023 P2 (HBr), H2020 P3 (ethane oxidation), H2025 P2 (ethane radicals). See 11-pssh-radical-mechanisms.
- Exercise 4 P2: individual and net rates of three liquid reactions in a CSTR and the reactor volume (worked example above). [TKP4110 Exercise 4 2026.pdf]
- Exercise 4 P3: stoichiometric table and conversion for acid-catalysed $A + B \to C + D$ in a CSTR (single reaction; see 05-stoichiometry-tables). [TKP4110 Exercise 4 2026.pdf]

## Test yourself
**Q:** For $2A \rightleftharpoons B$ written as (1) $2A \to B$ and (2) $B \to 2A$, with $k_1$ and $k_2$ defined on B, what is $r_A$?
**A:** $r_{1B} = k_1C_A^2$ and $-r_{2B} = k_2C_B$, so $r_A = -2r_{1B} + 2(-r_{2B})$, i.e. $r_A = -2k_1C_A^2 + 2k_2C_B$. (Derived from the relative rates; slides 10–11 pose this as a choice between four forms.) [Lecture 10.pdf, slides 10–11]

**Q:** In Exercise 4 P2, why is $r_{3A} = 0$?
**A:** A does not take part in reaction 3 ($4D + 3C \to 3E$). [TKP4110 Exercise 4 2026.pdf]

**Q:** Write $C_A$ for a gas-phase multiple-reaction PFR, isothermal, without pressure drop.
**A:** $C_A = C_{T0}F_A/F_T$. [Lecture 10.pdf, slides 29–30]

**Q:** In Example A, which reaction consumes the desired product C?
**A:** Reaction 2, $3C + 2A \to D$. That is why $F_C$ passes through a maximum along the reactor. [Lecture 10.pdf, slides 16, 21]

## Sources
- [Lecture 9.pdf, slides 11, 14–16]
- [Lecture 10.pdf, slides 3, 10–11, 16–30]
- [Lecture 14.pdf, slides 24–27]
- [Lecture 1.pdf, slide 35]
- [TKP4110 Exercise 4 2026.pdf]
