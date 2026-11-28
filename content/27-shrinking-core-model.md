---
slug: 27-shrinking-core-model
title: Shrinking core model — burning carbon particles and catalyst regeneration
topic: mass-transfer
exam_weight: low
exam_weight_note: "0 of 8 exams as a shrinking-core task; H2016 P3b (growing Si particle, film-controlled) uses the same algebra; Exercise 12"
builds_on: [26-external-diffusion-film]
used_in: []
sources: ["Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf", "Lecture 22 Chapter 14 External diffusion SC and PBR.pdf", "TKP4110 Exercise 12 2026.pdf", "2016H Eksamen.pdf", "2016H Løsning.pdf"]
---

## Pretest
**Q:** Give two processes the shrinking core model describes.
**A:** Burning coal or wood pellets, catalyst regeneration (coke burn-off), limestone calcination, leaching of ore, and dissolving a pill. In each, a fluid reacts with (consumes) a particle, which shrinks. [Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slide 17; Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slide 15]

**Q:** In the region between the core radius R and the outer radius R₀, is there reaction?
**A:** No. O₂ diffuses in and CO₂ diffuses out in equal amounts (EMCD). Reaction happens only at r = R. [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slides 16–17]

**Q:** For diffusion-limited burnout, how does the time to complete consumption scale with particle size?
**A:** As $R_0^2$: $t_C = \frac{\rho_c\phi_cR_0^2}{2D_{AB}C_{A\infty}}$. [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slide 25]

## Mental model
A solid core reacts only at its surface and gets smaller over time. [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slide 16] The gas reactant has to reach that surface, either through a porous "ash" layer (catalyst regeneration: R₀ fixed, core shrinks inside) or through the surrounding gas (a burning particle in open space). [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slide 21] The model rests on two balances. One is a quasi-steady mole balance on O₂ in the transport region: no reaction there, so $W_Ar^2$ is constant, which gives a $1/r$-type concentration profile. The other is a balance on the solid core, where the flux arriving at r = R sets $dR/dt$. [Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slides 19–22] Combine them and integrate R from R₀ to 0 to get the time to burn out. [Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slides 23–24] The controlling step decides the shape of R(t). Surface reaction gives R falling linearly in t. Diffusion through the gas gives $R_0^2 - R^2 \propto t$. Diffusion through an ash layer gives the cubic form $1 - 3(R/R_0)^2 + 2(R/R_0)^3 \propto t$. [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slides 19–20, 24–25]

## Concepts and definitions
- **Shrinking core**: a fluid reacts with (consumes) a particle, which shrinks; e.g. C + O₂ → CO₂. [Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slide 17]
- **At r = R**: the reaction occurs and the core volume changes with time. There is no net flux of solid C. [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slide 16]
- **Region R < r < R₀**: no reaction; O₂ in and CO₂ out in equal amounts (EMCD), so $W_A = -D_e\,dC_A/dr$. [Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slide 19]
- **$D_e$**: effective diffusivity in the porous layer. [Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slide 19]
- **$\rho_C$, $\phi_C$**: molar density of solid C and the volume fraction of the core that is C. [Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slide 22]
- **$r''_C$**: rate of C generation per unit core surface area (mol/(m²·s)). [Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slide 22]
- **Shrinking core 1 vs 2**:
  - SC1 has boundary conditions $C_A(R_0) = C_{A0}$ and $C_A(R) = 0$. It is the case for catalyst regeneration (coke removal from a pellet) in Lecture 21.
  - SC2 has $C_A(\infty) = C_{A\infty}$ and $C_A(R) = 0$. It is the case for a burning dust or soot particle (6th ed., Ch. 14.6) in Lecture 22.
  - The reaction, figure and derivation are otherwise the same.
  - [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slide 21; Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slide 18]
- **Limiting cases (SC2)**: Case 1, surface reaction limiting: $-r''_C = k_rC_{As}$. Case 2, diffusion limiting: $-r''_C = k_cC_{A\infty} = D_{AB}C_{A\infty}/R$. [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slides 24–25]

