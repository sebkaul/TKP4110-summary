---
slug: 17-apparent-order-limiting-cases
title: Apparent reaction order and activation energy; limiting cases of LHHW
topic: heterogeneous-catalysis
exam_weight: medium
exam_weight_note: "limiting orders asked on 3 of 8 exams (H2016 P3b-c, H2017 P2.3, H2024 P3c–d)"
builds_on: [16-lhhw-rate-determining-step, 04-rate-laws-arrhenius]
used_in:
  [
    18-site-counting-tof-differential-reactor,
    30-overall-effectiveness-diagnosing-limitations,
  ]
sources:
  [
    "Lecture 12.pdf",
    "Lecture 13.pdf",
    "2016H Løsning.pdf",
    "2017H Exam  DEC.pdf",
    "2017H Solution DEC.pdf",
    "2024H Exam.pdf",
    "2024H Exam solution.pdf",
  ]
---

## Pretest

**Q:** How is the observed order $n_i$ determined from data?
**A:** As the slope of $\ln r$ vs $\ln p_i$: $n_i = \dfrac{\partial\ln r}{\partial\ln p_i}$. [Lecture 12.pdf, slide 16]

**Q:** How is the observed activation energy determined?
**A:** From the slope of $\ln r$ vs $1/T$, which is $-E_a^\text{obs}/R$: $E_a^\text{obs} = RT^2\dfrac{\partial\ln r}{\partial T}$. [Lecture 12.pdf, slide 16]

**Q:** If A is very strongly adsorbed and the surface reaction of A is the r.d.s., what is the order in A?
**A:** Zero: $r = k_2N_T$. [Lecture 12.pdf, slide 26]

## Mental model

For a catalytic reaction, "order" and "activation energy" are not fixed numbers. They are slopes of the LHHW expression and change with how covered the surface is. [Lecture 12.pdf, slides 20, 25] When a reactant hardly sticks, adding more of it fills more sites in proportion, so it acts first order. When it already covers the surface, more pressure changes nothing, so the order is zero. When one species crowds out the other, it can even slow the reaction down: a negative order. [Lecture 12.pdf, slides 21, 26–28; 2024H Exam solution.pdf, p. 11] The temperature dependence also picks up the adsorption enthalpies. Heating desorbs species, which changes the coverage at the same time as the true rate constant increases. The apparent $E_a$ therefore equals the true barrier corrected by $\Delta H_\text{ads}$ terms weighted by coverage. [Lecture 12.pdf, slides 20, 22, 25] The three classic limits (strong adsorption, weak adsorption, inhibitor-dominated) each turn the full LHHW expression into a simple power law. [Lecture 12.pdf, slides 26–28] Taken together, this is the Sabatier principle: the best catalyst binds reactants neither too strongly nor too weakly. [Lecture 12.pdf, slides 23–24]

## Concepts and definitions

- **Observed order**: $n_i = \dfrac{\partial\ln r}{\partial\ln p_i}$, the slope of $\ln r$ vs $\ln p_i$. [Lecture 12.pdf, slide 16]
- **Observed (apparent) activation energy**: $E_a^\text{obs} = RT^2\dfrac{\partial\ln r}{\partial T} = -R\dfrac{\partial\ln r}{\partial(1/T)}$, the slope of $\ln r$ vs $1/T$ times $-R$. [Lecture 12.pdf, slides 16, 20]
- **Dependence on coverage**: both order and activation energy depend strongly on the site coverage, and vary during reaction. [Lecture 12.pdf, slides 20, 25]
- **Pressure dependence (dual-site A + B)**: as $p_A/p_B$ rises from 0.1 to 10, $\theta_A$ rises and $\theta_B$ falls, and the rate passes through a maximum. Left of the maximum the order is positive in $p_A$ and negative in $p_B$; right of it, negative in $p_A$ and positive in $p_B$. [Lecture 12.pdf, slide 21]
- **Temperature dependence**: as $T$ rises, $\theta_A$ and $\theta_B$ fall and $\theta_*$ rises, so the rate passes through a sharp maximum. At low $T$ the order is negative in $p_A$ and positive in $p_B$; at high $T$ it is positive in both. [Lecture 12.pdf, slide 22]
- **Sabatier effect**: catalytic activity vs metal–adsorbate bond strength is a volcano. The optimum interaction is "not too strong, not too weak", which gives the optimum coverage. [Lecture 12.pdf, slide 23]
- **Trends in reactivity of metals**: strong, dissociative adsorption towards the upper left of the transition metals (stable oxides, carbides, nitrides: Cr, Mn, Mo, W, Fe…); weak, molecular adsorption towards the lower right (stable against oxide, carbide, nitride formation: Cu, Ag, Au, Pt…). [Lecture 12.pdf, slide 24]
- **Number of sites can depend on conditions**: $N_T = \dfrac{N_{T0}(K_Ap_A)^{1/2}}{1 + (K_Ap_A)^{1/2}}$; optimal surface concentrations and adsorption strengths. [Lecture 12.pdf, slide 18]

