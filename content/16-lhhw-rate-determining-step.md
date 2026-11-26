-poons C + D$: $p_Ap_B - p_Cp_D/K_{eq}$), adsorption term (molecular $K_Ap_A$, dissociative $(K_Ap_A)^{0.5}$), exponent $n$ = 0, 1, 2 = number of species in the r.d.s. [Lecture 12.pdf, slide 15]

- **Thermodynamic consistency**: $-RT\ln K_{eq} = \Delta G^0(T) = \Delta H^0 - T\Delta S^0$, and $\ln K_i = \frac{\Delta S^0}{R} - \frac{\Delta H^0}{RT}$ for adsorption, with adsorption entropy and enthalpy both < 0. [Lecture 12.pdf, slide 12]
- **Fast steps after the r.d.s.**: intermediates formed after the r.d.s. are consumed quickly, so their coverages are small and can be dropped from the site balance. [2016H Løsning.pdf, p. 8; 2022H Exam solution.pdf, p. 6]

## Visuals

- **Rate-determining step picture** · process diagram [Lecture 11.pdf, slide 34]
  - Three pairs of horizontal arrows stacked vertically: $r_1/r_{-1}$ long arrows, nearly equal in length (labelled "quasi-equilibrium"); $r_2/r_{-2}$ short arrows (labelled "rate determining"); $r_3/r_{-3}$ long, nearly equal ("quasi-equilibrium").
  - A dashed vertical line marks the net rate $r$. Box at the bottom: $r = r_2 - r_{-2}$.
- **A ⇌ B on a surface** · process diagram [Lecture 11.pdf, slide 27; Lecture 12.pdf, slide 7]
  - Gas A above a grey surface slab ⇄ A* ($k_1/k_{-1}$, "Langmuir adsorption") ⇄ B* ($k_2/k_{-2}$, "elementary process") ⇄ gas B ($k_3/k_{-3}$).
  - Clicking a step highlights it as the r.d.s. and shows the resulting rate law from the table below.
- **Rate laws for each choice of r.d.s. (A ⇌ B)** · table-as-picture [Lecture 11.pdf, slide 38; Lecture 12.pdf, slide 11]
  - Adsorption r.d.s.: $r = \dfrac{k_1N_T(p_A - p_B/K_{eq})}{1 + (1 + 1/K_2)p_B/K_3}$. Surface reaction r.d.s.: $r = \dfrac{k_2N_TK_1(p_A - p_B/K_{eq})}{1 + K_1p_A + p_B/K_3}$. Desorption r.d.s.: $r = \dfrac{k_3N_TK_1K_2(p_A - p_B/K_{eq})}{1 + (1 + K_2)K_1p_A}$.
  - Under each, a mini sketch of the initial rate vs $p_{A0}$ at three temperatures: adsorption r.d.s. gives straight lines through the origin; surface r.d.s. gives saturating curves; desorption r.d.s. gives horizontal lines. [Lecture 12.pdf, slide 13]
- **LHHW template** · table-as-picture [Lecture 12.pdf, slide 15]
  - A green box: $r = \dfrac{(\text{kinetic factor})\cdot(\text{driving force})}{(\text{adsorption term})^n}$, with callouts: "includes $N_T$, k(rds)"; "for A+B ⇌ C+D: $p_Ap_B - p_Cp_D/K_{eq}$"; "molecular: $K_Ap_A$, dissociative: $(K_Ap_A)^{0.5}$"; "n = 0, 1, 2 = number of species in r.d.s.".
- **Interactive plot**: toluene hydrogenation rate from Lecture 13, $-r_T = \dfrac{kp_{H_2}p_T}{1 + K_Tp_T}$ with $k = 142.9$ mmol/(g$_\text{cat}$·atm²·h) and $K_T = 1$ atm⁻¹. Plot $-r_T$ vs $p_T$ (0–25 atm) with the Set D data points overlaid (47, 71.3, 117, 127, 131, 133 at $p_T$ = 0.5, 1, 5, 10, 15, 20 atm; $p_{H_2}$ = 1 atm). Sliders: $p_{H_2}$ from 0.5 to 3 atm and $K_T$ from 0.1 to 10 atm⁻¹. [Lecture 13.pdf, slides 21, 24, 27]

## Equations

### Coverage of a quasi-equilibrated adsorbate

$$\theta_A = K_Ap_A\theta_*\ (\text{molecular}),\qquad \theta_A = \sqrt{K_Ap_{A_2}}\,\theta_*\ (\text{dissociative } A_2 + 2* \rightleftharpoons 2A^*)$$
[Lecture 11.pdf, slide 35; Lecture 12.pdf, slide 15; 2024H Exam solution.pdf, p. 10]