## Visuals
- **Shrinking core geometry** · schematic [Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slides 19–22; Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slide 16]
  - Outer sphere of radius R₀ and inner core of radius R (shaded C).
  - A thin shell between r and r + Δr in the outer layer; arrows show O₂ in and CO₂ out.
- **O₂ concentration profile at various times (SC1)** · plot [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slides 19–20]
  - x-axis: r/R₀ from 0 to 1. y-axis: $C_A/C_{A0}$.
  - Curves from $\frac{C_A}{C_{A0}} = \frac{1/R - 1/r}{1/R - 1/R_0}$ for R/R₀ = 0.8, 0.6, 0.4, 0.2: each is 0 at r = R and rises to 1 at r = R₀.
- **Core radius vs time for the three controlling mechanisms** · plot [Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slide 24; Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slides 24–25]
  - x-axis: $t/t_C$ from 0 to 1. y-axis: $R/R_0$.
  - Reaction-limited: $R/R_0 = 1 - t/t_C$ (straight line).
  - Gas-film diffusion (SC2): $R/R_0 = \sqrt{1 - t/t_C}$.
  - Ash-layer diffusion (SC1): solve $1 - 3\xi^2 + 2\xi^3 = t/t_C$ for $\xi = R/R_0$.
- **Interactive plot**: Exercise 12 carbon particle, $d_0$ = 0.6 mm, 5 vol % O₂, 1200 K, 1 atm, $\rho$ = 1200 kg/m³, $k_r$ = 0.4 m/s, $D_{O_2}$ = 1.5·10⁻⁴ m²/s.
  - Plot R(t) and burned fraction $1 - (R/R_0)^3$ vs t (0–250 s) for three models:
    - (i) reaction-limited: $R = R_0 - \frac{k_rC_{O_2}M_C}{\rho M_{O_2}}t$;
    - (ii) film-limited with Sh = 2 ($k_c = D/R$): $R_0^2 - R^2 = \frac{2DC_{O_2}M_C}{\rho M_{O_2}}t$;
    - (iii) both in series: $\frac{dR}{dt} = -\frac{M_CC_{O_2}}{\rho M_{O_2}}\frac{1}{1/k_r + R/D}$.
  - Sliders: $k_r$, D, $d_0$.
  - Expected: $t_C$ ≈ 148 s (i), 59 s (ii), 207 s (iii). (Computed here.)
  - [TKP4110 Exercise 12 2026.pdf, p. 1; Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slides 24–25]

## Equations

### Mole balance on O₂ in the shell (no reaction, quasi-steady)
$$\frac{d}{dr}\left(W_{Ar}\,r^2\right) = 0,\qquad W_{Ar} = -D_e\frac{dC_A}{dr}\;\Rightarrow\;\frac{d}{dr}\left(r^2\frac{dC_A}{dr}\right) = 0$$
[Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slide 19]

### Concentration profile and flux (SC1: $C_A(R_0) = C_{A0}$, $C_A(R) = 0$)
$$\frac{C_A}{C_{A0}} = \frac{1/R - 1/r}{1/R - 1/R_0},\qquad W_A = \frac{-D_eC_{A0}}{\left(\frac1R - \frac1{R_0}\right)r^2}$$
[Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slides 20–21]

### Balance on the solid core
$$r''_C\,4\pi R^2 = \frac{d}{dt}\left(\tfrac43\pi R^3\rho_C\phi_C\right)\;\Rightarrow\;\frac{dR}{dt} = \frac{r''_C}{\rho_C\phi_C}$$
[Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slide 22] (Lecture 21 writes $\rho_C$ only; $\phi_C$ appears on slide 22 and in Lecture 22.)