## Visuals

- **Determining order and $E_a^\text{obs}$** · plot, two panels [Lecture 12.pdf, slide 16]
  - Left: $\ln r$ vs $\ln p_i$, rising straight line of data points, "slope = order $n_i$". Right: $\ln r$ vs $1/T$, falling line, "slope = $-E_a^\text{obs}/R$".
- **Pressure dependence of coverages and rate (dual-site A + B)** · plot [Lecture 12.pdf, slide 21]
  - x-axis: $p_A/p_B$, log scale 0.1–10. y-axis: θ and normalised rate, 0–1.
  - $\theta_A$ rising from about 0.2 to about 0.95; $\theta_B$ falling from about 0.75 to about 0.05; $\theta_*$ small (about 0.05–0.15); rate a bell curve peaking near $p_A/p_B \approx 1$.
  - Annotations below: left "reaction order positive in $p_A$, negative in $p_B$"; right "negative in $p_A$, positive in $p_B$".
  - Slide parameters: $E_\text{ads}(A) = E_\text{ads}(B) = 125$ kJ/mol, $s(B) = s(A)$, $E_\text{act} = 50$ kJ/mol, $T = 600$ K, $p_B$ fixed.
- **Temperature dependence of coverages and rate** · plot [Lecture 12.pdf, slide 22]
  - x-axis: $T$ (K), 100–900. y-axis: θ and normalised rate, 0–1.
  - $\theta_A$ falling from about 0.9 (low T); $\theta_B$ a hump around 500–600 K; $\theta_*$ rising steeply above about 600 K towards 1; rate a sharp peak near 650 K.
  - Labels: "reaction order negative in $p_A$, positive in $p_B$" (low T), "positive in $p_A$ and $p_B$" (high T).
  - Slide parameters: $E_\text{ads}(A) = 135$, $E_\text{ads}(B) = 125$, $E_\text{act} = 50$ kJ/mol, $s(B)p_B = 10\,s(A)p_A$.
- **Limiting cases on energy diagrams** · curve sketch, three panels [Lecture 12.pdf, slides 26–28; Lecture 13.pdf, slide 7]
  - Each panel: energy vs reaction coordinate for A(g) + _ → A_ → A‡ → B\*.
  - (1) Strong adsorption of A: the start is the deep A* well, so the barrier measured from A* is $E_a^\text{obs} = E_{a2}$.
  - (2) Weak adsorption: the start is A(g) + _, above A_ by $|\Delta H_A|$; $E_a^\text{obs} = E_{a2} + \Delta H_A$ (smaller, since $\Delta H_A < 0$).
  - (3) Strong adsorption of B: the start is B\* + A, the well under B; $E_a^\text{obs} = E_{a2} + \Delta H_A - \Delta H_B$ (larger).
- **Sabatier volcano** · curve sketch [Lecture 12.pdf, slide 23]
  - x-axis: metal–adsorbate bond strength. y-axis: catalytic activity. A triangle-shaped volcano with its peak labelled "optimum interaction catalyst–adsorbate: not too strong, not too weak".
