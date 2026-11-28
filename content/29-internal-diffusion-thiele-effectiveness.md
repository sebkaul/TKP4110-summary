---
slug: 29-internal-diffusion-thiele-effectiveness
title: Internal diffusion — Thiele modulus, internal effectiveness factor and falsified kinetics
topic: mass-transfer
exam_weight: high
exam_weight_note: "6 of 8 exams (H2017 P4.3, H2018 P4, H2020 P4, H2022 P3b, H2023 P4, H2024 P2a–c,f,h); MC H2025 Q5, Q17–Q19"
builds_on: [26-external-diffusion-film, 28-mass-transfer-packed-bed, 08-pbr-pressure-drop, 15-catalysis-basics-adsorption, 18-site-counting-tof-differential-reactor]
used_in: [30-overall-effectiveness-diagnosing-limitations]
sources: ["Lecture 23 Chapter 15 Internal diffusion effects .pdf", "Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf", "2024H Exam.pdf", "2024H Exam solution.pdf", "2022H Exam.pdf", "2022H Exam solution.pdf", "2023H Exam.pdf", "2023H Exam solution.pdf", "2018H Exam problem DEC.pdf", "2018H Solution DEC.pdf", "2020H Exam_EngBokmålNynorsk.pdf", "2020H Solution DEC.pdf", "2017H Exam  DEC.pdf", "2017H Solution DEC.pdf", "2025H Exam.pdf", "2025H Exam solution.pdf"]
---

## Pretest
**Q:** What does the Thiele modulus φ compare?
**A:** "A" surface reaction rate against "a" diffusion rate inside the pellet. A large φ means internal diffusion limits the rate; a small φ means the surface reaction does. [Lecture 23 Chapter 15 Internal diffusion effects .pdf, slide 13; Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slide 6]

**Q:** Define the internal effectiveness factor η.
**A:** η = actual overall rate / rate if the entire interior surface were exposed to the external surface conditions $C_{As}$, $T_s$. [Lecture 23 Chapter 15 Internal diffusion effects .pdf, slide 17; Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slide 7]

**Q:** For large $\phi_1$, what is η for a first-order reaction in a sphere?
**A:** $\eta \approx 3/\phi_1$ (for $\phi_1$ > 20). [Lecture 23 Chapter 15 Internal diffusion effects .pdf, slide 24; Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slide 8]

## Mental model
A porous pellet has thousands of times more internal than external surface (≈ 7000× for a 100 µm particle), but the inner surface is only useful if reactant gets there. [Lecture 23 Chapter 15 Internal diffusion effects .pdf, slide 6] Inside the pores, A diffuses inward and reacts on the way, so its concentration falls from $C_{As}$ at the pore mouth toward the centre. [Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slides 4–6] The Thiele modulus says how quickly it falls. Small φ: diffusion is fast relative to reaction, the profile is flat, the whole pellet works and η → 1. Large φ: A is consumed in a thin outer shell, the core sits idle (possibly wasting precious metal) and η ≈ 3/φ. [Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slides 6–8] φ grows with R, k and the internal area, and shrinks with $D_e$. Smaller particles are therefore the main lever against pore diffusion. [Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slide 8; 2017H Solution DEC.pdf, p. 6] A strong internal limitation also distorts measured kinetics. You observe order (n+1)/2 and half the true activation energy ("falsified kinetics"). [Lecture 23 Chapter 15 Internal diffusion effects .pdf, slide 26; Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slide 11]