### Time to shrink to R, and burnout time (SC1, ash-layer diffusion)
$$-r''_C = \frac{D_eC_{A0}}{R - R^2/R_0},\qquad t = \left[1 - 3\left(\frac{R}{R_0}\right)^2 + 2\left(\frac{R}{R_0}\right)^3\right]\frac{\rho_CR_0^2}{6D_eC_{A0}},\qquad t_C = \frac{\rho_CR_0^2}{6D_eC_{A0}}$$
| Symbol | Meaning | Unit |
|---|---|---|
| R, R₀ | core radius, initial (outer) radius | m |
| $D_e$ | effective diffusivity of O₂ | m²/s |
| $C_{A0}$ | O₂ concentration at R₀ | mol/m³ |
| $\rho_C$ | molar density of C in the core | mol/m³ |
| $t_C$ | time for complete consumption | s |
Valid when diffusion through the layer controls, for a quasi-steady profile and EMCD. [Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slides 22–24; Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slides 19–20]

### SC2 limiting cases ($C_A(\infty) = C_{A\infty}$)
$$C_A = C_{A\infty}\left(1 - \frac{R}{r}\right)$$
$$\text{Reaction-limited: } R_0 - R = \frac{k_rC_{As}}{\rho_c\phi_c}t$$
$$\text{Diffusion-limited: } R_0^2 - R^2 = \frac{2D_{AB}C_{A\infty}}{\rho_c\phi_c}t,\qquad t_C = \frac{R_0^2\rho_c\phi_c}{2D_{AB}C_{A\infty}} = \frac{d_p^2\rho_c\phi_c}{8D_{AB}C_{A\infty}}$$
Diffusion-limited corresponds to Sh = 2, i.e. $k_c = D_{AB}/R$. [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slides 23–25]

## Worked example
**Lecture 21/22: catalyst regeneration, C + O₂ → CO₂ (SC1)** [Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slides 19–24; Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slides 16–20]
1. **O₂ balance on the shell r → r + Δr**: $W_{Ar}4\pi r^2|_r - W_{Ar}4\pi r^2|_{r+\Delta r} = 0$. Divide by $-4\pi\Delta r$ and let Δr → 0: $\frac{d}{dr}(W_{Ar}r^2) = 0$.
2. **Flux**: EMCD ($W_{O_2} = -W_{CO_2}$) gives $W_A = -D_e\,dC_A/dr$, so $\frac{d}{dr}\left(r^2\frac{dC_A}{dr}\right) = 0$.
3. **Integrate twice**: $C_A = -K_1/r + K_2$. With $C_A(R) = 0$, $K_2 = K_1/R$; with $C_A(R_0) = C_{A0}$, this gives $\frac{C_A}{C_{A0}} = \frac{1/R - 1/r}{1/R - 1/R_0}$.
4. **Flux at the core surface**: $W_A = -D_e\,dC_A/dr$ evaluated at r = R, so $-r''_C = \frac{D_eC_{A0}}{R - R^2/R_0}$.
5. **Core balance**: $\frac{dR}{dt} = \frac{r''_C}{\rho_C} = -\frac{D_eC_{A0}}{\rho_C}\frac{1}{R - R^2/R_0}$.
6. **Integrate** from R₀ to R: $\frac{R^2}{2} - \frac{R^3}{3R_0} - \frac{R_0^2}{2} + \frac{R_0^2}{3} = -\frac{D_eC_{A0}}{\rho_C}t$.
7. **Rearrange**: $t = \left[1 - 3\left(\frac{R}{R_0}\right)^2 + 2\left(\frac{R}{R_0}\right)^3\right]\frac{\rho_CR_0^2}{6D_eC_{A0}}$. At R = 0: $t_C = \frac{\rho_CR_0^2}{6D_eC_{A0}}$.

## Faded example
**Exercise 12: carbon combustion in a fluidized bed, surface reaction rate-determining** [TKP4110 Exercise 12 2026.pdf, p. 1] (No solution in the files; numbers computed here.)
Given: $d_0$ = 0.6 mm (R_i = 3·10⁻⁴ m), 5 vol % O₂, 1200 K, 1 atm, first order in O₂, ρ = 1200 kg/m³, $k_r$ = 0.4 m/s, $M_{O_2}$ = 32, $M_C$ = 12.
1. **(try)** Show $t = \frac{\rho M_{O_2}}{k_rC_{O_2}M_C}(R_i - R)$, with $C_{O_2}$ in kg/m³.
   → Core balance: $\frac{\rho}{M_C}\frac{dR}{dt} = -\frac{k_rC_{O_2}}{M_{O_2}}$. The right side is constant, so R falls linearly; integrate.
