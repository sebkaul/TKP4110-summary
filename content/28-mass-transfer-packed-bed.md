---
slug: 28-mass-transfer-packed-bed
title: External mass transfer in a packed bed — conversion when the film controls
topic: mass-transfer
exam_weight: low
exam_weight_note: "0 of 8 exams directly; H2017 P4.4 asks for the generalized form X = 1 − exp(−ρ_b k'' S_a Ω L/U) (see page 30); Exercise 13 b–c; Lecture 22 Excel model"
builds_on: [26-external-diffusion-film, 01-mole-balances-ideal-reactors, 08-pbr-pressure-drop]
used_in: [30-overall-effectiveness-diagnosing-limitations, 29-internal-diffusion-thiele-effectiveness]
sources: ["Lecture 22 Chapter 14 External diffusion SC and PBR.pdf", "Lecture 22 - PBR-ext.-mass-transfer.xlsx", "TKP4110 Exercise 13 2026.pdf", "2017H Exam  DEC.pdf", "2017H Solution DEC.pdf", "2024H Exam solution.pdf"]
---

## Pretest
**Q:** In a packed bed limited by external mass transfer, do you need the rate law to find the conversion?
**A:** No. If the reaction is mass-transfer limited, $C_A = C_{A0}e^{-a_ck_cz/U}$, and the kinetics drop out. [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slide 32]

**Q:** What is $a_c$ for a packed bed of spheres?
**A:** $a_c = 6(1-\phi)/d_p$: external catalyst surface per reactor volume (m²/m³). [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slides 27–28]

**Q:** Which of these change X in an externally limited bed: U, $d_p$, temperature?
**A:** U and $d_p$ strongly ($k_c \propto U^{1/2}/d_p^{1/2}$ and $a_c \propto 1/d_p$); temperature only weakly. [Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slide 11; 2024H Exam solution.pdf, p. 8]

## Mental model
Think of the bed as a PFR whose "rate" is the flux through the film around each pellet, multiplied by how much pellet surface each volume element contains. [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slides 27–31] Along the bed, convection carries A forward (axial diffusion is neglected). Sideways, A diffuses through the film and is consumed instantly at the surface, so $C_{As} \approx 0$. [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slides 29–32] That gives a first-order-looking decay: the bulk concentration falls exponentially with length, with a "rate constant" of $a_ck_c/U$ per metre. [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slides 32–34] So the levers are pure transport: a slower flow gives more contact time, smaller particles give more surface and a thinner film, and a longer bed. The intrinsic kinetics don't appear at all. [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slides 32, 35]

## Concepts and definitions
- **Steady-state mole balance on Δz**: $F_{Az}|_z - F_{Az}|_{z+\Delta z} + r''_Aa_c(A_c\Delta z) = 0$. [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slide 27]
- **$r''_A$**: rate of generation of A per external catalyst surface area, mol/(s·m²). [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slide 27]
- **$a_c$**: external surface area of catalyst per bed volume, $a_c = 6(1-\Phi)/d_p$ (m²/m³) for packed beds of spheres. Φ is the bed porosity (void fraction) and $A_c$ the reactor cross-section. [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slides 27–28]
- **Axial flux**: $F_{Az} = A_cW_{Az} = A_c(J_{Az} + B_{Az})$. With $J_{Az} \ll B_{Az}$ (negligible axial diffusion/dispersion), $F_{Az} = A_cUC_A$, where U is the superficial molar-average velocity (m/s). [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slide 29]
- **Film flux equals rate at steady state**: $-r''_A = W_{Ar} = k_c(C_A - C_{As})$. [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slide 30]
- **Mass-transfer limited**: $C_{As} \approx 0$, so $-r''_A = k_cC_A$. [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slides 31–32]
- **"What if?"**: the effect of mass-transfer limitation on series vs parallel arrangement of otherwise equal reactors, and on increasing reactor temperature. [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slide 35]

## Visuals
- **Packed bed with differential slice and pellet zoom** · schematic [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slides 26–32]
  - Tube from z = 0 to L with $F_{Az}$ in and out, and a slice z to z + Δz.
  - Zoom on one pellet showing the boundary layer: $C_A$ (bulk) outside, $C_{As}$ at the surface, flux $W_{Ar}$ inward.
- **Concentration and conversion profiles** · plot [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slides 32, 34]
  - x-axis: z/L. Left panel: $C_A/C_{A0}$ decaying exponentially from 1. Right panel: X rising from 0 towards 1.