## Concepts and definitions
- **Internal diffusion**: diffusion of reactants or products from the pellet surface (pore mouth) to the pellet interior. The concentration at the pore mouth is higher than inside. [Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slide 4]
- **Shell balance in the pellet**: reaction takes place inside the shell, and R is constant (no shrinking core). [Lecture 23 Chapter 15 Internal diffusion effects .pdf, slide 10]
- **$D_e$**: effective diffusivity of A inside the pores. [2022H Exam solution.pdf, p. 10]
- **Rate bases**: $-r'_A = -r''_AS_a$, where $S_a$ is the internal surface area per mass of catalyst (m²/g) and $\rho_c$ the pellet (catalyst) density. [Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slide 5]
- **Dimensionless variables**: $\Psi = C_A/C_{As}$ and λ = r/R. Boundary conditions: Ψ = 1 at λ = 1; Ψ finite at λ = 0. [Lecture 23 Chapter 15 Internal diffusion effects .pdf, slides 11, 14; Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slide 6]
- **Thiele modulus (nth order)**: $\phi_n^2 = \frac{k''_nS_a\rho_cR^2C_{As}^{n-1}}{D_e}$ = "a" surface reaction rate / "a" diffusion rate. [Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slide 6; 2024H Exam solution.pdf, p. 6]
- **Small $\phi_1$**: surface-reaction control; a significant amount of reactant diffuses into the pellet interior without reacting. **Large $\phi_1$**: the surface reaction is rapid and the reactant is consumed close to the external surface. [Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slide 6]
- **Internal effectiveness factor**: $\eta = \frac{-r_A}{-r_{As}} = \frac{-r'_A}{-r'_{As}} = \frac{-r''_A}{-r''_{As}} = \frac{M_A}{M_{As}}$. Here $M_A$ is the actual molar rate (the flux in at r = R) and $M_{As}$ the rate if all of the pellet saw $C_{As}$. [Lecture 23 Chapter 15 Internal diffusion effects .pdf, slides 17, 19–20]
- **Overall rate with internal limitation**: $-r'_A = \eta\,(-r'_{As}) = \eta k''_1C_{As}S_a$. [Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slide 8]
- **Ways to raise a rate limited by internal diffusion**: (1) decrease R; (2) increase T; (3) increase $C_A$; (4) increase the internal surface area. [Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slide 8]
- **External diffusion is then irrelevant**: if $\phi_1$ is large, internal diffusion limits, so improving external transport (e.g. reducing δ) is no use. [Lecture 23 Chapter 15 Internal diffusion effects .pdf, slide 24; Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slide 8]
- **Non-isothermal pellets**: for exothermic reactions, $T_{internal} > T_{surface}$, η can be > 1, and multiple steady states are possible. [Lecture 23 Chapter 15 Internal diffusion effects .pdf, slide 25; Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slide 10]
- **Falsified kinetics**: with a strong internal limitation, the apparent order is $n' = (1+n)/2$ and the apparent activation energy is $E_{App} = E_T/2$. This assumes differential conditions and no external limitation. [Lecture 23 Chapter 15 Internal diffusion effects .pdf, slide 26; Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slide 11]

## Visuals
- **Concentration profile in a spherical pellet** · plot [Lecture 23 Chapter 15 Internal diffusion effects .pdf, slide 16]
  - x-axis: from r = R (left) to r = 0 (right). y-axis: $C_A/C_{As}$, 0–1.
  - Curves from $\Psi = \frac{1}{\lambda}\frac{\sinh\phi_1\lambda}{\sinh\phi_1}$ for small (≈ 0.5), medium (≈ 3) and large (≈ 20) $\phi_1$.
- **η vs Thiele modulus, log-log** · plot [Lecture 23 Chapter 15 Internal diffusion effects .pdf, slide 21; Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slide 7]
  - x-axis: $\phi_s$ from 0.1 to 40 (log). y-axis: η from 0.1 to 1 (log).
  - Sphere, first order: $\eta = \frac{3}{\phi_1^2}(\phi_1\coth\phi_1 - 1)$. Zero- and second-order curves lie slightly to the right and left of it.
  - Label "reaction limited" at the plateau (η → 1) and "internal diffusion limited" on the slope (η ≈ 3/φ).
  - Mark the exam cases: H2018/H2023 (2.65, 0.72), H2020 (15.2, 0.18), H2022 (17.7, 0.16), H2024 (17.9, 0.16).
- **Large-φ picture** · schematic [Lecture 23 Chapter 15 Internal diffusion effects .pdf, slide 24]
  - A porous sphere where A penetrates only a thin outer shell; $C_{As} > C_A$ inside.
