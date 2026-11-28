---
slug: 26-external-diffusion-film
title: External diffusion — film model, mass transfer coefficient and the Frössling correlation
topic: mass-transfer
exam_weight: medium
exam_weight_note: "4 of 8 exams (H2016 P3b, H2017 P4.1–4.2, H2024 P2g, H2025 P5); plus MC H2025 Q8, Q16, Q20"
builds_on: [15-catalysis-basics-adsorption, 18-site-counting-tof-differential-reactor]
used_in: [27-shrinking-core-model, 28-mass-transfer-packed-bed, 30-overall-effectiveness-diagnosing-limitations, 29-internal-diffusion-thiele-effectiveness]
sources: ["Lecture 20 Chapter 14 External diffusion.pdf", "Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf", "2025H Exam.pdf", "2025H Exam solution.pdf", "2017H Exam  DEC.pdf", "2017H Solution DEC.pdf", "2016H Eksamen.pdf", "2016H Løsning.pdf", "2024H Exam.pdf", "2024H Exam solution.pdf"]
---

## Pretest
**Q:** For a catalytic reaction, which concentration goes into the rate law: $C_{Ab}$ or $C_{As}$?
**A:** The concentration at the catalyst surface, $C_{As}$. It equals $C_{Ab}$ only if diffusion is fast compared with reaction. [Lecture 20 Chapter 14 External diffusion.pdf, slides 9–10]

**Q:** What is the flux through the stagnant film in terms of a mass transfer coefficient?
**A:** $W_A = k_c(C_{Ab} - C_{As})$, with $k_c = D_{AB}/\delta$. [Lecture 20 Chapter 14 External diffusion.pdf, slide 15]

**Q:** You raise the fluid velocity and the observed rate goes up. What limits the rate?
**A:** External mass transfer: $k_c$ grows with U, while $k_r$ does not depend on U. [Lecture 20 Chapter 14 External diffusion.pdf, slide 19]

## Mental model
Fluid sticks to the pellet surface, so around every particle there is a thin, nearly stagnant boundary layer. Through it, reactant can only move by diffusion, which is slow. [Lecture 20 Chapter 14 External diffusion.pdf, slides 8, 14] So the surface sees a lower concentration than the bulk, and the rate law must use $C_{As}$. [Lecture 20 Chapter 14 External diffusion.pdf, slide 9] At steady state, what diffuses through the film equals what reacts at the surface. That turns the flux expression and the rate law into two resistances in series. [Lecture 20 Chapter 14 External diffusion.pdf, slide 18] Whichever resistance is larger controls the rate. Fast reaction: $C_{As} \to 0$ and the rate is $k_cC_{Ab}$, which depends on flow velocity and particle size. Slow reaction: $C_{As} \approx C_{Ab}$, the rate is independent of U, and only temperature helps. [Lecture 20 Chapter 14 External diffusion.pdf, slide 19] The film thickness, and hence $k_c$, comes from fluid dynamics through the Sherwood number (Frössling correlation). Higher U or smaller $d_p$ means a thinner film. [Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slides 11–12]

