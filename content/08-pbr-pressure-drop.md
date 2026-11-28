---
slug: 08-pbr-pressure-drop
title: Pressure drop in packed bed reactors (Ergun, α)
topic: isothermal-design
exam_weight: low
exam_weight_note: "numerical on 2 of 8 exams (H2020 P1b, H2025 P3); conceptual in H2024 2(i) and MC H2025 Q10"
builds_on: [01-mole-balances-ideal-reactors, 06-gas-phase-volume-change-equilibrium, 07-isothermal-design-algorithm, 02-design-equations-conversion]
used_in: [28-mass-transfer-packed-bed, 29-internal-diffusion-thiele-effectiveness]
sources:
  [
    "Lecture 6.pdf",
    "Lecture 7.pdf",
    "Lecture 14.pdf",
    "2025H Exam.pdf",
    "2025H Exam solution.pdf",
    "2020H Exam_EngBokmålNynorsk.pdf",
    "2020H Solution DEC.pdf",
    "2024H Exam.pdf",
    "2024H Exam solution.pdf",
  ]
---

## Pretest

**Q:** Does pressure drop affect liquid-phase reactions?
**A:** No. Pressure drop does not affect liquid-phase reactions. [Lecture 6.pdf, slide 13]

**Q:** Why must you use the _differential_ mole balance for a PBR with pressure drop?
**A:** Because the pressure, and with it the concentration, changes with $W$. The rate is then a function of both $X$ and $P$, and you need to integrate $dX/dW$ together with $dP/dW$. [Lecture 6.pdf, slides 13, 25]

**Q:** In a packed bed, does pressure drop increase with decreasing particle size, with increasing void fraction, or with decreasing flow rate?
**A:** With decreasing particle size. [2025H Exam solution.pdf, p. 11, P6 Q10]

## Mental model

Gas forced through a bed of pellets loses pressure to friction. Lower pressure means a lower gas concentration, $C_A \propto P$, and therefore a slower reaction further down the bed. [Lecture 6.pdf, slides 13–14] The Ergun equation describes the friction. It has a laminar (viscous) term and a turbulent (inertial) term, and both grow as the particles get smaller and the void fraction drops. [Lecture 6.pdf, slides 15–16] Fogler lumps all bed properties into one parameter, $\alpha$, so the pressure ratio $y = P/P_0$ obeys a simple ODE in catalyst weight. [Lecture 6.pdf, slides 22–24] This ODE is coupled to the mole balance through $(1+\varepsilon X)$. In the special case where the reaction is isothermal and $\varepsilon = 0$, the coupling disappears: $y = (1-\alpha W)^{1/2}$, and you can integrate by hand. [Lecture 6.pdf, slides 25, 29] Otherwise you solve $dX/dW$ and $dy/dW$ together numerically. [Lecture 6.pdf, slide 25]

## Concepts and definitions

- **Pressure drop in PBRs**: affects gas-phase reactions only. [Lecture 6.pdf, slide 13]
- **Ergun equation symbols**: $P$ pressure (kPa); $\phi$ porosity (void volume / total bed volume); $1-\phi$ (solid volume / total bed volume); $g_c$ conversion factor (1.0 in SI); $D_p$ particle diameter (m); $\mu$ gas viscosity (kg/(m·s)); $z$ length down the bed (m); $u$ superficial velocity (m/s); $\rho$ gas density (kg/m³); $G = \rho u$ superficial mass velocity (kg/(m²·s)). [Lecture 6.pdf, slide 15]
- **Laminar vs turbulent term**: the $150(1-\phi)\mu/D_p$ term is laminar; the $1.75G$ term is turbulent. [Lecture 6.pdf, slide 16]
- **Constant mass flow**: $\rho v = \rho_0 v_0$, so $\rho = \rho_0 v_0/v$ with $v = v_0\frac{F_T}{F_{T0}}\frac{P_0}{P}\frac{T}{T_0}$. [Lecture 6.pdf, slides 21–22]
- **Catalyst weight**: $W = V\rho_b = zA_c\rho_b = zA_c(1-\phi)\rho_c$, where $\rho_b$ is the bulk density, $\rho_c$ the solid catalyst density and $A_c$ the cross-section. [Lecture 6.pdf, slide 23]
- **$y$**: pressure ratio $P/P_0$. [Lecture 6.pdf, slide 24]
- **$\alpha$**: pressure-drop parameter, $\alpha = \dfrac{2\beta_0}{A_c(1-\phi)\rho_cP_0}$ (kg⁻¹). [Lecture 6.pdf, slide 23]
- **Coupled ODEs**: $dX/dW = f(X, y)$ and $dy/dW = f(y, X)$ must be solved simultaneously, e.g. in Polymath. There is an analytical solution only for isothermal operation with $\varepsilon = 0$. [Lecture 6.pdf, slide 25]