- **Interactive plot**: Sliders for R (0.5–10 mm), $k''_1$ (10⁻¹¹–10⁻⁹ m/s, log), $S_a$ (50–600 m²/g), $\rho_c$ (1–3 g/cm³) and $D_e$ (10⁻⁹–10⁻⁷ m²/s, log).
  - Compute $\phi_1 = R\sqrt{k''_1S_a\rho_c/D_e}$, then η exact and η ≈ 3/φ.
  - Left panel: Ψ(λ) profile. Right panel: η(φ) curve with the current point.
  - Defaults = H2024: $k''_1$ = 3.2·10⁻¹⁰ m/s, $S_a$ = 250 m²/g, $\rho_c$ = 2·10⁶ g/m³, R = 6 mm, $D_e$ = 1.8·10⁻⁸ m²/s; expect φ = 17.9, η = 0.158 exact (0.168 approx).
  - Preset button for H2022: 4.42·10⁻¹⁰ m/s, 530 m²/g, 2.8 g/cm³, R = 3 mm, 1.89·10⁻⁸ m²/s; expect φ = 17.7, η = 0.160.
  - [2024H Exam solution.pdf, pp. 6–7; 2022H Exam solution.pdf, p. 11]

## Equations

### Shell balance and nth-order rate
$$\frac{d}{dr}\left(-D_e\frac{dC_A}{dr}r^2\right) - r^2\rho_cr'_A = 0 \;\Rightarrow\; \frac{d^2C_A}{dr^2} + \frac{2}{r}\frac{dC_A}{dr} - \frac{k_n}{D_e}C_A^n = 0$$
Here $k_n = k''_nS_a\rho_c$ (per pellet volume). Valid for steady state, EMCD ($W_A = -D_e\,dC_A/dr$) and an isothermal sphere. [Lecture 23 Chapter 15 Internal diffusion effects .pdf, slide 10; Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slides 4–5]

### Dimensionless form and Thiele modulus
$$\frac{d^2\Psi}{d\lambda^2} + \frac{2}{\lambda}\frac{d\Psi}{d\lambda} - \phi_n^2\Psi^n = 0,\qquad \phi_n^2 = \frac{k''_nS_a\rho_cR^2C_{As}^{n-1}}{D_e} = \frac{k_nRC_{As}^n}{D_e\left[(C_{As}-0)/R\right]}$$
$$\text{First order: } \phi_1 = R\sqrt{\frac{k''_1\rho_cS_a}{D_e}} = R\sqrt{\frac{k_1}{D_e}}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $k''_n$ | rate constant per unit internal surface | (m³/mol)ⁿ⁻¹·m/s |
| $S_a$ | internal surface area per mass of catalyst | m²/g |
| $\rho_c$ | pellet density | g/m³ |
| R | pellet radius ($d_p/2$) | m |
| $C_{As}$ | concentration at the external pellet surface | mol/m³ |
| $D_e$ | effective diffusivity in the pores | m²/s |
[Lecture 23 Chapter 15 Internal diffusion effects .pdf, slides 12–15; Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slide 6]

### First-order profile
$$\Psi = \frac{C_A}{C_{As}} = \frac{1}{\lambda}\frac{\sinh\phi_1\lambda}{\sinh\phi_1}$$
Obtained by substituting $y = \Psi\lambda$, which gives $y'' = \phi_1^2y$. [Lecture 23 Chapter 15 Internal diffusion effects .pdf, slides 14–16]

### Internal effectiveness factor, first order, sphere
$$M_A = 4\pi RD_eC_{As}(\phi_1\coth\phi_1 - 1),\qquad M_{As} = k_1C_{As}\tfrac43\pi R^3$$
$$\eta = \frac{M_A}{M_{As}} = \frac{3}{\phi_1^2}(\phi_1\coth\phi_1 - 1)$$
$$\phi_1 > 2:\; \eta \approx \frac{3}{\phi_1^2}(\phi_1 - 1);\qquad \phi_1 > 20:\; \eta \approx \frac{3}{\phi_1} = \frac{3}{R}\sqrt{\frac{D_e}{k_1}}$$
[Lecture 23 Chapter 15 Internal diffusion effects .pdf, slides 19–20, 24; Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slide 8]