- **Interactive plot**: dual-site rate $r \propto \dfrac{K_Ap_AK_Bp_B}{(1 + K_Ap_A + K_Bp_B)^2}$ with $\theta_A$, $\theta_B$, $\theta_*$, normalised to their maximum. x-axis: $K_Ap_A/(K_Bp_B)$, log scale 0.1–10. Slider: $K_Bp_B$ from 0.1 to 20 (default 5). Show the local order $n_A = 1 - 2\theta_A$ along the curve. This reproduces the shape of [Lecture 12.pdf, slide 21] in normalised form.
  > GAP: the absolute $K$ and $p$ values behind the slide-21 plot are not given (only adsorption energies and $s(A) = s(B)$), so the plot uses normalised groups.

## Equations

### Observed order and activation energy

$$n_i = \frac{\partial\ln r}{\partial\ln p_i} = p_i\frac{\partial\ln r}{\partial p_i},\qquad E_a^\text{obs} = -R\frac{\partial\ln r}{\partial(1/T)} = RT^2\frac{\partial\ln r}{\partial T}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $n_i$ | apparent order in species $i$ | – |
| $E_a^\text{obs}$ | apparent activation energy | J/mol |
| $r$ | rate | mol/(g·s) |
[Lecture 12.pdf, slides 16, 20]

### Dual-site LH (A_ads + B_ads → AB_ads r.d.s.)

$$r = \frac{N_*kK_AK_Bp_Ap_B}{(1 + K_Ap_A + K_Bp_B)^2},\qquad n_A = 1 - 2\theta_A,\qquad E_a^\text{app} = E_a^\text{rds} + (1 - 2\theta_A)\Delta H_A + (1 - 2\theta_B)\Delta H_B$$
| Symbol | Meaning | Unit |
|---|---|---|
| $N_*$ | number of active sites | mol/g |
| $\Delta H_A$, $\Delta H_B$ | adsorption enthalpies (< 0) | J/mol |
| $E_a^\text{rds}$ | true activation energy of the r.d.s. | J/mol |
Mechanism: A + _ ⇌ A_ads ($K_A$); B + _ ⇌ B_ads ($K_B$); A_ads + B_ads → AB_ads + _ (r.d.s.); AB_ads → AB + _ (fast). [Lecture 12.pdf, slides 17, 19–20; Lecture 13.pdf, slide 6]

### Single-site surface r.d.s. with B as inhibitor

$$r = \frac{k_2N_TK_Ap_A}{1 + K_Ap_A + K_Bp_B},\qquad n_A = 1 - \theta_A,\quad n_B = -\theta_B,\qquad E_a^\text{obs} = E_{a2} + (1 - \theta_A)\Delta H_A - \theta_B\Delta H_B$$
[Lecture 12.pdf, slide 25]

### Limiting cases of the single-site expression

$$
\begin{aligned}
&\text{1. Strong adsorption of A } (K_Ap_A \gg 1): & r &= k_2N_T, & E_a^\text{obs} &= E_{a2}\\
&\text{2. Weak adsorption } (\text{all } K_ip_i \ll 1): & r &= k_2N_TK_Ap_A, & E_a^\text{obs} &= E_{a2} + \Delta H_A\\
&\text{3. Strong adsorption of B } (K_Bp_B \gg 1): & r &= \frac{k_2N_TK_Ap_A}{K_Bp_B}, & E_a^\text{obs} &= E_{a2} + \Delta H_A - \Delta H_B
\end{aligned}
$$

[Lecture 12.pdf, slides 26–28; Lecture 13.pdf, slide 7]

### N₂O decomposition, apparent activation energies

$$\text{Co, Fe: } r = k_1N_Tp_{N_2O}\qquad \text{Cu: } r = \frac{k_1N_Tp_{N_2O}}{1 + k_1/k_2 + K_{CO}p_{CO}} \approx \frac{k_1N_Tp_{N_2O}}{K_{CO}p_{CO}}$$
Apparent $E_a$ (kJ/mol), only N₂O → with CO/N₂O = 2: Co 110 → 115; Cu 138 → 187; Fe 165 → 78. The slide annotates $E_a^\text{obs} = E_{a1}$ and $E_a^\text{obs} = E_{a1} + \Delta H_{CO}$. [Lecture 12.pdf, slide 29] (See Exam traps on the sign.)

## Worked example