## Concepts and definitions
- **Seven steps of a catalytic process**, including external and internal mass transfer as well as adsorption, surface reaction and desorption. [Lecture 20 Chapter 14 External diffusion.pdf, slide 10]
- **Molar flux** $\mathbf W_A$: mol/(area·time) relative to a fixed point. $F_{Az} = A_cW_{Az}$. [Lecture 20 Chapter 14 External diffusion.pdf, slide 11]
- **Diffusive plus bulk flux**: $\mathbf W_A = \mathbf J_A + \mathbf B_A$ with $\mathbf B_A = y_A\sum\mathbf W_i = C_A\mathbf V$. [Lecture 20 Chapter 14 External diffusion.pdf, slides 11–12]
- **Fick's first law**: $\mathbf J_A = -cD_{AB}\nabla y_A$; at constant total concentration, $\mathbf J_A = -D_{AB}\nabla C_A$. [Lecture 20 Chapter 14 External diffusion.pdf, slide 12]
- **Equimolar counter-diffusion (EMCD)**: $\mathbf W_A = -\mathbf W_B$, so $\mathbf W_A = \mathbf J_A$. **Dilute A** ($y_A$ small): $\mathbf W_A \approx \mathbf J_A$. Even 1 M in water gives only $y_A$ = 0.018. [Lecture 20 Chapter 14 External diffusion.pdf, slide 13]
- **Stagnant film model**: all the resistance sits in a layer of thickness δ; there is no reaction or accumulation inside it; δ ≪ $d_p$ allows a 1D treatment. [Lecture 20 Chapter 14 External diffusion.pdf, slide 14]
- **Mass transfer coefficient**: $k_c = D_{AB}/\delta$ (m/s). [Lecture 20 Chapter 14 External diffusion.pdf, slide 15]
- **Sherwood, Reynolds and Schmidt numbers**: $Sh = k_cd_p/D_{AB}$, $Re = \rho Ud_p/\mu = Ud_p/\nu$, $Sc = \nu/D_{AB}$. [Lecture 20 Chapter 14 External diffusion.pdf, slides 15–16]
- **Boundary-layer thickness from fluid dynamics**: $\delta \approx 5.0\,X/Re^{1/2}$; low velocity gives a thick layer and high velocity a thin one. [Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slide 12]
- **Diffusion-limited vs reaction-limited**: $k_r \gg k_c$ means $C_{As} \approx 0$ and rate = $k_cC_{Ab}$, which depends on U. $k_c \gg k_r$ means $C_{As} \approx C_{Ab}$ and the rate is independent of U, but raising T helps. [Lecture 20 Chapter 14 External diffusion.pdf, slide 19]

## Visuals
- **Concentration profile through the film** · schematic [Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slides 12, 14]
  - Pellet surface on the left, bulk on the right, film of thickness δ between them.
  - $C_A$ rises linearly from $C_{As}$ at the surface to $C_{Ab}$ at z = δ.
  - Two panels: low velocity (thick δ, gentle slope) and high velocity (thin δ, steep slope, so a larger flux).
- **Observed rate vs fluid velocity** · curve sketch [Lecture 20 Chapter 14 External diffusion.pdf, slides 19–20]
  - x-axis: U (or $\dot V$). y-axis: $-r_A$.
  - Rate rises as $U^{1/2}$ (external-diffusion regime) and then plateaus when $k_c \gg k_r$ (reaction-limited).
  - Label the plateau "independent of velocity".
- **Diagnostic test: conversion vs flow at constant space time** · sketch [2017H Solution DEC.pdf, p. 5]
  - Beds with W₁ < W₂ < W₃ and $F_{A01}$ < $F_{A02}$ < $F_{A03}$, so $W/F_{A0}$ is the same.
  - Plot X vs $F_{A0}$: X rises and then becomes constant.
  - "When observed rate is constant with flow at constant space velocity, operation is external diffusion free."
- **Scaling table** · table [2024H Exam solution.pdf, p. 8]

  | Limitation | velocity U | particle size $d_p$ | temperature |
  |---|---|---|---|
  | External | $U^{1/2}$ | $d_p^{-3/2}$ | linear (weak) |
  | Internal | independent | $d_p^{-1}$ | exponential |
  | Surface reaction | independent | independent | exponential |