- **Interactive plot**: Lecture 22 Excel model.
  - Defaults: Φ = 0.5, $d_p$ = 0.01 m, ρ = 0.5 kg/m³, μ = 2.5·10⁻⁵ Pa·s, $D_e$ = 5·10⁻⁵ m²/s, U = 1 m/s, $C_{A0}$ = 10 mol/m³, L = 0.25 m.
  - Computed: $a_c = 6(1-\Phi)/d_p$; $Re = \rho Ud_p/\mu$; $Sc = \mu/(\rho D_e)$; $Sh = 2 + 0.6Re^{1/2}Sc^{1/3}$; $k_c = Sh\,D_e/d_p$; δ = $D_e/k_c$.
  - Plot $C_A(z)$ and X(z) for 0–L. Sliders: U (0.1–5 m/s), $d_p$ (1–20 mm), Φ (0.3–0.7), L.
  - Readouts: $a_c$, Re, Sh, $k_c$, δ, X(L). Expected at defaults: $a_c$ = 300 m²/m³, Re = 200, Sc = 1, Sh = 10.49, $k_c$ = 0.0524 m/s, δ = 0.95 mm, X(0.1 m) = 0.79, X(0.25 m) = 0.980.
  - [Lecture 22 - PBR-ext.-mass-transfer.xlsx]

## Equations

### Mole balance on the bed
$$-\frac{1}{A_c}\frac{dF_{Az}}{dz} + r''_Aa_c = 0,\qquad F_{Az} = A_cUC_A\;\Rightarrow\; -U\frac{dC_A}{dz} + r''_Aa_c = 0$$
Valid for steady state, constant U and negligible axial dispersion. [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slides 28–29]

### Combine with the film flux
$$-U\frac{dC_A}{dz} - a_ck_c(C_A - C_{As}) = 0$$
[Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slides 30–31]

### Mass-transfer limited ($C_{As} \approx 0$)
$$C_A = C_{A0}\,e^{-\frac{a_ck_c}{U}z},\qquad -r''_A = k_cC_{A0}\,e^{-\frac{a_ck_c}{U}z}$$
$$X = 1 - e^{-\frac{a_ck_c}{U}L},\qquad \ln\frac{1}{1-X} = \frac{a_ck_c}{U}L$$
| Symbol | Meaning | Unit |
|---|---|---|
| $a_c$ | external catalyst surface per bed volume, $6(1-\Phi)/d_p$ | m²/m³ |
| $k_c$ | mass transfer coefficient | m/s |
| U | superficial velocity | m/s |
| L | bed length | m |
| Φ | bed porosity (void fraction) | – |
[Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slides 31–34]

### $k_c$ from Sherwood (as used in the Excel)
$$k_c = \frac{D_e}{d_p}\left(2 + 0.6Re^{1/2}Sc^{1/3}\right),\qquad Re = \frac{\rho Ud_p}{\mu},\quad Sc = \frac{\mu}{\rho D_e}$$
[Lecture 22 - PBR-ext.-mass-transfer.xlsx; Lecture 20 Chapter 14 External diffusion.pdf, slides 15–16]

## Worked example
**Lecture 22 Excel: A → B in a packed bed, external mass transfer controlling** [Lecture 22 - PBR-ext.-mass-transfer.xlsx; Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slides 27–34]
1. **Surface per volume**: $a_c = 6(1 - 0.5)/0.01 = 300$ m²/m³.
2. **Dimensionless groups**: $Re = \frac{0.5\cdot1\cdot0.01}{2.5\cdot10^{-5}} = 200$; $Sc = \frac{2.5\cdot10^{-5}}{0.5\cdot5\cdot10^{-5}} = 1$.
3. **Sherwood**: $Sh = 2 + 0.6\sqrt{200}\cdot1 = 10.49$.
4. **Mass transfer coefficient**: $k_c = 10.49\cdot5\cdot10^{-5}/0.01 = 0.0524$ m/s; film thickness δ = $D_e/k_c$ = 0.95 mm.
5. **Decay constant**: $a_ck_c/U = 300\cdot0.0524/1 = 15.7$ m⁻¹.
6. **Conversion**: at L = 0.1 m, $X = 1 - e^{-1.57} = 0.79$; at L = 0.25 m, $X = 1 - e^{-3.93} = 0.980$.

## Faded example
**Exercise 13 b–c: differential reactor, gradients across the film** [TKP4110 Exercise 13 2026.pdf, p. 1] (No solution in the files; the answer path is derived here.)
Given: d = specific external surface area (m²/kg cat); $k_C$ = mass transfer coefficient of B (kmol/(m²·h·atm)); h = heat transfer coefficient (kcal/(m²·h·°C)); $-\Delta H_{rx}$ (kcal/kmol); measured rate r (kmol/(h·kg cat)).
1. **(try)** At steady state, how is the film flux of B related to the measured rate?
   → What crosses the film reacts: $k_C\,d\,(p_{Bb} - p_{Bs}) = r$.