**Limiting cases of $r = \dfrac{k_2N_TK_Ap_A}{1 + K_Ap_A + K_Bp_B}$ (surface reaction of A as r.d.s., B adsorbed)** [Lecture 12.pdf, slides 25–28]

1. Coverages: $\theta_A = \dfrac{K_Ap_A}{1 + K_Ap_A + K_Bp_B}$, $\theta_B = \dfrac{K_Bp_B}{1 + K_Ap_A + K_Bp_B}$.
2. **Order in A**: $\ln r = \ln(k_2N_TK_A) + \ln p_A - \ln(1 + K_Ap_A + K_Bp_B)$, so $n_A = 1 - \dfrac{K_Ap_A}{1 + \dots} = 1 - \theta_A$. Likewise $n_B = -\theta_B$. [slide 25]
3. **Activation energy**: with $K_i \propto e^{-\Delta H_i/RT}$, $E_a^\text{obs} = E_{a2} + (1 - \theta_A)\Delta H_A - \theta_B\Delta H_B$. [slide 25]
4. **Case 1, A strongly adsorbed** ($\theta_A \to 1$): $r = k_2N_T$, zero order in A, $E_a^\text{obs} = E_{a2}$. The reaction starts from the A\* well. [slide 26]
5. **Case 2, weak adsorption** ($\theta_A, \theta_B \to 0$): $r = k_2N_TK_Ap_A$, first order in A, $E_a^\text{obs} = E_{a2} + \Delta H_A$. This is lower than $E_{a2}$ because $\Delta H_A < 0$. [slide 27]
6. **Case 3, B strongly adsorbed** ($\theta_B \to 1$): $r = \dfrac{k_2N_TK_Ap_A}{K_Bp_B}$, first order in A, −1 in B, $E_a^\text{obs} = E_{a2} + \Delta H_A - \Delta H_B$. [slide 28]

## Faded example

**H2017 P2: reaction orders for CH₄ oxidation on Pd for two mechanisms** [2017H Exam DEC.pdf, p. 5; 2017H Solution DEC.pdf, pp. 3–4]

1. **Mechanism 1** (step 2, $CH_4^* + * \to CH_3^* + H^*$, is the r.d.s.): $-r_{CH_4} = k_2C_{CH_4^*}C_v$ with $C_{CH_4^*} = K_1p_{CH_4}C_v$.
2. **(try)** Site balance if CH₄* is the main surface species (the intermediates after the r.d.s. are neglected).
   → $C\_{CH_4^*} + C*v = C_t$, so $C_v = \dfrac{C_t}{1 + K_1p*{CH*4}}$ and $-r*{CH*4} = \dfrac{k_2K_1p*{CH*4}C_t^2}{(1 + K_1p*{CH_4})^2}$.
3. **(try)** Orders in CH₄ at low and high $p_{CH_4}$, and in O₂.
   → Low $p_{CH_4}$: 1. High $p_{CH_4}$: −1. O₂: 0, since it does not appear before the r.d.s.
4. **Mechanism 2** (step 7, $C^* + O^* \to CO^* + *$, is the r.d.s., main intermediates H, O, C): the solution chains the equilibria to $C_{C^*} = K_5K_4K_3K_2K_1p_{CH_4}C_v^5/C_H^4$ and $C_O = (K_6p_{O_2})^{1/2}C_v$, with $C_H$ from steps 10–12.
5. **(try)** Orders at low coverage of C, H, O.
   → First order in CH₄ and 1.5 order in O₂ (official answer). Working steps 10–12 through, $C_H \propto p_{H_2O}^{1/2}p_{O_2}^{-1/4}C_v$. That gives $r \propto p_{CH_4}p_{O_2}^{1.5}p_{H_2O}^{-2}$ (the H₂O order is derived here, not stated in the solution).
6. Use (part 4 of the problem): measure orders in a differential reactor, free of diffusion limits, varying one partial pressure with the other in excess. Mechanism 1 predicts order 0 in O₂, mechanism 2 predicts 1.5. [2017H Solution DEC.pdf, p. 4]

## Exam traps

