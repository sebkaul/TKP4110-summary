-ite coverage $\theta_A$\*\*: sites occupied by A / total sites. [Lecture 11.pdf, slide 25]

- **Langmuir assumptions**: uniform surface (no heterogeneity), a discrete number of sites, no interaction between adsorbed species. [Lecture 11.pdf, slide 29; Lecture 12.pdf, slide 5]
- **Why Langmuir is generally used**: although nonlinear it is mathematically simple, has a simple physical interpretation, and is rather broadly applicable (multicomponent adsorption; non-uniform surfaces via a "compensation effect", because very weak and very strong sites do not contribute much to the rate). It is often not satisfactory for microporous media such as activated carbons. [Lecture 11.pdf, slide 31]
- **Role of the catalyst on the rate**: reactant concentrations affect the rate through adsorption/complexation; an alternative reaction path changes the rate constant; but other components adsorb too and block sites, and the number of active sites is fixed. So a different form of rate expression is expected. [Lecture 12.pdf, slide 3]
- **Surface reaction types**: Langmuir–Hinshelwood (both adsorbed): single site $A\cdot S \rightleftharpoons B\cdot S$; dual site $A\cdot S + S \rightleftharpoons B\cdot S + S$; dual site with two reactants $A\cdot S + B\cdot S \rightleftharpoons C\cdot S + D\cdot S$; dual site with different sites $A\cdot S_1 + B\cdot S_2 \rightleftharpoons C\cdot S_1 + D\cdot S_2$. Eley–Rideal: $A\cdot S + B(g) \rightleftharpoons C\cdot S + D(g)$. [Lecture 11.pdf, slide 39]
- **Catalyst accelerates reaction by** lowering the activation energy. [2025H Exam solution.pdf, p. 10, Q2]

## Visuals

- **Seven steps of a catalysed reaction in a fixed bed** · cross-section [Lecture 11.pdf, slide 16]
  - Left: a fixed-bed reactor tube with arrow A in, P out. Zoom into one porous pellet (red, worm-like pores), then into one pore.
  - Numbered arrows: 1 through the boundary layer to the outer surface; 2 into the pore; 3 adsorption on a site; 4 surface reaction A* → P*; 5 desorption; 6 out of the pore; 7 back through the film to the bulk.
  - Side legend listing the seven steps by name. Colour steps 1, 7 (film), 2, 6 (pore) and 3–5 (chemistry) differently; these groups map to pages 26, 29 and 16.
- **Energy diagram with and without a catalyst** · curve sketch [Lecture 11.pdf, slides 15, 19–20]
  - x-axis: reaction coordinate. y-axis: energy (potential energy / ΔG).
  - Uncatalysed (black): one high hump of height $E_a$ from reactants to products. Catalysed (red): bonding well (A* + B* on the catalyst), lower hump(s) via an intermediate, then separation (P desorbs). Same start and end levels, so the same ΔG.
  - Labels: "$E_a$", "$E_a$ catalyzed", "ΔG", "bonding · reaction · separation".
- **CO oxidation on a catalyst** · process diagram [Lecture 11.pdf, slide 22]
  - CO and O₂ above a green "catalyst" slab → adsorption (CO upright, O₂ split into two O atoms) → reaction (CO* + O*) → desorption of CO₂. Recycle arrow back to the start.
  - Caption question from the slide: "What is the most essential thing that the catalyst does?"
- **Langmuir isotherm family** · plot [Lecture 11.pdf, slide 29; Lecture 12.pdf, slide 5]
  - x-axis: $p_A$ (bar), 0–1. y-axis: $\theta_A$ (–), 0–1.
  - Four curves for $K_A$ = 100, 10, 1.0, 0.1 bar⁻¹: the steepest saturates almost immediately; 0.1 is nearly a straight line.
  - Formula: $A + * \rightleftharpoons A^*$, $\theta_A = \frac{K_Ap_A}{1 + K_Ap_A}$.