- **Interactive plot**: Overall rate per external area $-r''_A = \frac{k_rk_c}{k_r + k_c}C_{Ab}$ vs U.
  - $k_c = \frac{D_{AB}}{d_p}\left(2 + 0.6Re^{1/2}Sc^{1/3}\right)$, with course values $D_{AB} = 10^{-10}$ m²/s, ν = 0.5·10⁻⁶ m²/s, $C_{Ab}$ = 1000 mol/m³.
  - Sliders: $d_p$ 1–20 mm (default 10), $k_r$ 10⁻⁷–10⁻⁴ m/s (log), U 0.001–1 m/s (log x-axis).
  - Show $k_c$, $C_{As}/C_{Ab} = k_c/(k_r + k_c)$, δ = $D_{AB}/k_c$, and which regime applies.
  - Check: at U = 0.1 m/s, $d_p$ = 1 cm, $k_r \to \infty$, expect $k_c$ = 4.61·10⁻⁶ m/s, flux 4.61·10⁻³ mol/(m²·s), δ = 22 µm.
  - [Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slides 13–15; 2025H Exam solution.pdf, p. 9]

## Equations

### Fick's first law and total flux
$$\mathbf W_A = -cD_{AB}\nabla y_A + y_A(\mathbf W_A + \mathbf W_B) = -D_{AB}\nabla C_A + C_A\mathbf V$$
EMCD or dilute A: $\mathbf W_A \approx \mathbf J_A = -D_{AB}\nabla C_A$. [Lecture 20 Chapter 14 External diffusion.pdf, slides 12–13]

### Film flux
$$W_A = k_c\,(C_{Ab} - C_{As}),\qquad k_c = \frac{D_{AB}}{\delta}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $W_A$ | molar flux to the surface | mol/(m²·s) |
| $k_c$ | mass transfer coefficient | m/s |
| $C_{Ab}$, $C_{As}$ | bulk and surface concentration of A | mol/m³ |
| δ | film (boundary-layer) thickness | m |
| $D_{AB}$ | diffusivity of A in B | m²/s |
Valid for steady state, a 1D film (δ ≪ $d_p$), EMCD or dilute A, and no reaction in the film. [Lecture 20 Chapter 14 External diffusion.pdf, slides 14–15; Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slide 14]

### Frössling correlation
$$Sh = \frac{k_cd_p}{D_{AB}} = 2 + 0.6\,Re^{1/2}Sc^{1/3},\quad Re = \frac{Ud_p}{\nu},\quad Sc = \frac{\nu}{D_{AB}}$$
At high Re the "2" is negligible:
$$k_c \approx 0.6\,\frac{D_{AB}^{2/3}}{\nu^{1/6}}\,\frac{U^{1/2}}{d_p^{1/2}}$$
"2" is the limit for a sphere in a stagnant fluid ($k_c = D_A/R$, used in H2016). [Lecture 20 Chapter 14 External diffusion.pdf, slides 15–16; Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slide 11; 2016H Eksamen.pdf]

### Surface reaction and diffusion in series (first order)
$$k_c(C_{Ab} - C_{As}) = k_rC_{As}\;\Rightarrow\; C_{As} = \frac{k_cC_{Ab}}{k_r + k_c},\qquad W_A = -r''_{A,s} = \frac{k_rk_c}{k_r + k_c}C_{Ab}$$
$-r''_{A,s}$ is per external surface area of catalyst; $k_r$ is in m/s. [Lecture 20 Chapter 14 External diffusion.pdf, slide 18]

### Rate per mass of catalyst when externally limited
$$-r'_A = k_ca_cC_A$$
$a_c$ is the external area per mass of catalyst (∝ 1/$d_p$), which gives the $d_p^{-3/2}$ scaling. [2017H Solution DEC.pdf, p. 5; 2024H Exam solution.pdf, p. 8]