## Visuals

- **Ergun equation, annotated** · table-as-picture / equation callout [Lecture 6.pdf, slides 15–16]
  - $\dfrac{dP}{dz} = -\dfrac{G}{\rho g_cD_p}\left(\dfrac{1-\phi}{\phi^3}\right)\left[\underbrace{\dfrac{150(1-\phi)\mu}{D_p}}_{\text{LAMINAR}} + \underbrace{1.75G}_{\text{TURBULENT}}\right]$.
  - Hover labels for every symbol from the list above. Small cross-section sketch of a tube full of spheres with arrows for $u$ and a falling pressure gauge along $z$.
- **Effect of pressure drop along the bed: five curves** · curve sketch, small multiples [Lecture 6.pdf, slides 33–41; Lecture 7.pdf, slide 6]
  - x-axis on all: catalyst weight $W$.
  - (1) $y = P/P_0$: "No ΔP" flat at 1; "ΔP" falling as $(1-\alpha W)^{1/2}$, steeply near the end.
  - (2) $C_A$: both falling; the ΔP curve lies below. $C_A = C_{A0}(1-X)\frac{P}{P_0}$.
  - (3) $-r_A = kC_A^2$: both falling; the ΔP curve lies below.
  - (4) $X$: both rising; the ΔP curve lies below and flattens.
  - (5) $v/v_0$ (with $\varepsilon = 0$): "No ΔP" flat at 1.0; "ΔP" rising and curving sharply upward, $v/v_0 = (1+\varepsilon X)/y$.
  - The slides pose each panel as a quiz ("Which case is with pressure drop?"): reveal the labels on click.
- **Lecture 6 example, Polymath output** · plot [Lecture 6.pdf, slides 26–31]
  - x-axis: $W$ (kg), 0–100. Left y-axis: $X$ (–), 0–0.8. Right y-axis: $y$ (–), 0–1.
  - $X$ with ΔP reaching 0.602 at 100 kg; $X$ without ΔP reaching 0.75; $y$ falling from 1 to 0.1.
  - Callout with the Polymath input: $\alpha = 0.0099$, $C_{A0} = 0.2$, $k = 1.5$, $F_{A0} = 2$, $\varepsilon = 0$, $y = (1-\alpha W)^{0.5}$.
- **Flow-regime quiz** · table-as-picture [Lecture 6.pdf, slides 17–19]
  - Three cards: "ΔP grows with $u^2$", "ΔP grows with $1/d_p^2$", "ΔP independent of viscosity". Each asks laminar or turbulent?
  - Answers reasoned from the Ergun terms (the slides do not print them): $u^2$ → turbulent ($1.75G\cdot G$); $1/d_p^2$ → laminar ($\frac{1}{D_p}\cdot\frac{1}{D_p}$); no $\mu$ → turbulent.
- **Interactive plot**: $X(W)$ and $y(W)$ for the Lecture 6 example, $A + B \to 2C$, $\varepsilon = 0$, isothermal. Use $\frac{X}{1-X} = \frac{kC_{A0}^2}{F_{A0}}\left(W - \frac{\alpha W^2}{2}\right)$ with $kC_{A0}^2/F_{A0} = 1.5\cdot 0.2^2/2 = 0.03$ kg⁻¹, and $y = (1-\alpha W)^{1/2}$. Slider: $\alpha$ from 0 to 0.0099 kg⁻¹ (default 0.0099); $W$ axis 0 to $\min(100, 1/\alpha)$ kg. Show $X(100\text{ kg})$: 0.75 at $\alpha = 0$, 0.60 at $\alpha = 0.0099$. [Lecture 6.pdf, slides 26–31]

## Equations

### Ergun equation