- **Multicomponent adsorption / inhibition** · process diagram [Lecture 11.pdf, slide 30; Lecture 12.pdf, slide 6]
  - A gas of red, blue and yellow spheres above a gridded surface with mixed occupied sites. Arrows labelled "Inhibitors" point to the extra species competing for sites.
  - Formula: $\theta_A = \frac{K_Ap_A}{1 + K_Ap_A + \sum K_ip_i}$.
- **Interactive plot**: Langmuir coverage $\theta_A$ vs $p_A$ (0–1 bar). Sliders: $K_A$ on a log scale from 0.1 to 100 bar⁻¹ (default 1) and inhibitor strength $K_Ip_I$ from 0 to 10 (default 0). Draw $\theta_A = \frac{K_Ap_A}{1 + K_Ap_A + K_Ip_I}$ and the free-site fraction $\theta_* = \frac{1}{1 + K_Ap_A + K_Ip_I}$. The $K_A$ range is taken from the four isotherms on [Lecture 11.pdf, slide 29].

## Equations

### Langmuir isotherm (single component, molecular)

$$A + * \rightleftharpoons A^*,\qquad \theta_A = \frac{K_Ap_A}{1 + K_Ap_A}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $\theta_A$ | fractional coverage of A | – |
| $K_A$ | adsorption equilibrium constant | bar⁻¹ |
| $p_A$ | partial pressure of A | bar |
Uniform surface, discrete number of sites, no interaction between adsorbates. [Lecture 11.pdf, slides 25, 29]

### Multicomponent Langmuir adsorption

$$\theta_A = \frac{K_Ap_A}{1 + K_Ap_A + \sum_i K_ip_i}$$
Other adsorbing species ($i$) act as inhibitors. [Lecture 11.pdf, slide 30; Lecture 12.pdf, slide 6]

### Quasi-equilibrated adsorption step

$$r_1 = r_{-1}:\; k_1p_AN_T\theta_* = k_{-1}N_T\theta_A\;\Rightarrow\;\theta_A = K_1p_A\theta_*,\quad K_1 = \frac{k_1}{k_{-1}}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $N_T$ | total number of active sites | mol (or mol/g) |
| $\theta_*$ | fraction of free sites | – |
| $k_1$, $k_{-1}$ | adsorption / desorption rate constants | bar⁻¹s⁻¹ / s⁻¹ |
[Lecture 11.pdf, slides 32, 35; Lecture 12.pdf, slide 8]

### Site balance

$$1 = \theta_* + \sum_j \theta_j\qquad\Rightarrow\qquad \theta_* = \frac{1}{1 + \sum_j K_jp_j}$$
[Lecture 11.pdf, slides 33, 37; Lecture 12.pdf, slide 10]

### Dissociative adsorption term (from the LHHW template)

$$\text{molecular: } K_Ap_A\qquad \text{dissociative: } (K_Ap_A)^{0.5}$$
In the LHHW adsorption term, a dissociatively adsorbing species ($A_2 + 2* \rightleftharpoons 2A^*$) enters as the square root. [Lecture 12.pdf, slide 15] Example: $\theta_O = \sqrt{K_2p_{O_2}}\,\theta_*$ for $O_2 + 2* \rightleftharpoons 2O^*$. [2024H Exam solution.pdf, p. 10]

### Rate per active site (kinetic picture)

$$r = k_+c_A^\text{ads}s\theta_B - k_-c_C^\text{ads}s\theta_C$$
Forward rate = "amount of A adsorbed" × "chance of adjacent B adsorbed" × "chance to succeed". The adsorbed concentrations differ from the gas-phase ones, and so do the component ratios. [Lecture 11.pdf, slide 28]

### Catalyst activity

$$A_\text{cat} = \frac{W_\text{cat}}{m_K}\left[\frac{\text{mol}}{g_\text{cat}\,s}\right],\qquad A^\text{specific}_\text{ACom} = \frac{W_\text{ACom}}{S_\text{ACom}}\left[\frac{\text{mol}}{m^2_\text{ACom}\,s}\right],\qquad \text{TOF} = \frac{W_K}{N_{AS}}\left[\frac{1}{s}\right]$$
| Symbol | Meaning | Unit |
|---|---|---|
| $W$ | reaction rate (amount converted per time) | mol/s |
| $m_K$ | catalyst mass | g |
| $S_\text{ACom}$ | surface area of the active component | m² |
| $N_{AS}$ | number of active sites | mol |
[Lecture 11.pdf, slide 17] (Full treatment on 18-site-counting-tof-differential-reactor.)