## Worked example
**H2025 P5 = Lecture 21 Example 14-2: instantaneous reaction on a suspended pellet** [2025H Exam.pdf, p. 3, P5; 2025H Exam solution.pdf, pp. 9–10; Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slides 13–15]
Given: $d_p$ = 1 cm (R = 0.5 cm), $C_{Ab}$ = 1.0 M = 1000 mol/m³, U = 0.1 m/s, ν = 0.5·10⁻⁶ m²/s, $D_{AB}$ = 10⁻¹⁰ m²/s, A dilute, $C_{As}$ ≈ 0.
1. **Film model**: dilute A gives $W_{Az} = -D_{AB}\,dC_A/dz$, and $dW_{Az}/dz = 0$, so $C_A$ is linear in z. With $C_A(0) = C_{Ab}$ and $C_A(\delta) = 0$: $W_{Az} = D_{AB}C_{Ab}/\delta = k_cC_{Ab}$. [Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slide 14]
2. $Re = \frac{0.1\cdot 0.01}{0.5\cdot10^{-6}} = 2000$; $Sc = \frac{0.5\cdot10^{-6}}{10^{-10}} = 5000$.
3. $Sh = 2 + 0.6\cdot 2000^{1/2}\cdot 5000^{1/3} = 2 + 0.6\cdot 44.7\cdot 17.1 = 461$ (the "2" is negligible).
4. $k_c = \frac{D_{AB}Sh}{d_p} = \frac{10^{-10}\cdot 461}{0.01} = 4.61\cdot10^{-6}$ m/s.
5. **(a) Flux**: $W_A = k_c(C_{Ab} - 0) = 4.61\cdot10^{-6}\cdot 1000 = 4.61\cdot10^{-3}$ mol/(m²·s).
6. **(b) Rate**: the reaction is instantaneous, so $-r''_{A,s} = W_A = 4.61\cdot10^{-3}$ mol/(m²·s).
7. **(c) Film thickness**: $\delta = D_{AB}/k_c = 10^{-10}/4.61\cdot10^{-6} = 2.2\cdot10^{-5}$ m = 22 µm.
8. **(d) Effect of a larger U**: $k_c \propto U^{1/2}$, so the flux and rate rise as $U^{0.5}$ and δ falls as $U^{-0.5}$.

## Faded example
**H2016 P3b: silicon particle growing from silane, external-diffusion controlled** [2016H Eksamen.pdf, p. 5, P3b; 2016H Løsning.pdf]
Given: $k_c = D_A/R$ (Sh = 2). Rate controlled by mass transfer, so $C_{As} \ll C_{Ab}$. $C_{Ab}$ constant. Spherical B with density $\rho_B$ and molar mass $M_B$. Show that $R^2 = R_0^2 + \frac{2D_AC_{Ab}M_B}{\rho_B}t$.
1. Flux to the surface: $W_A = k_c(C_{Ab} - C_{As}) \approx \frac{D_A}{R}C_{Ab}$.
2. **(try)** Mole balance on B (generated = accumulated):
   → $\frac{d}{dt}\left(\frac43\pi R^3\frac{\rho_B}{M_B}\right) = 4\pi R^2\,W_A$
3. **(try)** Simplify:
   → $\frac{\rho_B}{M_B}\frac{dR}{dt} = \frac{D_AC_{Ab}}{R}$
4. **(try)** Separate and integrate from $R_0$ at t = 0:
   → $\int_{R_0}^{R}R\,dR = \frac{D_AC_{Ab}M_B}{\rho_B}t$, so $R^2 = R_0^2 + \frac{2D_AC_{Ab}M_B}{\rho_B}t$
5. Note: the growth slows because $k_c = D_A/R$ falls as the particle grows.