- **"Order" depends on conditions**: always state the limit ("at low $p_{CH_4}$…", "when CO dominates the surface…"). The same rate law gives +1 or −1 in CO for H2024 depending on temperature. [2024H Exam solution.pdf, p. 11; 2017H Solution DEC.pdf, p. 3]
- **Negative orders come from adsorption competition**: a species in the denominator raised to a power at or above its numerator power gives order ≤ 0 when it dominates the surface. [Lecture 12.pdf, slides 21, 28]
- **Dual-site gives $1 - 2\theta$, single-site gives $1 - \theta$**: the squared denominator doubles the coverage correction. [Lecture 12.pdf, slides 20, 25]
- **Sign of $\Delta H$ in $E_a^\text{obs}$**: adsorption enthalpies are negative. Weak adsorption therefore _lowers_ the observed barrier ($E_{a2} + \Delta H_A$), and a strongly adsorbed inhibitor _raises_ it ($-\Delta H_B > 0$). [Lecture 12.pdf, slides 12, 27–28]
- **Sign convention on Lecture 12, slide 29**: for Cu, $r \approx k_1N_Tp_{N_2O}/(K_{CO}p_{CO})$ gives $E_a^\text{obs} = E_{a1} - \Delta H_{CO}$ by the slide-20 rule (larger, matching 138 → 187 kJ/mol). The slide prints "$E_{a1} + \Delta H_{CO}$", which is only consistent if $\Delta H_{CO}$ is taken as a positive heat of adsorption.
- **Low-pressure limit means all coverages → 0**: then $\theta_* \approx 1$ and the order equals the power of each pressure in the numerator, including negative powers of products (H2016: CH₄ order −1). [2016H Løsning.pdf, p. 8]

## Past exam tasks

- H2016 P3b-c: at very low pressures (coverages ≈ 0), orders in CO, H₂, CH₄, H₂O for each r.d.s. choice (1, 3, −1 with step 3; 1, 2, −1 in H₂O with step 4). [2016H Løsning.pdf, p. 8]
- H2017 P2.3: orders in CH₄ and O₂ for mechanisms 1 and 2. [2017H Exam DEC.pdf, p. 5; 2017H Solution DEC.pdf, pp. 3–4]
- H2024 P3c–d: orders in O₂ and CO at low T (CO-covered surface) and at high T (low coverages). [2024H Exam.pdf, p. 20; 2024H Exam solution.pdf, p. 11]

## Test yourself

**Q:** H2024: CO oxidation rate $r = \dfrac{N_Tk_3K_1p_{CO}\sqrt{K_2p_{O_2}}}{(1 + K_1p_{CO} + \sqrt{K_2p_{O_2}})^2}$. Orders when CO covers the surface?
**A:** $n_{O_2} = \tfrac12$, $n_{CO} = -1$. [2024H Exam solution.pdf, p. 11]

**Q:** Same rate law at high temperature (low coverages)?
**A:** $n_{O_2} = \tfrac12$, $n_{CO} = +1$. [2024H Exam solution.pdf, p. 11]

**Q:** For the dual-site rate, what is $n_A$ when $\theta_A = 0.8$?
**A:** $n_A = 1 - 2\cdot 0.8 = -0.6$. (From $n_A = 1 - 2\theta_A$.) [Lecture 12.pdf, slide 20]

**Q:** Why does weak adsorption give a _lower_ observed activation energy than the true barrier?
**A:** $E_a^\text{obs} = E_{a2} + \Delta H_A$ with $\Delta H_A < 0$. Raising $T$ increases $k_2$ but also desorbs A, lowering $\theta_A$, which partly cancels the gain. [Lecture 12.pdf, slide 27]

**Q:** What does the Sabatier principle say about the best catalyst?
**A:** The metal–adsorbate interaction should be neither too strong nor too weak, which gives the optimum coverage and the maximum activity. [Lecture 12.pdf, slide 23]

## Sources

- [Lecture 12.pdf, slides 16–30]
- [Lecture 13.pdf, slides 6–7]
- [2016H Løsning.pdf, p. 8]
- [2017H Exam DEC.pdf, p. 5]; [2017H Solution DEC.pdf, pp. 3–4]
- [2024H Exam.pdf, p. 20]; [2024H Exam solution.pdf, p. 11]