## Worked example

**Derive the site coverages for A ⇌ B on a surface with quasi-equilibrated adsorption of A and B** [Lecture 11.pdf, slides 27, 32–37; Lecture 12.pdf, slides 7–10]
Elementary steps: (1) $A + * \rightleftharpoons A^*$ ($k_1/k_{-1}$); (2) $A^* \rightleftharpoons B^*$ ($k_2/k_{-2}$); (3) $B^* \rightleftharpoons B + *$ ($k_3/k_{-3}$).

1. Rate of each step: $r_1 = k_1p_AN_T\theta_* - k_{-1}N_T\theta_A$; $r_2 = k_2N_T\theta_A - k_{-2}N_T\theta_B$; $r_3 = k_3N_T\theta_B - k_{-3}p_BN_T\theta_*$. [Lecture 11.pdf, slide 32]
2. Site balance: $1 = \theta_* + \theta_A + \theta_B$. [Lecture 11.pdf, slide 33]
3. Step 1 in quasi-equilibrium: $r_1 \approx 0$, so $k_1p_AN_T\theta_* = k_{-1}N_T\theta_A$, giving $\theta_A = K_1p_A\theta_*$ with $K_1 = k_1/k_{-1}$. [Lecture 11.pdf, slide 35]
4. Step 3 in quasi-equilibrium: $\theta_B = \dfrac{p_B}{K_3}\theta_*$, where $K_3$ is defined for the desorption direction of step 3 ($B^* \rightleftharpoons B + *$). [Lecture 11.pdf, slide 35]
5. Insert into the site balance: $1 = \theta_*\left\{1 + K_1p_A + p_B/K_3\right\}$, so $\theta_* = \dfrac{1}{1 + K_1p_A + p_B/K_3}$. [Lecture 11.pdf, slide 37]
6. Hence $\theta_A = \dfrac{K_1p_A}{1 + K_1p_A + p_B/K_3}$: the multicomponent Langmuir form, with B acting as an inhibitor. (The rate expression that follows from step 2 is on 16-lhhw-rate-determining-step.)

## Faded example

**H2024 P3: coverages for CO oxidation on Pd, $CO + \tfrac12O_2 \to CO_2$** [2024H Exam.pdf, p. 20; 2024H Exam solution.pdf, p. 10]
Mechanism: (1) $CO + * \rightleftharpoons CO^*$; (2) $O_2 + 2* \rightleftharpoons 2O^*$; (3) $CO^* + O^* \to CO_2 + 2*$, with (3) rate-determining.

1. **(try)** Quasi-equilibrium of step 1: what is $\theta_{CO}$?
   → $\theta_{CO} = K_1p_{CO}\theta_*$.
2. **(try)** Quasi-equilibrium of step 2: careful, O₂ takes two sites.
   → $k_2p_{O_2}\theta_*^2 = k_{-2}\theta_O^2$, so $\theta_O = \sqrt{K_2p_{O_2}}\,\theta_*$.
3. **(try)** Site balance.
   → $1 = \theta_* + \theta_{CO} + \theta_O = \theta_*\left(1 + K_1p_{CO} + \sqrt{K_2p_{O_2}}\right)$.
4. Result: $\theta_* = \dfrac{1}{1 + K_1p_{CO} + \sqrt{K_2p_{O_2}}}$, $\theta_{CO} = \dfrac{K_1p_{CO}}{1 + K_1p_{CO} + \sqrt{K_2p_{O_2}}}$. The rate $r_{CO_2} = N_Tk_3\theta_{CO}\theta_O$ follows on page 16.

## Exam traps