### Large-φ, nth order, and the overall rate
$$\eta = \left(\frac{2}{n+1}\right)^{1/2}\frac{3}{\phi_n} = \left(\frac{2}{n+1}\right)^{1/2}\frac{3}{R}\sqrt{\frac{D_e}{k_n}}\,C_{As}^{(1-n)/2}$$
$$-r'_A = \eta k''_1S_aC_{As}\;\xrightarrow{\;\phi_1\text{ large}\;}\; -r'_A = \frac{3}{R}\sqrt{\frac{D_eS_ak''_1}{\rho_c}}\,C_{As}$$
[Lecture 23 Chapter 15 Internal diffusion effects .pdf, slide 22; Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slides 8–9]

### Falsified kinetics (strong internal limitation)
$$n' = \frac{1+n}{2},\qquad E_{App} = \frac{E_T}{2}$$
[Lecture 23 Chapter 15 Internal diffusion effects .pdf, slide 26; Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slide 11]

### PBR design with η (no external limitation, first order, δ = 0)
$$\frac{dC_{As}}{dW} = -\frac{\eta k''_1S_aC_{As}}{\upsilon_0}\;\Rightarrow\; X = 1 - \exp\!\left(-\frac{\eta k''_1S_aW}{\upsilon_0}\right),\qquad W = \ln\!\left(\frac{1}{1-X}\right)\frac{\upsilon_0}{\eta k''_1S_a}$$
[2024H Exam solution.pdf, pp. 7–8; 2023H Exam solution.pdf]

## Worked example
**H2024 P2: A → B, first order, isothermal gas-phase PBR** [2024H Exam solution.pdf, pp. 6–8]
Given: $k''_1$(773 K) = 3.2·10⁻¹⁰ m³/(m²·s); $S_a$ = 250 m²/g; $\rho_c$ = 2·10⁶ g/m³; R = $d_p/2$ = 6·10⁻³ m (the solution prints "R = 2d_p", a typo); $D_e$ = 1.8·10⁻⁸ m²/s; $\upsilon_0$ = 1.67·10⁻³ m³/s; X = 0.80.
1. **(a) Thiele modulus**: $\phi_1^2 = \frac{3.2\cdot10^{-10}\cdot250\cdot2\cdot10^6\cdot(6\cdot10^{-3})^2}{1.8\cdot10^{-8}} = 320$, so $\phi_1 = 17.9$.
2. **(b) Diffusion-limited?** Yes. φ ≈ 18 is large: $k_1 = k''_1S_a\rho_c$ is high relative to $D_e$, giving a steep radial gradient in the pellets.
3. **(c) Effectiveness factor**: exact $\eta = \frac{3}{320}(17.9\coth17.9 - 1) = 0.158$; approximation 3/17.9 = 0.168. Both are accepted. (The solution writes "0.17 and 0.16", in reverse order.)
4. **(f) Mole balance**: no external limitation, so $C_{As} = C_{Ab}$. Negligible axial diffusion gives $W_{Az} \approx C_{As}U$. With $W = \rho_bA_cz$ and $\upsilon_0 = UA_c$: $\frac{dC_{As}}{dW} = -\frac{\eta k''_1S_aC_{As}}{\upsilon_0}$.
5. **Integrate**: $W = \ln\frac{1}{1-X}\frac{\upsilon_0}{\eta k''_1S_a}$. With $k''_1S_a = 8\cdot10^{-8}$ m³/(g·s): $W = \frac{1.609\cdot1.67\cdot10^{-3}}{0.158\cdot8\cdot10^{-8}} = 2.1\cdot10^5$ g ≈ 210 kg (≈ 200 kg with η = 0.17).
   > Source error: the official solution gives 2024 kg, about 10× too high; computed here.
6. **(h) Smaller particles, surface-reaction control**: η = 1, so $W = \frac{1.609\cdot1.67\cdot10^{-3}}{8\cdot10^{-8}} = 3.4\cdot10^4$ g ≈ 34 kg.
   > Source error: the official solution gives 344 kg; the ratio 1/η ≈ 6 between the two official values is consistent, so the factor 10 is a unit slip.