## Exam traps
- **Use $C_{As}$, not $C_{Ab}$, in the rate law** for heterogeneous reactions. [Lecture 20 Chapter 14 External diffusion.pdf, slides 9–10]
- **$d_p$ vs R**: Sh and Re use the diameter. H2025 gives R = 0.5 cm, so $d_p$ = 0.01 m. [2025H Exam.pdf; 2025H Exam solution.pdf, p. 9]
- **Unit of $C_{Ab}$**: 1 M = 1000 mol/m³ when $k_c$ is in m/s. [2025H Exam solution.pdf, p. 9]
- **Scaling, not just direction**: flux ∝ $U^{1/2}$ and δ ∝ $U^{-1/2}$. The exam asks how things change. [2025H Exam solution.pdf, p. 10]
- **Two ways to speed up an externally limited rate**: increase U or decrease $d_p$. Justify with $k_c \propto U^{1/2}/d_p^{1/2}$ and $a_c \propto 1/d_p$. Raising T barely helps (only through $D_{AB}$). [2017H Solution DEC.pdf, p. 5; 2024H Exam solution.pdf, p. 8]
- **Confirm no external limitation experimentally**: vary the flow at constant $W/F_{A0}$. If X does not change, external diffusion is negligible. [2017H Solution DEC.pdf, p. 5]
- **MC**: external resistance lies between the fluid bulk and the catalyst surface. It is reduced by increasing velocity, and likely when the surface reaction is very fast. [2025H Exam solution.pdf, pp. 11–13, Q8, Q16, Q20]

## Past exam tasks
- H2025 P5: flux, surface rate, boundary-layer thickness, effect of U (16 p). [2025H Exam.pdf, p. 3]
- H2017 P4.1–4.2: test procedure to exclude external/internal diffusion; two ways to raise an externally limited rate, with equations. [2017H Exam  DEC.pdf, p. 6]
- H2016 P3b: growth law $R^2(t)$ for a silicon particle under film control with Sh = 2. [2016H Eksamen.pdf]
- H2024 P2g: table of how U, $d_p$ and T affect external, internal and surface-reaction-limited rates. [2024H Exam.pdf, p. 8]
- H2025 MC Q8, Q16, Q20. [2025H Exam.pdf]

## Test yourself
**Q:** In H2025 P5, by what factor does the flux change if U is quadrupled to 0.4 m/s?
**A:** $W_A \propto U^{1/2}$, so it doubles, to ≈ 9.2·10⁻³ mol/(m²·s); δ halves to ≈ 11 µm. [2025H Exam solution.pdf, p. 10] (The numbers are computed here.)

**Q:** First order, $k_r = k_c$. What is $C_{As}/C_{Ab}$, and what fraction of the "intrinsic" rate $k_rC_{Ab}$ do you get?
**A:** $C_{As}/C_{Ab} = k_c/(k_r + k_c) = 1/2$, so half. [Lecture 20 Chapter 14 External diffusion.pdf, slide 18]

**Q:** Why does raising the temperature hardly help when external diffusion controls?
**A:** The rate is $k_cC_{Ab}$, and $k_c$ depends on $D_{AB}$, ν and U, not on the activation energy. The T dependence is only weak ("linear"). [Lecture 20 Chapter 14 External diffusion.pdf, slide 19; 2024H Exam solution.pdf, p. 8]

**Q:** What are the two common simplifying cases that give $W_A \approx J_A$?
**A:** Equimolar counter-diffusion ($W_A = -W_B$) and dilute A ($y_A$ small). [Lecture 20 Chapter 14 External diffusion.pdf, slide 13]

**Q:** At high Re, how does $k_c$ scale with $d_p$, and how does the per-mass rate $k_ca_cC_A$ scale?
**A:** $k_c \propto d_p^{-1/2}$ and $a_c \propto d_p^{-1}$, so the rate goes as $d_p^{-3/2}$. [Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slide 11; 2024H Exam solution.pdf, p. 8]

## Sources
- [Lecture 20 Chapter 14 External diffusion.pdf, slides 7–20]
- [Lecture 21 Chapter 14 External diffusion effects on heterogeneous reactions.pdf, slides 4–15]
- [2025H Exam.pdf, pp. 3, 5–7, P5 and MC Q8, Q16, Q20]; [2025H Exam solution.pdf, pp. 9–13]
- [2017H Exam  DEC.pdf, p. 5, P4]; [2017H Solution DEC.pdf, p. 5]
- [2016H Eksamen.pdf, p. 5, P3b]; [2016H Løsning.pdf]
- [2024H Exam.pdf, p. 18, P2g]; [2024H Exam solution.pdf, p. 8]