- **Catalysts change kinetics, not thermodynamics**: they lower $E_a$; ΔG and $K_{eq}$ are unchanged. [Lecture 11.pdf, slide 14; 2025H Exam solution.pdf, p. 10, Q2]
- **Dissociative adsorption gives a square root**: $O_2 + 2* \rightleftharpoons 2O^*$ gives $\theta_O = \sqrt{K_2p_{O_2}}\,\theta_*$, not $K_2p_{O_2}\theta_*$. [Lecture 12.pdf, slide 15; 2024H Exam solution.pdf, p. 10]
- **Do not forget the free-site fraction in the site balance**: $1 = \theta_* + \sum\theta_j$. Every adsorbed species, products included, takes a site. [Lecture 11.pdf, slides 33, 37]
- **Direction of an equilibrium constant**: in the lecture example $K_3$ belongs to the desorption step, so B enters as $p_B/K_3$, not $K_3p_B$. Write each $K$ in the direction you defined it. [Lecture 11.pdf, slides 35–37]
- **Langmuir's assumptions are idealised**: a uniform surface with no adsorbate interactions. It is often unsatisfactory for microporous media. [Lecture 11.pdf, slides 29, 31]
- **"Activity" needs a basis**: per catalyst mass, per mass or area of active component, or per site (TOF). Comparing catalysts on different bases is misleading. [Lecture 11.pdf, slide 17]

## Past exam tasks

- H2024 P3(a): derive the CO₂ formation rate from the three-step mechanism. This needs the coverages above (main treatment on page 16). [2024H Exam.pdf, p. 20]
- H2016 P3a, H2017 P2, H2022 3a: LHHW derivations built on Langmuir coverages (page 16). [2016H Eksamen.pdf; 2017H Exam DEC.pdf; 2022H Exam.pdf]
- H2025 P6 Q2: how a catalyst accelerates reaction (lowers $E_a$). Q7: an LH rate includes an adsorption denominator. [2025H Exam.pdf, pp. 4–5]

## Test yourself

**Q:** List the seven steps of a catalysed reaction in a porous pellet.
**A:** External diffusion of reactants; internal (pore) diffusion of reactants; adsorption; surface reaction; desorption of products; internal diffusion of products; external diffusion of products. [Lecture 11.pdf, slide 16]

**Q:** At low $p_A$, how does $\theta_A$ depend on $p_A$? And at high $p_A$?
**A:** Low $p_A$: $\theta_A \approx K_Ap_A$ (linear). High $p_A$: $\theta_A \to 1$ (saturation). (Follows from the isotherm.) [Lecture 11.pdf, slide 29]

**Q:** What is the difference between a Langmuir–Hinshelwood and an Eley–Rideal surface reaction?
**A:** In LH both reactants are adsorbed. In ER an adsorbed species reacts with a molecule directly from the gas phase: $A\cdot S + B(g) \rightleftharpoons C\cdot S + D(g)$. [Lecture 11.pdf, slide 39]

**Q:** Name the four bases on which catalyst activity is reported.
**A:** Per catalyst mass, per mass of active component, per surface area of active component, and per active site (TOF). [Lecture 11.pdf, slide 17]

**Q:** How much catalyst, relative to the reactants, is often enough?
**A:** A small amount: 10⁻⁴–10⁻⁶ of the reactant quantity. [Lecture 11.pdf, slide 14]

## Sources

- [Lecture 11.pdf, slides 13–39]
- [Lecture 12.pdf, slides 2–10, 15]
- [2024H Exam.pdf, p. 20]; [2024H Exam solution.pdf, p. 10]
- [2025H Exam.pdf, pp. 4–5]; [2025H Exam solution.pdf, pp. 10–11]
- [2016H Eksamen.pdf]; [2017H Exam DEC.pdf]; [2022H Exam.pdf]--
  slug: 15-catalysis-basics-adsorption
  title: Heterogeneous catalysis basics and Langmuir adsorption
  topic: heterogeneous-catalysis
  exam_weight: medium
  exam_weight_note: "foundation for the LHHW tasks on 4 of 8 exams (H2016, H2017, H2022, H2024); asked directly in MC H2025 Q2 and Q7"
  builds_on: [11-pssh-radical-mechanisms]
  used_in: [16-lhhw-rate-determining-step, 17-apparent-order-limiting-cases, 18-site-counting-tof-differential-reactor, 26-external-diffusion-film, 29-internal-diffusion-thiele-effectiveness]
  sources: ["Lecture 11.pdf", "Lecture 12.pdf", "2025H Exam.pdf", "2025H Exam solution.pdf", "2024H Exam.pdf", "2024H Exam solution.pdf"]