2. **(try)** Partial-pressure difference:
   → $\Delta p_B = p_{Bb} - p_{Bs} = \dfrac{r}{k_C\,d}$
3. **(try)** Heat balance on the pellet surface for an exothermic reaction:
   → Heat released = heat transferred through the film: $(-\Delta H_{rx})\,r = h\,d\,(T_s - T_b)$
4. **(try)** Surface temperature:
   → $T_s = T_b + \dfrac{(-\Delta H_{rx})\,r}{h\,d}$
5. Part a (CSTR), as a check: from the outlet composition (37.5/37.5/25 %) with an equimolar feed, X = 0.40; $F_{A0}$ = 2.5 kmol/h; W = 1/0.0162 = 61.7 kg. (Computed here.)

## Exam traps
- **U is the superficial velocity** (based on the empty tube), not the interstitial velocity. [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slide 29]
- **Units of $a_c$**: per bed volume (m²/m³) in this formulation, not per mass. A per-mass version ($a_c$ in m²/kg, or $S_a$ with $\rho_b$) shows up in H2017 and H2024. [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slide 27; 2017H Exam  DEC.pdf, p. 6, P4.4; 2024H Exam solution.pdf]
- **Don't plug in kinetics**: if the problem states the reaction is mass-transfer limited, X is set by $a_ck_cL/U$ alone. [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slide 32]
- **Increasing U has two effects**: $k_c \propto U^{1/2}$ goes up, but residence time ∝ 1/U goes down. Net $\ln\frac{1}{1-X} \propto L/U^{1/2}$, so X **drops** with higher U at fixed L. (Computed here from slides 31–34 and Lecture 21 slide 11.)
- **Series vs parallel (slide 35 "what if")**: for two equal beds, series doubles both L and U compared with parallel. $\ln\frac{1}{1-X} \propto L/U^{1/2}$ then gives a factor $2/\sqrt2 = \sqrt2$ in favour of series. (Computed here.)
- **Raising T hardly helps** when the film controls: $k_c$ depends on T only through $D_{AB}$ and ν. [2024H Exam solution.pdf, p. 8]
- **Assumptions to list** (H2017 P4.4 asks for them): steady state, plug flow, negligible axial diffusion ($J_{Az} \ll B_{Az}$), constant U, isothermal, first-order or MT-limited surface step. [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slides 27–31; 2017H Exam  DEC.pdf, p. 6, P4.4]

## Past exam tasks
- H2017 P4.4: derive $X = 1 - e^{-(\rho_bk''S_a\Omega L)/U}$ from the PBR mass balance, explaining symbols and assumptions. Same derivation as here, with $a_ck_c$ replaced by $\rho_bk''S_a\Omega$. The official solution just refers to the textbook (ch. 12.6). [2017H Exam  DEC.pdf, p. 6; 2017H Solution DEC.pdf, p. 6]
- Exercise 13 b–c: film pressure difference and surface temperature in a differential reactor. [TKP4110 Exercise 13 2026.pdf, p. 1]

## Test yourself
**Q:** In the Excel case, which bed length gives X = 0.99?
**A:** $L = \ln(100)/15.7 = 0.29$ m. (Computed here.)

**Q:** You halve $d_p$ (everything else fixed, high Re). By what factor does $a_ck_c$ change?
**A:** $a_c \propto 1/d_p$ (×2) and $k_c \propto d_p^{-1/2}$ (×√2), so it grows by ≈ 2.8. [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slide 27; Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slide 11]

**Q:** Why can $J_{Az}$ be dropped in the axial direction but not in the radial direction across the film?
**A:** Along the bed, convection (U·C_A) dominates. Across the stagnant film there is no convection, so diffusion is the only transport. [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slides 29–30; Lecture 20 Chapter 14 External diffusion.pdf, slide 8]

**Q:** How does the PBR expression change if both the film and the surface reaction (first order, $k_r$) matter?
**A:** Replace $k_c$ by the series combination $\frac{k_ck_r}{k_c + k_r}$, from $C_{As} = \frac{k_cC_A}{k_c + k_r}$. [Lecture 20 Chapter 14 External diffusion.pdf, slide 18; Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slide 31]

## Sources
- [Lecture 22 Chapter 14 External diffusion SC and PBR.pdf, slides 26–35]
- [Lecture 22 - PBR-ext.-mass-transfer.xlsx]
- [TKP4110 Exercise 13 2026.pdf, p. 1]
- [2017H Exam  DEC.pdf, p. 6, P4.4]; [2017H Solution DEC.pdf, p. 6]
- [2024H Exam solution.pdf, p. 8]