7. **(i) Consequence of smaller particles**: higher pressure drop over the bed. (The listed options are pressure drop, diffusivity and reaction enthalpy.)

## Faded example
**H2018 P4 = H2023 P4: A → B, first order, PBR** [2018H Solution DEC.pdf, p. 6, Problem 4; 2023H Exam solution.pdf, p. 8, Problem 4]
Given: $d_p$ = 10 mm; k′ = 0.8 L/(kg·s); $D_e$ = 0.08 cm²/s; $\rho_b$ = 2.8 kg/L; 4 mol/s total (40 % A), 127 °C, 5 atm; W = 62 kg.
1. **(try)** Thiele modulus, using the solution's k′ρ:
   → $\phi_1 = R\sqrt{k'\rho_b/D_e} = 0.5\text{ cm}\cdot\sqrt{\frac{0.8\cdot2.8\text{ s}^{-1}}{0.08\text{ cm}^2/\text{s}}} = 2.65$
2. **(try)** Effectiveness factor:
   → $\eta = \frac{3}{2.65^2}(2.65\coth2.65 - 1) = 0.72$
3. **(try)** Volumetric feed:
   → $\upsilon_0 = F_{T0}RT/P = 4\cdot0.08205\cdot400/5 = 26.25$ L/s
4. **(try)** Conversion with 62 kg:
   → $\frac{F_{A0}\,dX}{dW} = \eta k'C_{A0}(1-X)$ gives $X = 1 - \exp\left(-\frac{\eta k'W}{\upsilon_0}\right) = 1 - \exp\left(-\frac{0.72\cdot0.8\cdot62}{26.25}\right) = 0.74$, just short of the 75 % target.
5. **(try)** H2023 b: what do φ and η describe?
   → φ is the ratio of reaction rate to internal diffusion rate. η is the fraction of the ideal rate (all of the interior at $C_{As}$) that you actually get.