---

## Pretest

**Q:** Can a catalyst turn a reaction with $\Delta G > 0$ into one with $\Delta G < 0$?
**A:** No. A catalyst does not affect the overall thermodynamic equilibrium of a chemical reaction. [Lecture 11.pdf, slide 14]

**Q:** Write the Langmuir isotherm for A adsorbing alone.
**A:** $\theta_A = \dfrac{K_Ap_A}{1 + K_Ap_A}$. [Lecture 11.pdf, slides 25, 29]

**Q:** In Langmuir–Hinshelwood kinetics, what does the rate expression typically include: an adsorption denominator, a pressure-drop term, or Arrhenius only?
**A:** An adsorption denominator. [2025H Exam solution.pdf, p. 11, Q7]

## Mental model

A solid catalyst works on its surface. Reactants must get to the surface, stick to it (adsorb), react while bound, and leave again (desorb). [Lecture 11.pdf, slides 16, 22] Binding to the surface breaks or weakens bonds and lets new ones form. That gives an alternative path with a lower activation barrier, but the start and end energies, and therefore ΔG and the equilibrium, are unchanged. [Lecture 11.pdf, slides 14–15, 19–20, 23] The surface has a fixed number of sites. Every adsorbed molecule occupies one, so the rate depends on the _fraction_ of sites covered, $\theta$, not on the gas concentration directly. [Lecture 11.pdf, slides 25, 28] Langmuir's picture gives that fraction: adsorption rate ∝ pressure × free sites, desorption ∝ occupied sites. At equilibrium this yields a coverage that rises linearly at low pressure and saturates at 1. [Lecture 11.pdf, slides 25, 29] If other species also adsorb, they take sites too and slow the reaction (inhibition). [Lecture 11.pdf, slide 30; Lecture 12.pdf, slide 3]

## Concepts and definitions

- **Basic definitions of a catalyst**: it is not consumed in the course of the reaction (its Gibbs free energy does not change; structural changes come from secondary processes); a small amount (10⁻⁴–10⁻⁶ of the reactant quantity) is often enough; it does not affect the overall equilibrium; it cannot transform a process with ΔG > 0 into one with ΔG < 0. [Lecture 11.pdf, slide 14]
- **Classification**: gas (e.g. NO oxides); liquid (acids such as H₂SO₄, HNO₃; metal complexes such as Co₂(CO)₈/pentane); solid single-component (metals Pt, Pd; oxides Al₂O₃, TiO₂; sulphides CoS, MoS₂; zeolites ZSM-5, Beta) and multicomponent (mechanical mixtures such as Fe–Fe₂O₃–Al₂O₃–K₂O–CaO–SiO₂–MgO; alloys Ni–Al). [Lecture 11.pdf, slide 13]
- **Seven steps of a catalysed surface reaction (fixed bed)**: (1) external diffusion of reactants (film diffusion); (2) internal diffusion of reactants (pore diffusion); (3) adsorption on the active sites; (4) surface reaction; (5) product desorption; (6) internal diffusion of products (pore); (7) external diffusion of products (film). [Lecture 11.pdf, slide 16]
- **Catalyst activity bases**: per catalyst mass, $A_\text{cat} = W_\text{cat}/m_K$ (mol/(g$_\text{cat}$·s)); per mass of active component (mol/(g$_\text{ACom}$·s)); per surface area of active component (mol/(m²·s)); per number of active sites, the turnover frequency TOF $= W_K/N_{AS}$ (s⁻¹). [Lecture 11.pdf, slide 17]
- **Three pictures of catalysis**: potential energy (lower $E_a$, same ΔG), chemical bonding (bonding → reaction → separation; "a catalyst breaks bonds … and lets other bonds form"), kinetic (rates of elementary surface steps). [Lecture 11.pdf, slides 18–24]
- \*\*S
