---
slug: 30-overall-effectiveness-diagnosing-limitations
title: Overall effectiveness factor Ω, PBR design with internal + external diffusion, and diagnosing the rate-limiting regime
topic: mass-transfer
exam_weight: low
exam_weight_note: "2 of 8 exams (H2017 P4.1 + P4.4, H2024 P2g); MC H2025 Q16, Q17, Q20; Exercise 13d; Lecture 25 Example 15-3 + Excel"
builds_on: [26-external-diffusion-film, 28-mass-transfer-packed-bed, 29-internal-diffusion-thiele-effectiveness, 10-lab-reactors-data-analysis, 17-apparent-order-limiting-cases]
used_in: []
sources: ["Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf", "Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf", "Lecture 25 - PBR-ext.-int.-mass-transfer.xlsx", "2017H Exam  DEC.pdf", "2017H Solution DEC.pdf", "2024H Exam solution.pdf", "2025H Exam solution.pdf", "TKP4110 Exercise 13 2026.pdf"]
---

## Pretest
**Q:** What is the difference between η and Ω?
**A:** η compares the actual rate with the rate if the whole interior saw the *external-surface* conditions ($C_{As}$). Ω compares it with the rate if the whole interior saw the *bulk* conditions ($C_{Ab}$). [Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slide 7]

**Q:** How do you show experimentally that external diffusion does not limit?
**A:** Vary the flow at constant space time ($W/F_{A0}$). If the conversion doesn't change, there is no external limitation. Vary the particle size for internal diffusion: if the rate doesn't change, there is no internal limitation. [2017H Solution DEC.pdf, p. 5]