2. **(try)** $C_{O_2}$ in kg/m³?
   → $0.05\cdot\frac{101\,325}{8.314\cdot1200}\cdot 32$ g/m³ = 16.2 g/m³ = 0.0162 kg/m³.
3. **(try)** Time for complete combustion?
   → $t_C = \frac{1200\cdot32\cdot3\cdot10^{-4}}{0.4\cdot0.0162\cdot12} \approx 148$ s ≈ 2.5 min.
4. **(try)** Fraction reacted after 1 and 2 min?
   → $1 - (R/R_0)^3$ with $R/R_0 = 1 - t/t_C$: 0.79 after 60 s and 0.993 after 120 s.
5. **(try)** Is reaction control reasonable? Small particles give Sh ≈ 2.
   → $k_c = 2D/d_p = 2\cdot1.5\cdot10^{-4}/6\cdot10^{-4} = 0.5$ m/s, about the same as $k_r$ = 0.4 m/s. Not reasonable: both resistances matter. With both in series, $t_C$ ≈ 207 s instead of 148 s. As R shrinks, $k_c$ grows, so the reaction does dominate near the end.

## Exam traps
- **Boundary conditions differ by book version**: SC1 ($C_{A0}$ at R₀) gives the factor 6 and the cubic form; SC2 ($C_{A\infty}$ at ∞) gives the factor 2 and $R_0^2 - R^2$. Check which geometry is meant. [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slide 21; Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slide 18]
- **R vs $d_p$**: the book converts to $d_p = 2R$, so $t_C = d_p^2\rho_c\phi_c/(8D_{AB}C_{A\infty})$. The slides keep R. [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slides 21, 25]
- **Book integration error**: Lecture 21 slide 18 flags "1 case of erroneous integration (eq 14-58)" in the book; trust the slide derivation. [Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slide 18]
- **Stoichiometry and units**: mass-based concentrations need the $M_{O_2}/M_C$ factor (Exercise 12). [TKP4110 Exercise 12 2026.pdf, p. 1]
- **"Fraction reacted" is a volume fraction**: $1 - (R/R_0)^3$, not $1 - R/R_0$. [TKP4110 Exercise 12 2026.pdf, p. 1] (Computed here.)
- **Growth instead of shrinkage**: H2016 P3b is the same algebra with the sign reversed ($R^2 = R_0^2 + \frac{2D_AC_{Ab}M_B}{\rho_B}t$). [2016H Eksamen.pdf, p. 5, P3b]

## Past exam tasks
- H2016 P3b: Si particle growth from silane under film control, Sh = 2 (mirror image of SC2 case 2). [2016H Eksamen.pdf; 2016H Løsning.pdf]
> GAP: no H2017–H2025 exam task on the shrinking core model.

## Test yourself
**Q:** In SC2 with diffusion control, how much longer does it take to burn a particle twice as large?
**A:** $t_C \propto R_0^2$, so four times as long. If the reaction controls, $t_C \propto R_0$, so twice as long. [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slides 24–25]

**Q:** Why can the O₂ profile be treated as steady even though R changes?
**A:** The core shrinks slowly compared with how fast O₂ diffuses across the layer, so at each instant the profile is the steady solution for the current R (no accumulation in the layer). [Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slide 19]

**Q:** What does $\frac{d}{dr}(W_{Ar}r^2) = 0$ physically mean?
**A:** The total molar flow of O₂ through any spherical shell, $4\pi r^2W_A$, is the same at every r, because nothing reacts in the layer. [Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slide 19]

**Q:** For Exercise 12, when R has dropped to $R_0/2$, has half the carbon burned?
**A:** No: $1 - (1/2)^3 = 87.5$ % has burned. (Computed here.)

## Sources
- [Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slides 16–25]
- [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slides 13–25]
- [TKP4110 Exercise 12 2026.pdf, p. 1]
- [2016H Eksamen.pdf, p. 5, P3b]; [2016H Løsning.pdf]