$$\frac{dP}{dz} = -\frac{G}{\rho g_cD_p}\left(\frac{1-\phi}{\phi^3}\right)\left[\frac{150(1-\phi)\mu}{D_p} + 1.75G\right]$$
| Symbol | Meaning | Unit |
|---|---|---|
| $P$ | pressure | kPa |
| $z$ | length down the bed | m |
| $G$ | superficial mass velocity $\rho u$ | kg/(m²·s) |
| $\rho$ | gas density | kg/m³ |
| $g_c$ | conversion factor (1.0 in SI) | – |
| $D_p$ | particle diameter | m |
| $\phi$ | porosity (void fraction) | – |
| $\mu$ | gas viscosity | kg/(m·s) |
[Lecture 6.pdf, slides 15–16]

### Ergun with variable density

$$\frac{dP}{dz} = -\beta_0\frac{P_0}{P}\frac{T}{T_0}\frac{F_T}{F_{T0}},\qquad \beta_0 = \frac{G}{\rho_0g_cD_p}\left(\frac{1-\phi}{\phi^3}\right)\left[\frac{150(1-\phi)\mu}{D_p} + 1.75G\right]$$
| Symbol | Meaning | Unit |
|---|---|---|
| $\beta_0$ | Ergun constant at inlet conditions | kPa/m |
| $\rho_0$ | inlet gas density | kg/m³ |
Uses $\rho = \rho_0\frac{P}{P_0}\frac{T_0}{T}\frac{F_{T0}}{F_T}$. [Lecture 6.pdf, slide 22; Lecture 14.pdf, slide 18]

### Pressure ratio in terms of catalyst weight

$$\frac{dy}{dW} = -\frac{\alpha}{2y}\frac{T}{T_0}\frac{F_T}{F_{T0}} = -\frac{\alpha}{2y}(1+\varepsilon X)\frac{T}{T_0},\qquad y = \frac{P}{P_0},\qquad \alpha = \frac{2\beta_0}{A_c(1-\phi)\rho_cP_0}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $y$ | $P/P_0$ | – |
| $\alpha$ | pressure-drop parameter | kg⁻¹ |
| $A_c$ | bed cross-sectional area | m² |
| $\rho_c$ | solid catalyst density | kg/m³ |
Isothermal: $\dfrac{dy}{dW} = -\dfrac{\alpha}{2y}(1+\varepsilon X)$. [Lecture 6.pdf, slides 23–24]

### Analytical case: isothermal and $\varepsilon = 0$

$$y = (1-\alpha W)^{1/2}$$
From $2y\,dy = -\alpha\,dW$ with $y = 1$ at $W = 0$. Valid while $\alpha W < 1$. [Lecture 6.pdf, slide 29]

### Combined mole balance, second order $-r_A' = kC_A^2$ (or $kC_AC_B$ with equimolar feed)

$$\frac{dX}{dW} = \frac{kC_{A0}^2}{F_{A0}}\frac{(1-X)^2}{(1+\varepsilon X)^2}y^2$$
With $\varepsilon = 0$ and isothermal operation:
$$\frac{X}{1-X} = \frac{kC_{A0}^2}{F_{A0}}\left(W - \frac{\alpha W^2}{2}\right)$$
[Lecture 6.pdf, slides 14, 25, 28–30; Lecture 7.pdf, slide 4]

### Combined mole balance, first order $-r_A' = kC_A$, $\varepsilon = 0$

$$\int_0^X\frac{dX}{1-X} = \frac{kC_{A0}}{F_{A0}}\int_0^W(1-\alpha W)^{1/2}dW \;\Rightarrow\; \ln\frac{1}{1-X} = \frac{kC_{A0}}{F_{A0}}\cdot\frac{2}{3\alpha}\left[1 - (1-\alpha W)^{3/2}\right]$$
[2025H Exam solution.pdf, p. 3]

### Volumetric flow with pressure drop

$$\frac{v}{v_0} = (1+\varepsilon X)\frac{P_0}{P}\frac{T}{T_0} = \frac{1+\varepsilon X}{y}\ \ (T = T_0)$$
Even with $\varepsilon = 0$, $v$ rises along the bed as $P$ falls. [Lecture 6.pdf, slides 21, 40–41]

## Worked example

**Lecture 6, Example 1: $A + B \to 2C$ in a PBR, $\delta = 0$, conversion at 100 kg with and without ΔP** [Lecture 6.pdf, slides 26–31]
Given: equimolar A and B; $k = 1.5$ dm⁶/(mol·kg·min); $\alpha = 0.0099$ kg⁻¹; $C_{A0} = 0.2$ mol/dm³; $F_{A0} = 2$ mol/min (Polymath input, slide 31); $W = 100$ kg.