**Q:** Which criterion tells you from measured data whether pores limit the rate?
**A:** Weisz–Prater: $C_{WP} = \eta\phi^2 = \frac{-r'_A(obs)\rho_cR^2}{D_eC_{As}}$. ≪ 1 means kinetically limited; ≫ 1 means severe internal diffusion limitation. [Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slide 10]

## Mental model
Reactant meets two resistances in series: the external film from bulk to pellet surface, then the pores from surface to the active sites. [Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slides 3–5] At steady state the flux through the film must equal the total consumption on and in the pellet. That single balance fixes $C_{As}$ and folds both resistances into one number, Ω, which multiplies the ideal bulk rate. [Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slides 4–7] Ω is close to η when the film is fast and close to $k_ca_c/(k''S_a\rho_b)$ when the film is slow. You then use $-r'_A = \Omega k''S_aC_{Ab}$ in the ordinary PBR balance, giving the same exponential as in the film-only case, just with a different "rate constant". [Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slides 12–14] To decide which resistance matters, either test experimentally (vary U at constant $W/F_{A0}$, vary $d_p$) or compute Weisz–Prater and Mears from an observed rate. The scaling table (U, $d_p$, T) is the fingerprint of each regime. [2017H Solution DEC.pdf, p. 5; Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slides 8, 10–11]

## Concepts and definitions
- **Balance at the pellet surface**: flux from the bulk × external area = actual rate × (external + internal area): $W_{Ar}|_{r=R}\,a_cV = -r''_A(a_cV + S_a\rho_bV)$. Since external area ≪ internal area, $W_{Ar}a_c = -r''_AS_a\rho_b$. [Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slide 4]
- **Symbols**:
  - $a_c$: external area per reactor volume (m²/m³);
  - $S_a$: catalyst surface area per mass (m²/g);
  - $\rho_b = \rho_c(1-\phi)$: bulk density;
  - φ: bed porosity;
  - $\rho_c$: catalyst density.
  - [Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slide 4]
- **Internal effectiveness factor η**: based on $C_{As}$. [Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slides 5, 7]
- **Overall effectiveness factor Ω**: actual overall rate / rate if the entire interior surface were exposed to bulk conditions; $\Omega = -r_A/(-r_{Ab})$. [Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slide 7]
- **Weisz–Prater parameter $C_{WP}$**: tests for internal diffusion using only measured or known quantities, and assumes $C_{As}$ is known (≈ $C_{Ab}$). [Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slide 10]
- **Mears' criterion**: external mass-transfer effects are negligible if $\frac{-r'_A(obs)\rho_bRn}{k_cC_{Ab}} < 0.15$. The heat-transfer analogue: $\frac{|\Delta H_{Rx}|(-r'_A)\rho_bRE}{h\,T^2R_g} < 0.15$. $k_c$ and h come from a packed-bed correlation (e.g. Thoenes–Kramers). [Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slide 11]
- **Axial dispersion negligible** when $\left|\frac{-r'_A\rho_bd_p}{U_0C_{Ab}}\right| \ll \left|\frac{U_0d_p}{D_a}\right|$ (more simply, $D_{AB} \ll U$). [Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slide 13]
- **Diagnostic tests**: (1) vary the particle size: a rate constant with particle size means the operation is free of internal diffusion. (2) Vary the flow at constant space time: a rate constant with flow means the operation is free of external diffusion. [2017H Solution DEC.pdf, p. 5]
- **Catalyst shaping**: catalysts are shaped (e.g. coated metal-foil fans in steam reforming) to optimize reaction, mass and heat transfer and to cut cost. [Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slide 19; Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slide 9]

## Visuals
- **Resistances in series** · schematic [Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slides 3, 15–16]
  - Pellet cross-section with bulk $C_{Ab}$ outside, film down to $C_{As}$ at r = R, and an internal profile C(r) falling toward the centre.
  - Label "external (k_c a_c)" and "internal (η)".
- **Diagnostic tests** · two-panel sketch [2017H Solution DEC.pdf, p. 5]
  - Panel 1: observed rate vs particle size. Flat at small $d_p$ (internal-diffusion free), falling at large $d_p$.
  - Panel 2: three beds with W₁ < W₂ < W₃ at constant $W/F_{A0}$. X vs $F_{A0}$ rises, then levels off (external-diffusion free).
- **Regime fingerprint table** · table [Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slide 8; Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slide 18; 2024H Exam solution.pdf, p. 8]

  | Limitation | U | $d_p$ | T |
  |---|---|---|---|
  | External | $U^{1/2}$ | $d_p^{-3/2}$ | linear |
  | Internal | independent | $d_p^{-1}$ | exponential |
  | Surface reaction | independent | independent | exponential |

- **Interactive plot**: Example 15-3 (NO + C → CO + ½N₂, 1173 K) PBR with both resistances.
  - Defaults: $k''$ = 4.42·10⁻¹⁰ m³/(m²·s), $S_a$ = 530 m²/g, $\rho_c$ = 2.8·10⁶ g/m³, φ = 0.5, $\rho_b$ = 1.4·10⁶ g/m³, R = 3 mm, $D_e$ = 1.82·10⁻⁸ m²/s, $D_{AB}$ = 2.0·10⁻⁸ m²/s, ν = 1.53·10⁻⁸ m²/s, $\upsilon_0$ = 10⁻⁶ m³/s, 2-inch tube.
  - Computed: U = $\upsilon_0/A_c$; $a_c = 6(1-\phi)/d_p$; $\phi_1$; η; $k_c$ (toggle "slide: $Sh = Re'^{1/2}Sc^{1/3}$ with $Re' = Ud_p/((1-\phi)\nu)$" vs "Excel: Frössling $2 + 0.6Re^{1/2}Sc^{1/3}$"); Ω.
  - Plot X vs z from $X = 1 - \exp(-\rho_bk''S_a\Omega z/U)$, plus a second panel with the internal profile Ψ(λ) at the current φ.
  - Sliders: R, $D_e$, $\upsilon_0$.
  - Readouts: φ, η, $k_c$, Ω, Weisz–Prater, Mears, W for X = 0.998.
  - Expected (slide toggle): φ = 18, η = 0.167, Sh = 18, $k_c$ = 6·10⁻⁵ m/s, Ω = 0.059, W ≈ 450 g. Excel toggle: Sh = 12.8, Ω = 0.047, L(X = 0.998) ≈ 0.20 m.
  - [Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slides 15–21; Lecture 25 - PBR-ext.-int.-mass-transfer.xlsx]

## Equations

### Surface concentration and overall rate (first order)
$$k_c(C_{Ab} - C_{As})\,a_c = \eta k''_1C_{As}S_a\rho_b\;\Rightarrow\; C_{As} = \frac{k_ca_cC_{Ab}}{k_ca_c + \eta k''_1S_a\rho_b}$$
$$-r''_A = \frac{\eta k''_1k_ca_cC_{Ab}}{k_ca_c + \eta k''_1S_a\rho_b}$$
Slide 5 omits η in the first line; slide 7 includes it. [Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slides 5–7]

### Overall effectiveness factor
$$\Omega = \frac{-r_A}{-r_{Ab}} = \frac{\eta}{1 + \dfrac{\eta k''_1S_a\rho_b}{k_ca_c}},\qquad -r'_A = \Omega\,k''_1S_aC_{Ab}$$
| Symbol | Meaning | Unit |
|---|---|---|
| η | internal effectiveness factor | – |
| $k''_1$ | first-order constant per internal area | m/s (m³/(m²·s)) |
| $S_a$ | internal area per mass | m²/g |
| $\rho_b$ | bulk density of the bed | g/m³ |
| $k_c$ | external mass transfer coefficient | m/s |
| $a_c$ | external area per bed volume | m²/m³ |
[Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slide 7; Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slide 17]

### PBR with both resistances
$$D_a\frac{d^2C_{Ab}}{dz^2} - U\frac{dC_{Ab}}{dz} - \Omega\rho_bk''S_aC_{Ab} = 0\;\xrightarrow{D_a\ \text{negligible}}\; -U\frac{dC_{Ab}}{dz} - \Omega\rho_bk''S_aC_{Ab} = 0$$
$$X = 1 - e^{-\rho_bk''S_a\Omega L/U},\qquad W = \rho_bA_cL = \frac{\upsilon_0}{k''S_a\Omega}\ln\frac{1}{1-X}$$
With only external limitation, $\rho_bk''S_a\Omega$ is replaced by $a_ck_c$. [Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slides 12–14, 21]

### Weisz–Prater (internal) and Mears (external)
$$C_{WP} = \eta\phi_1^2 = \frac{-r'_A(obs)\,\rho_cR^2}{D_eC_{As}}\qquad (\ll 1:\text{ no internal limitation};\ \gg 1:\text{ severe})$$
$$\frac{-r'_A(obs)\,\rho_bRn}{k_cC_{Ab}} < 0.15\quad\text{(external MT negligible)}$$
[Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slides 10–11]

## Worked example
**Lecture 25 Example 15-3: NO removal over carbon, 2 % NO → 0.004 % NO in a PBR at 1173 K** [Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slides 15–21]
Given: $-r'_{NO} = k''_1S_aC_{NO}$ (pseudo-first order); $S_a$ = 530 m²/g; $k''_1$ = 4.42·10⁻¹⁰ m³/(m²·s); ν = 1.53·10⁻⁸ m²/s; $D_{AB}$ = 2.0·10⁻⁸ m²/s; $D_e$ = 1.82·10⁻⁸ m²/s; $\rho_c$ = 2.8·10⁶ g/m³; φ = 0.5; $\rho_b$ = 1.4·10⁶ g/m³; R = 3·10⁻³ m; $\upsilon_0$ = 10⁻⁶ m³/s; 2-inch tube ($A_c$ = 2.04·10⁻³ m²).
1. **Target**: X = 1 − 0.004/2 = 0.998, so ln(1/(1−X)) = 6.214. Design equation: $X = 1 - e^{-\rho_bk''S_a\Omega L/U}$.
2. **Velocity**: U = $\upsilon_0/A_c$ = 4.93·10⁻⁴ m/s.
3. **Thiele modulus**: $\phi_1 = 0.003\sqrt{\frac{4.42\cdot10^{-10}\cdot530\cdot2.8\cdot10^6}{1.82\cdot10^{-8}}} = 18$, which is large, so η ≈ 3/18 = 0.167. (Exact: 0.157.)
4. **External area**: $a_c = 6(1-0.5)/(6\cdot10^{-3}) = 500$ m²/m³.
5. **Mass transfer coefficient**: $Re' = \frac{Ud_p}{(1-\phi)\nu} = 386.7$ (flow only in the voids); Sc = 0.765; $Sh = Re'^{1/2}Sc^{1/3} = 18$; $k_c = D_{AB}Sh/d_p = 6\cdot10^{-5}$ m/s.
6. **Overall effectiveness**: $\Omega = \frac{0.167}{1 + 0.167\cdot4.42\cdot10^{-10}\cdot530\cdot1.4\cdot10^6/(6\cdot10^{-5}\cdot500)} = \frac{0.167}{1 + 1.83} = 0.059$.
7. **Catalyst mass**: $W = \frac{\upsilon_0}{k''S_a\Omega}\ln\frac{1}{1-X} = \frac{10^{-6}\cdot6.214}{4.42\cdot10^{-10}\cdot530\cdot0.059} \approx 450$ g.
8. **Diagnosis**: Weisz–Prater = ηφ² ≈ 0.167·324 ≈ 54 ≫ 1, so internal diffusion limits strongly. Mears = $\frac{\Omega k''S_a\rho_bR}{k_c} \approx 0.95 > 0.15$, so external mass transfer matters too. Both resistances count, which is why Ω (0.059) is well below η (0.167). (Computed here; the slides list both criteria as tasks without solving them.)

## Faded example
**Exercise 13 d: pseudo-first order in B, $r = k_rp_B$, both external and internal resistance** [TKP4110 Exercise 13 2026.pdf, p. 1] (No solution in the files; derived here.)
Given: d = specific external area (m²/kg cat); $k_C$ (kmol/(m²·h·atm)); $k_r$ known; measured r = 0.005 kmol/(h·kg cat) at $p_B$ = 0.01 atm.
1. **(try)** Film balance per kg of catalyst:
   → $r = k_Cd\,(p_B - p_{Bs})$
2. **(try)** Rate inside the pellet in terms of η:
   → $r = \eta k_rp_{Bs}$
3. **(try)** Eliminate $p_{Bs}$ and solve for η:
   → $p_{Bs} = p_B - \frac{r}{k_Cd}$, so $\eta = \dfrac{r}{k_r\left(p_B - r/(k_Cd)\right)} = \dfrac{0.005}{k_r\left(0.01 - 0.005/(k_Cd)\right)}$
4. **(try)** And the overall factor?
   → $\Omega = \frac{r}{k_rp_B} = \frac{0.5}{k_r}$, which equals $\frac{\eta}{1 + \eta k_r/(k_Cd)}$, the same structure as the lecture formula.

## Exam traps
- **η uses $C_{As}$, Ω uses $C_{Ab}$.** Put Ω (not η) into a design equation written with bulk concentrations whenever the film also limits. [Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slides 7, 12]
- **Which Sh correlation?**
  - The Example 15-3 slides use $Sh = Re'^{1/2}Sc^{1/3}$ with $Re' = Re/(1-\phi)$; this gives $k_c$ = 6·10⁻⁵ m/s and Ω = 0.059.
  - The Excel model uses Frössling for a single sphere ($2 + 0.6Re^{1/2}Sc^{1/3}$); this gives Sh = 12.8, $k_c$ = 4.3·10⁻⁵ m/s, Ω = 0.047.
  - Use what the problem gives. [Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slide 18; Lecture 25 - PBR-ext.-int.-mass-transfer.xlsx]
- **ρ_c in φ and Weisz–Prater, ρ_b in Ω and the PBR balance.** Slide 15 prints $\rho_b$ = 1.4·10⁻⁶ g/m³, a sign typo for 1.4·10⁶. [Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slides 10, 14–15]
- **Weisz–Prater uses the observed rate**, so you don't need φ and η separately. But it assumes $C_{As} \approx C_{Ab}$, i.e. no external limitation. [Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slide 10]
- **H2017 P4.4 symbols to explain**: $\rho_b$ (bulk density), $k''$ (rate constant per area), $S_a$ (area per mass), Ω (overall effectiveness), L (bed length), U (superficial velocity). Assumptions: steady state, plug flow / negligible axial dispersion, isothermal, first order, constant U. [2017H Exam  DEC.pdf, p. 6, P4.4; Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slides 12–14]
- **Diagnosing from data**: rate ∝ $U^{1/2}$ means external; rate ∝ $1/d_p$ but independent of U means internal; independent of both and strongly T-dependent means surface reaction. [Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slide 8; 2024H Exam solution.pdf, p. 8]
- **MC**: external resistance lies between the bulk and the catalyst surface (Q16); internal limitation is more likely with large particles (Q17); external limitation is likely when the surface reaction is very fast (Q20). [2025H Exam solution.pdf, pp. 12–13]

## Past exam tasks
- H2017 P4.1: experimental procedure to confirm that neither external nor internal diffusion influences the rate. [2017H Exam  DEC.pdf; 2017H Solution DEC.pdf, p. 5]
- H2017 P4.4: derive $X = 1 - e^{-(\rho_bk''S_a\Omega L)/U}$ from the PBR mass balance; explain symbols and assumptions. The official solution only refers to the textbook. [2017H Exam  DEC.pdf, p. 6; 2017H Solution DEC.pdf, p. 6]
- H2024 P2g: regime table (U, $d_p$, T) for external, internal and surface-reaction limitation. [2024H Exam solution.pdf, p. 8]
- H2025 MC Q16, Q17, Q20. [2025H Exam.pdf]
- Exercise 13 d: efficiency factor with both external and internal resistance. [TKP4110 Exercise 13 2026.pdf, p. 1]

## Test yourself
**Q:** In Example 15-3, what would W be if the external film were infinitely fast?
**A:** Ω → η = 0.167, so W = 450 g · 0.059/0.167 ≈ 160 g. (Computed here.)

**Q:** Limiting forms of Ω: what is Ω when $k_ca_c \gg \eta k''S_a\rho_b$, and when $k_ca_c \ll \eta k''S_a\rho_b$?
**A:** Ω → η (internal only), and Ω → $\frac{k_ca_c}{k''S_a\rho_b}$, so the rate is $k_ca_cC_{Ab}/\rho_b$ (film-controlled). [Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slide 7] (The limits are derived here.)

**Q:** You double U in a PBR and the observed rate per mass goes up by about 40 %. What limits?
**A:** External mass transfer: rate ∝ $U^{1/2}$ and √2 ≈ 1.41. [Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slide 8]

**Q:** A measured rate gives Weisz–Prater = 0.05 and Mears = 0.4. What do you conclude, and what would you change?
**A:** No internal limitation, but external mass transfer matters. Increase U or reduce $d_p$. [Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slides 8, 10–11]

**Q:** Why can the area term $a_cV$ be dropped in the pellet-surface balance?
**A:** The external area is far smaller than the internal area (≈ 7000× for a 100 µm particle), so $a_c + S_a\rho_b \approx S_a\rho_b$. [Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slides 2, 4]

## Sources
- [Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slides 12–19]
- [Lecture 25 Chapter 15 External&Internal diffusion&reaction.pdf, slides 2–21]
- [Lecture 25 - PBR-ext.-int.-mass-transfer.xlsx]
- [2017H Exam  DEC.pdf, pp. 5–6, P4.1, P4.4]; [2017H Solution DEC.pdf, pp. 5–6]
- [2024H Exam solution.pdf, p. 8]
- [2025H Exam.pdf, pp. 6–7, MC Q16, Q17, Q20]; [2025H Exam solution.pdf]
- [TKP4110 Exercise 13 2026.pdf, p. 1]