### Site balance

$$1 = \theta_* + \sum_j\theta_j\quad\Rightarrow\quad \theta_* = \frac{1}{1 + \sum_j(\text{adsorption terms})}$$
[Lecture 11.pdf, slide 37]

### A ⇌ B with surface reaction as r.d.s.

$$r = r_2 - r_{-2} = k_2N_T\theta_A - k_{-2}N_T\theta_B = \frac{k_2N_TK_1\left\{p_A - p_B/K_{eq}\right\}}{1 + K_1p_A + p_B/K_3},\qquad K_{eq} = K_1K_2K_3 = \left\{\frac{p_B}{p_A}\right\}_{eq}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $N_T$ | total number of active sites | mol/g$_\text{cat}$ |
| $k_2$ | surface-reaction rate constant | s⁻¹ |
| $K_1$ | adsorption constant of A | bar⁻¹ |
| $K_3$ | equilibrium constant of B* ⇌ B + * (desorption direction) | bar |
| $K_{eq}$ | overall equilibrium constant | – |
[Lecture 11.pdf, slides 35–37; Lecture 12.pdf, slides 8–10]

### General LHHW form

$$r = \frac{(\text{kinetic factor})(\text{driving force})}{(\text{adsorption term})^n}$$
[Lecture 12.pdf, slide 15]

### CO oxidation on Pd (H2024 P3), surface reaction CO* + O* as r.d.s.

$$r_{CO_2} = N_Tk_3\theta_{CO}\theta_O = \frac{N_Tk_3K_1p_{CO}\sqrt{K_2p_{O_2}}}{\left(1 + K_1p_{CO} + \sqrt{K_2p_{O_2}}\right)^2}$$
[2024H Exam solution.pdf, p. 10]

### Methanation with O·S + H₂ as r.d.s. (H2016 P3b-a)

$$-r_{CO} = N_Tk_3\theta_Op_{H_2} = N_T\frac{k_3K_2K_5K_4p_{H_2}^3p_{CO}/p_{CH_4}}{1 + \dfrac{p_{CH_4}}{K_5K_4p_{H_2}^2} + \dfrac{K_2K_5K_4p_{H_2}^2p_{CO}}{p_{CH_4}} + \dfrac{p_{CH_4}}{K_5p_{H_2}}}$$
[2016H Løsning.pdf, p. 7]

### CO methanation on Co (H2022 3a): dual-site r.d.s. between C* (from CO) and H*