1. **Mole balance**: $\dfrac{dX}{dW} = \dfrac{-r_A'}{F_{A0}}$. [slide 28]
2. **Rate law**: $-r_A' = kC_AC_B$. [slide 28]
3. **Stoichiometry**: $\delta = 2 - 1 - 1 = 0$, so $\varepsilon = 0$; equimolar, so $C_A = C_B = C_{A0}(1-X)y$. [slide 28]
4. **Combine**: $\dfrac{dX}{dW} = \dfrac{kC_{A0}^2}{F_{A0}}(1-X)^2y^2$. [slide 28]
5. **Pressure drop**: $\dfrac{dy}{dW} = -\dfrac{\alpha}{2y}$ (since $\varepsilon = 0$), so $y^2 = 1 - \alpha W$. [slide 29]
6. Substitute: $\dfrac{dX}{(1-X)^2} = \dfrac{kC_{A0}^2}{F_{A0}}(1-\alpha W)\,dW$. [slides 29–30]
7. Integrate from $(0,0)$ to $(W, X)$: $\dfrac{X}{1-X} = \dfrac{kC_{A0}^2}{F_{A0}}\left(W - \dfrac{\alpha W^2}{2}\right)$. [slide 30]
8. Numbers: $\dfrac{kC_{A0}^2}{F_{A0}} = \dfrac{1.5\cdot 0.04}{2} = 0.03$ kg⁻¹; $W - \alpha W^2/2 = 100 - 49.5 = 50.5$ kg; so $\frac{X}{1-X} = 1.515$.
9. Result: $X = 0.60$ with pressure drop, against $X = 0.75$ without ($\alpha = 0$, $\frac{X}{1-X} = 3$). The pressure at the outlet has fallen to $y = (1 - 0.99)^{1/2} = 0.1$. [slides 30–31]

## Faded example

**H2025 P3: first-order $A \to B$ in a PBR with pressure drop, catalyst mass for $X = 0.40$** [2025H Exam.pdf, p. 2; 2025H Exam solution.pdf, p. 3]
Given: $-r_A = kC_A$; $C_{A0} = 2$ mol/L; $F_{A0} = 1.2$ mol/s; $k = 0.40$ s⁻¹ (used as per kg catalyst); $\alpha = 0.08$ kg⁻¹.

1. The solution assumes $\varepsilon \approx 0$ ("standard exam assumption"), so $y = (1-\alpha W)^{1/2}$.
2. **(try)** Write $C_A$ and the combined design equation.
   → $C_A = C_{A0}(1-X)y$; $\dfrac{dX}{1-X} = \dfrac{kC_{A0}}{F_{A0}}\sqrt{1-\alpha W}\,dW$.
3. **(try)** Evaluate the left side for $X = 0.40$, and the constant $kC_{A0}/F_{A0}$.
   → $\ln\frac{1}{0.6} = 0.511$; $kC_{A0}/F_{A0} = 0.40\cdot 2/1.2 = 0.667$.
4. **(try)** Integrate the right side.
   → $\displaystyle\int_0^W\sqrt{1-\alpha W}\,dW = \frac{2}{3\alpha}\left[1 - (1-\alpha W)^{3/2}\right]$.
5. **(try)** Solve $0.511 = 0.667\cdot\dfrac{2}{3\cdot 0.08}\left[1 - (1 - 0.08W)^{3/2}\right]$ for $W$.
   → $1 - (1-0.08W)^{3/2} = 0.0919$, so $1 - 0.08W = 0.938$ and **$W \approx 0.78$ kg**.
6. Sanity check: without pressure drop, $W = 0.511/0.667 = 0.77$ kg. ΔP should add only a little.
7. The official solution states "$W \approx 1.95$ kg ≈ 2.0 kg". That value does not satisfy its own equation in step 5 (see Exam traps).

## Exam traps

- **Liquid phase: ignore ΔP.** Pressure drop only matters for gases. [Lecture 6.pdf, slide 13]
- **$\alpha W$ must stay below 1**: $y = (1-\alpha W)^{1/2}$ reaches zero at $W = 1/\alpha$. A "solution" near $W = 1/\alpha$ (e.g. 40 kg for $\alpha = 0.05$) means the bed has used up all the pressure, which is usually a sign of the wrong root. [Lecture 6.pdf, slide 29]
- **The analytical form needs $\varepsilon = 0$ and isothermal operation**: otherwise $dy/dW$ contains $(1+\varepsilon X)$ and must be solved together with $dX/dW$. [Lecture 6.pdf, slides 24–25]
- **$v$ rises even when $\varepsilon = 0$**: falling pressure expands the gas, $v/v_0 = 1/y$. [Lecture 6.pdf, slides 40–41]
- **Particle size cuts both ways**: smaller particles mean larger pressure drop [2025H Exam solution.pdf, p. 11, Q10]. Larger particles cut ΔP but increase internal diffusion limitations (see 29-internal-diffusion-thiele-effectiveness). H2024 2(i) asks for this consequence. [2024H Exam.pdf, p. 19]
- **Error in the H2025 P3 solution**: it reports $W \approx 1.95$ kg. Its own equation $0.511 = 0.667\cdot\frac{1}{0.08}\cdot\frac{2}{3}[1-(1-0.08W)^{3/2}]$ gives $W \approx 0.78$ kg, consistent with ≈ 0.77 kg without ΔP. The problem also gives $k$ in s⁻¹ although it is used per kg of catalyst. [2025H Exam solution.pdf, p. 3]
- **Do not model your answers on the H2020 P1 solution**: it computes the volumetric flow at 583 K but $k$ at 823 K (550 °C); writes $2\varepsilon(1-\varepsilon)$ where the lecture formula has $2\varepsilon(1+\varepsilon)$; and in part (b) has a sign error that leads to the root $W = 40$ kg ≈ $2/\alpha$. Use the method from the lecture example instead. [2020H Solution DEC.pdf, pp. 1–3; Lecture 6.pdf, slides 25–30]

## Past exam tasks

- H2020 P1b: catalyst mass for 5 % ethanol conversion in a PBR with $\alpha = 0.05$ kg⁻¹ (gas, $\varepsilon = 2$, approximated as $1 + \varepsilon X \approx 1$ at low conversion). [2020H Exam_EngBokmålNynorsk.pdf, p. 1; 2020H Solution DEC.pdf, p. 3]
- H2024 2(i): possible consequence of changed particle size (pressure drop over the bed up or down). [2024H Exam.pdf, p. 19]
- H2025 P3: catalyst mass for $X = 0.40$, first order, $\alpha = 0.08$ kg⁻¹. [2025H Exam.pdf, p. 2]
- H2025 P6 Q10: what increases pressure drop in a packed bed. [2025H Exam.pdf, p. 5]

## Test yourself

**Q:** For isothermal operation with $\varepsilon = 0$, derive $y(W)$.
**A:** $\frac{dy}{dW} = -\frac{\alpha}{2y}$, so $2y\,dy = -\alpha\,dW$. Integrating with $y(0) = 1$ gives $y^2 = 1 - \alpha W$, i.e. $y = (1-\alpha W)^{1/2}$. [Lecture 6.pdf, slide 29]

**Q:** Experiments show that ΔP grows with $u^2$ and does not depend on viscosity. Laminar or turbulent?
**A:** Turbulent: the $1.75G$ term carries $G^2$ overall and has no $\mu$. (Reasoned from the Ergun terms; the slides pose this as a quiz.) [Lecture 6.pdf, slides 16–19]

**Q:** In the Lecture 6 example, what is the outlet pressure ratio at $W = 100$ kg with $\alpha = 0.0099$ kg⁻¹?
**A:** $y = (1 - 0.99)^{1/2} = 0.1$. [Lecture 6.pdf, slide 31]

**Q:** Write $\alpha$ in terms of bed properties.
**A:** $\alpha = \dfrac{2\beta_0}{A_c(1-\phi)\rho_cP_0}$, with $\beta_0$ the Ergun group at inlet conditions. [Lecture 6.pdf, slides 22–23]

**Q:** Why do the X-curves with and without pressure drop coincide near the inlet and separate further down the bed?
**A:** At the inlet $y \approx 1$. As $W$ grows, $y$ falls, so $C_A$ and $-r_A$ fall faster than they would from conversion alone. [Lecture 6.pdf, slides 33–39; Lecture 7.pdf, slide 6]

## Sources

- [Lecture 6.pdf, slides 13–41]
- [Lecture 7.pdf, slides 4–6]
- [Lecture 14.pdf, slides 17–19]
- [2025H Exam.pdf, pp. 2, 5]; [2025H Exam solution.pdf, pp. 3, 11]
- [2020H Exam_EngBokmålNynorsk.pdf, p. 1]; [2020H Solution DEC.pdf, pp. 1–3]
- [2024H Exam.pdf, p. 19]; [2024H Exam solution.pdf, p. 9]