## Exam traps
- **R, not $d_p$**: φ uses the radius. Every exam gives the diameter (6 mm gives R = 3 mm; 10 mm gives R = 0.5 cm). [2022H Exam solution.pdf, p. 11; 2023H Exam solution.pdf]
- **Unit consistency in $k''_1S_a\rho_c$**: m/s × m²/g × g/m³ = s⁻¹. Convert g/cm³ to g/m³ (2.8 g/cm³ = 2.8·10⁶ g/m³). [2022H Exam solution.pdf, p. 11]
- **Which density?** The lecture defines φ with the pellet density $\rho_c$. H2018/H2023 put the given bulk density into φ, while design equations use $\rho_b = \rho_c(1-\phi)$. Use what the exam gives, but say which one you used. [Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slides 6, 14; 2018H Solution DEC.pdf]
- **Approximation vs exact**: 3/φ is fine for φ > 20 and borderline at 18 (0.168 vs 0.158). Both were accepted in H2022 and H2024. [2022H Exam solution.pdf, pp. 11–12; 2024H Exam solution.pdf, p. 7]
- **Explain φ in words**: "a ratio between reaction rate and internal diffusion rate; large φ means mass-transfer limited and $C_A$ inside < $C_{As}$". Just saying "Thiele" scores nothing. Also define $C_{As}$ as the concentration at the outer pellet surface. [2022H Exam solution.pdf, pp. 10, 12]
- **η > 1 is only physical for non-isothermal exothermic pellets**; otherwise η > 1 signals a calculation error. [2022H Exam solution.pdf, p. 12; Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slide 10]
- **Differential reactor conversion**: $X = (-r'_A)\,W/F_{A0}$. H2020 P4b's official solution divides instead and gets 0.0095. Correct: $9.45\cdot10^{-5}\cdot0.001/0.1 = 9.4\cdot10^{-7}$. [2020H Solution DEC.pdf, p. 9] (Computed here.)
- **Particle-size effects**: larger particles give lower η (H2025 Q5); φ rises with k and falls with $D_e$ and smaller pellets (Q18); a small η means reaction is fast relative to diffusion (Q19). [2025H Exam solution.pdf]
- **Remedy for internal limitation**: decrease the particle diameter. Increasing U does nothing. [2017H Solution DEC.pdf, p. 6; 2024H Exam solution.pdf, p. 8]

## Past exam tasks
- H2024 P2a–c, f, h, i: φ, diffusion limitation, η, PBR mass with η, mass without diffusion limitation, consequence of smaller particles (45 p total with P2d–e, g). [2024H Exam.pdf; 2024H Exam solution.pdf, pp. 6–9]
- H2022 P3b: define the symbols in φ and explain it; η for 6 mm spheres. [2022H Exam.pdf, p. 8; 2022H Exam solution.pdf, pp. 10–11]
- H2018 P4 / H2023 P4: η, the meaning of φ and η, X with 62 kg. [2018H Exam problem DEC.pdf; 2023H Exam.pdf]
- H2020 P4: methanation on Ni/Al₂O₃, 6 mm pellets; η and differential conversion. [2020H Exam_EngBokmålNynorsk.pdf, p. 3; 2020H Solution DEC.pdf, p. 9]
- H2017 P4.3: one way to raise a rate limited by internal diffusion, with equations. [2017H Exam  DEC.pdf; 2017H Solution DEC.pdf, p. 6]
- H2025 MC Q5, Q17, Q18, Q19. [2025H Exam.pdf]

## Test yourself
**Q:** H2020 P4a: $k = 5\cdot10^7e^{-80\,000/(8.314\cdot523)}$ s⁻¹, $d_p$ = 6 mm, $D_e$ = 2·10⁻⁸ m²/s. What are φ and η?
**A:** k = 0.511 s⁻¹, $\phi = 0.003\sqrt{0.511/2\cdot10^{-8}} = 15.2$, η = 0.18–0.19. [2020H Solution DEC.pdf, p. 9]

**Q:** You halve the pellet radius in H2024 (still diffusion-limited). By roughly how much do φ, η and the required catalyst mass change?
**A:** φ halves (≈ 9), η roughly doubles (≈ 0.30; 3/φ gives 0.33), so W drops to about half. (Computed here.)

**Q:** A first-order reaction with a true activation energy of 120 kJ/mol is measured in large pellets under strong pore-diffusion limitation. What do you observe?
**A:** Apparent order (1+1)/2 = 1 (unchanged for first order) and $E_{App}$ = 60 kJ/mol. [Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slide 11]

**Q:** Why doesn't improving external mass transfer help when $\phi_1$ ≈ 30?
**A:** The bottleneck is diffusion inside the pores. External resistance is already small compared with internal, so reducing δ doesn't change the rate. [Lecture 23 Chapter 15 Internal diffusion effects .pdf, slide 24; Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slide 8]

**Q:** In $\eta = M_A/M_{As}$, what are $M_A$ and $M_{As}$ physically?
**A:** $M_A$ is the actual molar rate, equal to the diffusive flux into the pellet at r = R. $M_{As}$ is the rate if all of the pellet volume reacted at $C_{As}$: $k_1C_{As}\tfrac43\pi R^3$. [Lecture 23 Chapter 15 Internal diffusion effects .pdf, slides 19–20]

## Sources
- [Lecture 23 Chapter 15 Internal diffusion effects .pdf, slides 5–26]
- [Lecture 24 Chapter 15 Internal and external diffusion effects on heterogeneous reactions.pdf, slides 2–11]
- [2024H Exam.pdf, pp. 10–20, P2]; [2024H Exam solution.pdf, pp. 6–9]
- [2022H Exam.pdf, p. 8, P3b]; [2022H Exam solution.pdf, pp. 10–12]
- [2018H Exam problem DEC.pdf, p. 6, P4]; [2018H Solution DEC.pdf, p. 6, P4]
- [2023H Exam.pdf, p. 6, P4]; [2023H Exam solution.pdf, p. 8, P4]
- [2020H Exam_EngBokmålNynorsk.pdf, p. 2, P4]; [2020H Solution DEC.pdf, p. 9]
- [2017H Exam  DEC.pdf, p. 5, P4.3]; [2017H Solution DEC.pdf, p. 6]
- [2025H Exam.pdf, pp. 5–7, MC Q5, Q17–19]; [2025H Exam solution.pdf]