$$-r_A = \frac{k_3'K_1K_2^{1/2}p_{CO}p_{H_2}^{1/2}}{\left(1 + K_1p_{CO} + (K_2p_{H_2})^{1/2}\right)^2},\qquad k_3' = C_Tk_3$$
[2022H Exam solution.pdf, p. 6]

## Worked example

**H2024 P3: CO oxidation on Pd** [2024H Exam.pdf, p. 20; 2024H Exam solution.pdf, pp. 10–11]
Mechanism: (1) $CO + * \rightleftharpoons CO^*$; (2) $O_2 + 2* \rightleftharpoons 2O^*$; (3) $CO^* + O^* \to CO_2 + 2*$.

1. **(a) Rate of the r.d.s.**: $r_{CO_2} = N_Tk_3\theta_{CO}\theta_O$. $N_T$ is the total number of active sites (≈ Pd surface atoms) and may be lumped into $k$.
2. Quasi-equilibrium of (1): $k_1p_{CO}\theta_* = k_{-1}\theta_{CO}$, so $\theta_{CO} = K_1p_{CO}\theta_*$.
3. Quasi-equilibrium of (2): $k_2p_{O_2}\theta_*^2 = k_{-2}\theta_O^2$, so $\theta_O = \sqrt{K_2p_{O_2}}\,\theta_*$.
4. Site balance: $\theta_* + \theta_{CO} + \theta_O = 1$, so $\theta_* = \dfrac{1}{1 + K_1p_{CO} + \sqrt{K_2p_{O_2}}}$.
5. Combine: $r_{CO_2} = \dfrac{N_Tk_3K_1p_{CO}\sqrt{K_2p_{O_2}}}{\left(1 + K_1p_{CO} + \sqrt{K_2p_{O_2}}\right)^2}$. The squared denominator comes from the two sites in the r.d.s.
6. **(b) Why CO₂ desorbs immediately**: CO₂ is a stable molecule that binds relatively weakly to most surfaces.
7. **(c) Low T, surface dominated by CO** ($K_1p_{CO} \gg 1$): $\theta_* \approx \frac{1}{K_1p_{CO}}$, so $r_{CO_2} \approx \dfrac{N_Tk_3\sqrt{K_2p_{O_2}}}{K_1p_{CO}}$. Orders: ½ in O₂, −1 in CO. More CO suppresses the rate because O cannot reach the surface.
8. **(d) High T, low coverages** ($\theta_* \approx 1$): $r_{CO_2} \approx N_Tk_3K_1p_{CO}\sqrt{K_2p_{O_2}}$. Orders: ½ in O₂, +1 in CO. (The solution prints $\sqrt{K_1p_{O_2}}$ here; it should be $K_2$.)

## Faded example

**H2016 P3b: CO methanation on Ni, step 3 as r.d.s.** [2016H Eksamen.pdf; 2016H Løsning.pdf, pp. 6–8]
Mechanism: (1) $CO + 3H_2 \to CH_4 + H_2O$ overall; (2) $CO(g) + 2S \rightleftharpoons C\cdot S + O\cdot S$; (3) $O\cdot S + H_2(g) \rightleftharpoons H_2O(g) + S$; (4) $C\cdot S + H_2(g) \rightleftharpoons CH_2\cdot S$; (5) $CH_2\cdot S + H_2(g) \rightleftharpoons CH_4(g) + S$.

1. Step 3 is the r.d.s. and taken as irreversible: $-r_{CO} = N_Tk_3\theta_Op_{H_2}$. You need $\theta_O$.
2. **(try)** Quasi-equilibrium of steps 2, 4 and 5.
   → $K_2 = \dfrac{\theta_C\theta_O}{p_{CO}\theta_*^2}$, $K_4 = \dfrac{\theta_{CH_2}}{p_{H_2}\theta_C}$, $K_5 = \dfrac{p_{CH_4}\theta_*}{p_{H_2}\theta_{CH_2}}$.
3. **(try)** Work backwards from the product side to get $\theta_{CH_2}$ and then $\theta_C$.
   → $\theta_{CH_2} = \dfrac{p_{CH_4}\theta_*}{K_5p_{H_2}}$; $\theta_C = \dfrac{\theta_{CH_2}}{K_4p_{H_2}} = \dfrac{p_{CH_4}\theta_*}{K_5K_4p_{H_2}^2}$.
4. **(try)** Then $\theta_O$ from step 2.
   → $\theta_O = \dfrac{K_2p_{CO}\theta_*^2}{\theta_C} = \dfrac{K_2K_5K_4p_{H_2}^2p_{CO}}{p_{CH_4}}\theta_*$.
5. **(try)** Site balance and the final rate.
   → $\theta_C + \theta_O + \theta_{CH_2} + \theta_* = 1$ gives $\theta_*$, and $-r_{CO} = N_Tk_3\theta_Op_{H_2}$ (see the equation above).
6. **(c) Very low pressures** (all coverages ≈ 0, $\theta_* \approx 1$): $-r_{CO} \propto p_{CO}p_{H_2}^3/p_{CH_4}$. Orders: 1 in CO, 3 in H₂, −1 in CH₄. (With step 4 as r.d.s. instead, the orders are 1 in CO, 2 in H₂, −1 in H₂O.)

## Exam traps

- **The r.d.s. is the only step with a rate constant in the final expression**: all other steps appear only as equilibrium constants $K_i$. [Lecture 11.pdf, slides 34–37]
- **Square the denominator for dual-site steps**: $CO^* + O^*$ uses two sites, so the denominator appears squared ($n = 2$). A single-site r.d.s. gives $n = 1$. [Lecture 12.pdf, slide 15; 2024H Exam solution.pdf, p. 10]
- **Steps after the r.d.s. are in equilibrium with the products**: in H2016, $\theta_C$ and $\theta_{CH_2}$ are found from the product side (CH₄), which gives negative orders in products. Do not build them from CO. [2016H Løsning.pdf, p. 7]
- **Dropping coverages needs a reason**: you may neglect intermediates formed after the r.d.s. (fast consumption) or apply a stated limit (low pressure, one dominant adsorbate). State it. [2016H Løsning.pdf, p. 8; 2022H Exam solution.pdf, p. 6]
- **Typo in the H2024 solution, part d**: $r_{CO_2} = N_Tk_3K_1p_{CO}\sqrt{K_1p_{O_2}}$ should read $\sqrt{K_2p_{O_2}}$. [2024H Exam solution.pdf, p. 11]
- **Initial-rate shapes identify the r.d.s.**: a linear increase with $p_{A0}$ points to adsorption, saturation to surface reaction, and independence of $p_{A0}$ to desorption as the r.d.s. [Lecture 12.pdf, slide 13]
- **Equilibrium constants must be consistent**: $K_{eq} = K_1K_2K_3$ ties the adsorption constants to the gas-phase thermodynamics. [Lecture 11.pdf, slide 36; Lecture 12.pdf, slide 12]

## Past exam tasks

- H2016 P3b: methanation of CO on Ni/Al₂O₃. Rate law with step 3 as r.d.s., with step 4 as r.d.s., and orders at very low pressure. [2016H Eksamen.pdf; 2016H Løsning.pdf, pp. 6–8]
- H2017 P2: CH₄ oxidation on Pd/Al₂O₃ with two 12-step mechanisms. Rate law for mechanism 1 (step 2 r.d.s.) and mechanism 2 (step 7 r.d.s., main intermediates H, O, C), orders in CH₄ and O₂, and an experiment to distinguish them. [2017H Exam DEC.pdf, p. 5; 2017H Solution DEC.pdf, pp. 3–4]
- H2022 3a: CO methanation on Co/Al₂O₃. LH rate expression with the surface reaction as r.d.s., then a procedure to determine $k$ and $K_1$. [2022H Exam.pdf, p. 5; 2022H Exam solution.pdf, pp. 6–7]
- H2024 P3: CO oxidation on Pd. Rate law, why CO₂ desorbs fast, orders at low and high temperature. [2024H Exam.pdf, p. 20; 2024H Exam solution.pdf, pp. 10–11]
- H2025 P6 Q7: an LH rate typically includes an adsorption denominator. [2025H Exam.pdf, p. 5]

## Test yourself

**Q:** For A ⇌ B with _desorption_ of B as the r.d.s., what happens to the initial rate as $p_{A0}$ increases?
**A:** It becomes independent of $p_{A0}$: $r = k'$. [Lecture 12.pdf, slide 13]

**Q:** Lecture 13 toluene data: the rate does not change when $p_M$ or $p_B$ are raised from 0 to 4 atm. What does that mean for the rate law?
**A:** Methane and benzene are only weakly adsorbed ($K_Mp_M \ll 1$, $K_Bp_B \ll 1$), so they drop out of the denominator. [Lecture 13.pdf, slides 21, 23]

**Q:** How are $k$ and $K_T$ obtained from $-r_T = \frac{kp_{H_2}p_T}{1 + K_Tp_T}$ at $p_{H_2} = 1$ atm?
**A:** Linearise: $\frac{1}{-r_T} = \frac{K_T}{kp_{H_2}} + \frac{1}{kp_{H_2}}\frac{1}{p_T}$. The slope 0.007 gives $k = 142.9$ mmol/(g·atm²·h); intercept/slope gives $K_T = 1$ atm⁻¹. [Lecture 13.pdf, slide 27]

**Q:** Why does the H2024 rate law have a squared denominator?
**A:** The r.d.s. $CO^* + O^* \to CO_2 + 2*$ involves two adsorbed species on two sites, so $n = 2$. [2024H Exam solution.pdf, p. 10; Lecture 12.pdf, slide 15]

**Q:** Write the LHHW rate for a dual-site reaction between adsorbed A and B on the same type of site.
**A:** $r = \dfrac{kN_TsK_Ap_AK_Bp_B}{(1 + K_Ap_A + K_Bp_B)^2}$. [Lecture 12.pdf, slide 14]

## Sources

- [Lecture 11.pdf, slides 27, 32–39]
- [Lecture 12.pdf, slides 7–15]
- [Lecture 13.pdf, slides 2–7, 21, 23–27]
- [Lecture 14.pdf, slides 31–35]
- [2016H Eksamen.pdf]; [2016H Løsning.pdf, pp. 6–8]
- [2017H Exam DEC.pdf, p. 5]; [2017H Solution DEC.pdf, pp. 3–4]
- [2022H Exam.pdf, p. 5]; [2022H Exam solution.pdf, pp. 6–7]
- [2024H Exam.pdf, p. 20]; [2024H Exam solution.pdf, pp. 10–11]
- [2025H Exam.pdf, p. 5]--
  slug: 16-lhhw-rate-determining-step
  title: LHHW rate expressions, rate-determining step and quasi-equilibrium
  topic: heterogeneous-catalysis
  exam_weight: medium
  exam_weight_note: "4 of 8 exams (H2016 P3b, H2017 P2, H2022 3a, H2024 P3), always a full derivation; MC H2025 Q7"
  builds_on: [15-catalysis-basics-adsorption, 11-pssh-radical-mechanisms]
  used_in: [17-apparent-order-limiting-cases, 18-site-counting-tof-differential-reactor, 10-lab-reactors-data-analysis]
  sources: ["Lecture 11.pdf", "Lecture 12.pdf", "Lecture 13.pdf", "Lecture 14.pdf", "2016H Eksamen.pdf", "2016H Løsning.pdf", "2017H Exam DEC.pdf", "2017H Solution DEC.pdf", "2022H Exam.pdf", "2022H Exam solution.pdf", "2024H Exam.pdf", "2024H Exam solution.pdf"]

---

## Pretest

**Q:** In an LHHW derivation, which steps are put in quasi-equilibrium?
**A:** All steps except the rate-determining step. Their forward and reverse rates are taken as equal ($r_i = r_{-i}$). [Lecture 11.pdf, slides 34–35]

**Q:** What are the three parts of the general LHHW rate expression?
**A:** $r = \dfrac{(\text{kinetic factor})\cdot(\text{driving force})}{(\text{adsorption term})^n}$. [Lecture 12.pdf, slide 15]

**Q:** What does the exponent $n$ in the adsorption term count?
**A:** The number of sites (species on sites) involved in the rate-determining step: 0, 1 or 2. [Lecture 12.pdf, slide 15]

## Mental model

A catalytic reaction is a chain of elementary steps: adsorption, surface reaction, desorption. [Lecture 11.pdf, slides 27, 32] Usually one of them is much slower than the rest. That rate-determining step (r.d.s.) sets the overall rate, and all the faster steps run back and forth so quickly that they sit essentially at equilibrium. [Lecture 11.pdf, slide 34] So: write the r.d.s. rate in terms of coverages, use the equilibrated steps to express every coverage as $K\cdot p\cdot\theta_*$, then close the system with the site balance. [Lecture 11.pdf, slides 35–37] What comes out always has the same LHHW shape. The numerator holds rate constants and the driving force away from equilibrium. The denominator is an adsorption term raised to the number of sites the r.d.s. needs. [Lecture 12.pdf, slide 15] Changing which step is rate-determining changes the rate law. That is how mechanisms are tested against measured orders. [Lecture 11.pdf, slide 38; 2016H Løsning.pdf, pp. 7–8]

## Concepts and definitions

- **Elementary processes**: the rate expression follows from the rate equation of each step, e.g. $r_1 = k_1p_AN_T\theta_* - k_{-1}N_T\theta_A$. The task is to eliminate the unknown surface occupancies. [Lecture 11.pdf, slide 32]
- **Steady-state assumption (alternative)**: site balance plus $d\theta_A/dt = d\theta_B/dt = 0$ gives a general but long expression, $r = \dfrac{N_Tk_1k_2k_3(p_A - p_B/K_{eq})}{(\dots) + (\dots)p_A + (\dots)p_B}$ with $K_{eq} = K_1K_2K_3$. [Lecture 11.pdf, slide 33]
- **Quasi-equilibrium / rate-determining step**: one step has small net forward and backward rates (r.d.s.); the others are much faster and in "quasi-equilibrium". The overall rate is $r = r_2 - r_{-2}$ when step 2 is rate-determining. [Lecture 11.pdf, slide 34]
- **Other r.d.s.**: the adsorption, surface reaction or desorption step can be the r.d.s.; each gives a different rate law. [Lecture 11.pdf, slide 38; Lecture 12.pdf, slide 11]
- **Initial rate expressions**: forward rates only, product terms negligible. Adsorption r.d.s.: $r = k'p_{A0}$. Surface r.d.s.: $r = \frac{k'p_{A0}}{1 + K_Ap_{A0}}$. Desorption r.d.s.: $r = k'$. [Lecture 12.pdf, slide 13]
- **One-site vs two-site models** (more than one reactant): one-site, single-site reaction $r = kN_T\theta_{AB} = \frac{kN_TK_{AB}p_Ap_B}{1 + K_Ap_A(1 + K_{AB}p_B)}$; one-site, dual-site reaction $r = kN_Ts\theta_A\theta_B = \frac{kN_TsK_Ap_AK_Bp_B}{(1 + K_Ap_A + K_Bp_B)^2}$; two-site model (different sites) $r = kN_Ts\theta_{A*}\theta_{B\#} = \frac{kN_TsK_Ap_AK_Bp_B}{(1 + K_Ap_A)(1 + K_Bp_B)}$. [Lecture 12.pdf, slide 14]
- **LHHW template**: kinetic factor (includes $N_T$, $k_\text{rds}$), driving force (for $A + B \rightlefthar
