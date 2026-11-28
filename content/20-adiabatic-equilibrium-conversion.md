---
slug: 20-adiabatic-equilibrium-conversion
title: Equilibrium conversion vs temperature and adiabatic equilibrium conversion
topic: non-isothermal-design
exam_weight: medium
exam_weight_note: "4 of 8 exams (H2017 P3, H2022 P2a–b, H2024 P1a–d, H2025 P4); MC H2025 Q12"
builds_on: [19-energy-balance-enthalpy, 05-stoichiometry-tables, 04-rate-laws-arrhenius]
used_in: [21-interstage-cooling-converters, 23-cstr-energy-balance, 22-pfr-heat-exchange]
sources: ["Lecture 16 Chapter 11 non-isothemal reactor design.pdf", "Lecture 17 Chapter 11 non-isothermal reactor design.pdf", "Lecture 16 - Equilibrium reaction - Isothermal and adiabatic PFR.xlsx", "2017H Solution DEC.pdf", "2022H Exam.pdf", "2022H Exam solution.pdf", "2024H Exam.pdf", "2024H Exam solution.pdf", "2025H Exam.pdf", "2025H Exam solution.pdf"]
---

## Pretest
**Q:** For an exothermic reaction, does the equilibrium conversion rise or fall with temperature?
**A:** It falls. $K$ decreases with $T$ when $\Delta H_R < 0$ (van't Hoff). [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 9; 2025H Exam solution.pdf, p. 6]

**Q:** For an endothermic reaction, what does raising the temperature do to the equilibrium conversion?
**A:** It increases it. [2025H Exam solution.pdf, p. 11, Q12]

**Q:** The adiabatic equilibrium conversion is found from which two equations?
**A:** The energy balance ($X_{EB}$ vs $T$) and the equilibrium relation from the mole balance ($X_e$ vs $T$). Two equations, two unknowns; look for the intercept. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slides 10–11]

## Mental model
Temperature pulls in two directions. Kinetics: higher $T$ means larger $k$, so equilibrium is approached faster. Thermodynamics: for an exothermic reaction, higher $T$ lowers $K$ and therefore the maximum conversion $X_e$. [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slides 15–18] In an isothermal reactor you pick that compromise directly: cold reactors are slow, hot ones stop early. [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slides 20–22] In an adiabatic reactor you cannot pick it. Every bit of conversion changes the temperature along the straight energy-balance line. An exothermic reaction heats itself up until its rising $T$ meets the falling equilibrium curve. [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slides 23–24] That crossing point is the adiabatic equilibrium temperature and conversion, the best one adiabatic reactor can do from a given feed temperature. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slides 10–11] To get past it, cool between stages (page 21) or exchange heat along the reactor (page 22). [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 12]

## Concepts and definitions
- **Kinetics vs thermodynamics**: kinetics, $k = f(T)$; thermodynamics, $K_c = f(T)$. [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 15]
- **Equilibrium conversion, $A \rightleftharpoons B$** (first order, $c_{B,0} = 0$, constant V): $X_{eq} = \dfrac{K}{1 + K}$ with $K = k_1/k_2$. [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 16]
- **Van't Hoff (integrated)**: $\ln K(T) = \ln K(T_0) - \dfrac{\Delta_RH}{R}\left(\dfrac{1}{T} - \dfrac{1}{T_0}\right)$. [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 17; Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 7]
- **Exothermic case**: $K_C$ and $X_e$ fall with $T$. **Endothermic case**: $K_C$ and $X_e$ rise with $T$ (towards ~1). [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 9]
- **Gas phase, $\delta = 0$**: for $A \rightleftharpoons B$ the equilibrium expression is the same for CSTR, PFR and PBR, but how $X_{eq}$ is calculated depends on the rate expression. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 8]
- **Adiabatic equilibrium temperature $T_\text{adia}$ and conversion $X_\text{adia}$**: the intercept of the $X_{EB}$ line and the $X_e(T)$ curve. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slides 10–11]
- **Endothermic adiabatic case**: the temperature *drops*. This is not common in practice, but the principle is the same. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 11]
- **Why the adiabatic temperature matters**: safety, i.e. the highest possible temperature rise for an exothermic reaction (the worst case). [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 4]
- **Isothermal PFR**: use the standard design equation with $k = k(T)$. At low $T$ the reaction is too slow to reach $X_{eq}$ in the reactor; at high $T$ it reaches $X_{eq}$ quickly but $X_{eq}$ is low. [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slides 19–22]
- **Adiabatic PFR (exothermic)**: $T$ rises along the reactor and $X_{eq}$ falls, so conversion stops where they meet, below the isothermal $X_{eq}$ at the feed temperature. [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slides 23–24]

## Visuals
- **Equilibrium conversion and K vs temperature (exothermic $A \rightleftharpoons B$)** · plot, dual axis [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 17]
  - x-axis: $T$ (K), 200–900. Left y-axis: $X_{eq}$ (–), 0–1: an S-shaped curve falling from ≈ 1 at low T to ≈ 0 above ≈ 700 K. Right y-axis: $K_{eq}$, log scale 10⁻⁶–10⁸, a falling line.
  - Slide parameters: $K_{273.15} = 2\cdot10^4$, $\Delta_RH = -50$ kJ/mol, $R = 8.314$ J/(mol·K).
- **Kinetics vs thermodynamics** · plot, two panels [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 18]
  - Left: $X_{eq}$ vs $T$ as above. Right: $k_1$ (forward) and $k_2$ (backward) vs $T$ on a log scale, both rising, $k_2$ more steeply.
  - Parameters: $A_1 = 5\cdot10^6$ s⁻¹, $E_{A,1} = 50$ kJ/mol; $A_2 = 10^{12}$ s⁻¹, $E_{A,2} = 100$ kJ/mol.
- **Isothermal PFR at two temperatures** · plot [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slides 20–22; Lecture 16 - Equilibrium reaction - Isothermal and adiabatic PFR.xlsx]
  - x-axis: $L/L_0$ (–), 0–1. y-axis: $X$ (–), 0–1.
  - At 375 K: X rises slowly and is still far from its high $X_{eq}$ (dashed) at the outlet. At 450 K: X rises fast and flattens at a lower $X_{eq}$ (dashed).
  - Inset: $X_{eq}$ vs $T$ with markers at 375 and 450 K.
  - $c_{A,0} = 1000$ mol/m³ plus the kinetic parameters above.
- **Adiabatic vs isothermal PFR (exothermic)** · plot, two panels [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slides 23–24]
  - Left: $T$ (K, 420–480) vs $L/L_0$. Isothermal: flat; adiabatic: rising.
  - Right: $X$ vs $L/L_0$. The isothermal X approaches the high $X_{eq}$. The adiabatic X levels off earlier at its own (lower, moving) $X_{eq}$.
  - Parameters: $\Delta_RH = -50$ kJ/mol, $\rho = 1000$ kg/m³, $c_p = 1000$ J/(kg·K).
- **Adiabatic equilibrium: intercept of $X_{EB}$ and $X_e$** · plot, two panels [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slides 10–11]
  - Exothermic panel: $X_e(T)$ falling; $X_{EB}$ straight line rising from $(T_0, 0)$; intercept marked $(T_\text{adia}, X_\text{adia})$, with $T_\text{adia} > T_0$.
  - Endothermic panel: $X_e(T)$ rising; $X_{EB}$ line rising to the *left* of $T_0$; intercept at $T_\text{adia} < T_0$.
- **Interactive plot**: H2022 P2 system, $A + B \rightleftharpoons 2C$, equimolar gas feed. $X_e$ from $\dfrac{4X^2}{(1-X)^2} = K(T)$ with $K(T) = 25\,000\,\exp\!\left[\frac{20\,000}{8.314}\left(\frac{1}{T} - \frac{1}{298}\right)\right]$, and the energy-balance line $T = T_0 + 500X$ (from $-\Delta H = 20$ kJ/mol, $C_{pA} + C_{pB} = 40$ J/(mol·K)). Slider: $T_0$ from 300 to 500 K (default 350 K). Show the intercept: at 350 K, $X \approx 0.87$ and $T \approx 783$ K. Second slider: $\sum\Theta_iC_{p,i}$ from 20 to 200 J/(mol·K). [2022H Exam.pdf, p. 4; 2022H Exam solution.pdf, p. 4]

## Equations

### Equilibrium conversion, $A \rightleftharpoons B$ (liquid or $\delta = 0$)
$$X_{eq} = \frac{K}{1 + K},\qquad K = \frac{k_1}{k_2} = \frac{c_{B,eq}}{c_{A,eq}}$$
[Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 16; Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slides 6–8]

### Van't Hoff
$$K(T) = K(T_\text{Ref})\exp\!\left[\frac{\Delta H_{Rx}}{R}\left(\frac{1}{T_\text{Ref}} - \frac{1}{T}\right)\right]$$
| Symbol | Meaning | Unit |
|---|---|---|
| $K(T_\text{Ref})$ | equilibrium constant at the reference temperature | – (or concentration units) |
| $\Delta H_{Rx}$ | reaction enthalpy (assumed constant, $\Delta C_p = 0$) | J/mol |
[Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slides 3, 17; Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 7]

### Energy balance (adiabatic, $\Delta\hat C_p = 0$)
$$X_{EB} = \frac{\sum_{i}\Theta_i\tilde C_{p,i}(T - T_0)}{-\Delta H^0_{rx}(T_R)}\qquad\Leftrightarrow\qquad T = T_0 + \frac{-\Delta H^0_{rx}X}{\sum\Theta_i\tilde C_{p,i}}$$
[Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slides 3, 10]

### Adiabatic equilibrium
$$X_{EB}(T_\text{adia}) = X_e(T_\text{adia}) = X_\text{adia}$$
Solve graphically or by iteration. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slides 10–11; 2022H Exam solution.pdf, p. 4]

### Equilibrium conversions for the exam reactions
$$A + B \rightleftharpoons 2C\ (\text{equimolar}):\ K_C = \frac{4X^2}{(1-X)^2},\quad X_{MB} = \frac{-K_C + 2\sqrt{K_C}}{4 - K_C}\qquad 2A \rightleftharpoons B + C:\ X_{eq} = \frac{2\sqrt{K_c}}{1 + 2\sqrt{K_c}}$$
[2022H Exam solution.pdf, p. 4; 2024H Exam solution.pdf, p. 2; 2025H Exam solution.pdf, pp. 5–6]

## Worked example
**H2022 P2a–b: adiabatic equilibrium conversion and adiabatic CSTR for $A + B \rightleftharpoons 2C$ (gas)** [2022H Exam.pdf, p. 4; 2022H Exam solution.pdf, p. 4]
Given: equimolar A and B, 5.7 bar, 77 °C (350 K), $F_{A0} = 200$ mol/s. Enthalpies and $C_p$ at 25 °C: $H_A^0 = -40$, $H_B^0 = -30$, $H_C^0 = -45$ kJ/mol; $C_{pA} = 25$, $C_{pB} = 15$, $C_{pC} = 20$ J/(mol·K); $K_C = 25\,000$. $k = 0.035$ dm³/(mol·min) at 273 K, $E = 70$ kJ/mol.
1. Stoichiometry: $\delta = 2 - 1 - 1 = 0$, so $\varepsilon = 0$. Then $C_A = C_{A0}(1-X)\frac{T_0}{T}$, $C_B = C_A$, $C_C = 2C_{A0}X\frac{T_0}{T}$, and the $T_0/T$ factors cancel in $K_C = \dfrac{4X^2}{(1-X)^2}$.
2. $\Delta C_p = 2\cdot 20 - 25 - 15 = 0$, so $\Delta H$ is constant: $\Delta H_R = 2(-45) + 40 + 30 = -20$ kJ/mol (exothermic).
3. Van't Hoff: $K_C(T) = 25\,000\,\exp\!\left[\frac{-20\,000}{8.314}\left(\frac{1}{298} - \frac{1}{T}\right)\right]$.
4. Energy balance: $-X\Delta H_RF_{A0} = F_{A0}(C_{pA} + C_{pB})(T - T_0)$, so $T = 500X + 350$ K.
5. Solve $\dfrac{4X^2}{(1-X)^2} = K_C(500X + 350)$ by iteration (4–5 trials): **$X_e \approx 0.87$**, $T \approx 783$ K.
6. **(b) Adiabatic CSTR at $X = 0.7$**: $T = 500\cdot 0.7 + 350 = 700$ K; $K_C(700) = 242.4$; $k(700)$ from Arrhenius.
7. Feed flow: $\varphi_0 = 2F_{A0}\cdot 22.4\cdot\frac{350}{273}\cdot\frac{1}{5.7}$. Concentrations: $C_A = C_B = 0.015$, $C_C = 0.070$ mol/dm³. This gives $-r_A = 1054.8$ mol/(dm³·min), so $V = \dfrac{200\cdot 60\cdot 0.7}{1054.8} = 8.0$ dm³.

## Faded example
**H2024 P1a–d: endothermic $A + B \rightleftharpoons 2C$ (liquid CSTR)** [2024H Exam.pdf, pp. 1–8; 2024H Exam solution.pdf, pp. 2–3]
Given: equimolar, $C_{A0} = 1$ mol/L, $\upsilon_0 = 2$ L/s, $K_C(298\text{ K}) = 10^{-2}$, $\Delta H_{Rx} = +100$ kJ/mol, $c_{P,A} = 80$, $c_{P,B} = 60$ J/(mol·K), $T_0 = 150$ °C.
1. **(try)** (a) $X_{MB}(T)$.
   → $K_C(1-X)^2 = 4X^2$, so $X_{MB} = \dfrac{-K_C(T) + 2\sqrt{K_C(T)}}{4 - K_C(T)}$ with $K_C(T) = 0.01\,\exp\!\left[\frac{100\,000}{8.314}\left(\frac{1}{298} - \frac{1}{T}\right)\right]$.
2. **(try)** (b) Which shape represents $X_{MB}$?
   → A curve *rising* with $T$ (endothermic).
3. **(try)** (c) $X_{EB}$ with $\Delta\hat C_p = 0$.
   → $X_{EB} = \dfrac{140(T - 423)}{-100\,000} = 0.0014\,\text{K}^{-1}(423 - T)$: a line through (423 K, 0) and (273 K, 0.21).
4. **(try)** Where do the two cross?
   → The solution reads ≈ (320.5 K, 0.14) from the figure, i.e. an adiabatic temperature change of about −103 °C and a maximum conversion of about 14 %. Solving the equations gives (317.5 K, 0.148).
5. **(d) Half of that conversion in a CSTR**: $X = 0.5\cdot 0.1435 = 0.0727$, so $T = 423 - 714.3X = 371$ K. Then $V = F_{A0}X/(-r_A)$ at 371 K.

## Exam traps
- **Reaction enthalpy per mole of A in the energy balance**: for $2A \rightleftharpoons B + C$, $\Delta H_R = -40$ kJ per reaction as written, i.e. −20 kJ per mol A. The H2025 solution inserts −40 kJ/mol with $X_A$ and $\sum\Theta_iC_{p,i} = C_{pA} = 60$, giving 503 K and $V = 0.02$ L. With the course definition ($\Delta H_{rx}$ per mol A [Lecture 15 Chapter 11 non-isothemal reactor design.pdf, slide 22]), $T = 303 + 20\,000\cdot 0.3/60 = 403$ K, and $V \approx 0.69$ L. (Recomputed here; van't Hoff still uses −40 kJ/mol because $K_c$ is defined for the reaction as written.) [2025H Exam solution.pdf, pp. 6–8]
- **Lecture 17 example plot**: for pure A at 300 K, $\Delta H = -20$ kcal/mol, $C_p = 50$ cal/(mol·K), $K_e(298) = 10^5$. The slide's formula $X_{EB} = \frac{50}{20\cdot10^3}(T - 300)$ (slope 0.0025 K⁻¹) is right, but the plotted line has slope ≈ 0.0005 K⁻¹, and the slide concludes "X ≈ 10 %, T = 502 K". With the stated formulas the intercept is $T \approx 460$ K, $X \approx 0.40$ (computed here). The same slide also labels the −20 kcal/mol enthalpy as "kJ/mol". [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slides 5–7]
- **Graph reading vs solving**: exam solutions often read the intercept off a plot (H2024: 320.5 K, 0.1435; H2017: X = 0.64, T = 730 K). Iterating gives slightly different numbers, and both should be accepted. [2024H Exam solution.pdf, p. 3; 2017H Solution DEC.pdf, p. 5]
- **Use the right reference temperature in van't Hoff**: H2022 gives $K_C$ at 25 °C; the solution's $K_C(700\text{ K}) = 242.4$ only follows with $T_\text{Ref} = 298$ K (273 K gives 116). [2022H Exam.pdf, p. 4; 2022H Exam solution.pdf, p. 4]
- **Endothermic adiabatic reactors cool down**: the intercept lies *below* $T_0$, so conversion is limited by both slow kinetics and a low $X_e$. Heating helps (H2024 1e). [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 11; 2024H Exam.pdf, p. 8]
- **$X_e$ is the upper limit, not the design point**: a real reactor needs $X < X_e$. H2024 uses 50 %, H2016 80 %, of the equilibrium value. [2024H Exam solution.pdf, p. 3; 2016H Løsning.pdf, p. 1]

## Past exam tasks
- H2017 P3: adiabatic equilibrium conversion (energy balance $T = 666X + 303$, graphical answer X = 0.64, T = 730 K), then an adiabatic CSTR at X = 0.5 (T = 636 K, V = 0.12 dm³). [2017H Exam  DEC.pdf, p. 5; 2017H Solution DEC.pdf, p. 5]
- H2022 P2a–b: adiabatic equilibrium conversion of a gas-phase $A + B \rightleftharpoons 2C$, then an adiabatic CSTR at X = 0.7 (worked example). [2022H Exam.pdf, p. 4; 2022H Exam solution.pdf, p. 4]
- H2024 P1a–d: $X_{MB}(T)$, identify its plot, adiabatic $\Delta T$ from $X_{EB}$, CSTR volume at 50 % of the adiabatic equilibrium conversion. [2024H Exam.pdf, pp. 1–8; 2024H Exam solution.pdf, pp. 2–3]
- H2025 P4: $X_{eq}(K_c)$ for $2A \rightleftharpoons B + C$, $\Delta H_R$ and its sign, how $X_{eq}$ depends on $T$, sketch, adiabatic CSTR at X = 0.3. [2025H Exam.pdf, p. 2; 2025H Exam solution.pdf, pp. 5–8]
- H2025 P6 Q12: for an endothermic reaction, raising $T$ increases the equilibrium conversion. [2025H Exam.pdf, p. 5]

## Test yourself
**Q:** H2025 P4.1: derive $X_{eq}(K_c)$ for the liquid reaction $2A \rightleftharpoons B + C$.
**A:** $c_A = c_{A0}(1-X)$ and $c_B = c_C = c_{A0}X/2$, so $K_c = \frac{X^2}{4(1-X)^2}$. Taking the square root gives $X_{eq} = \dfrac{2\sqrt{K_c}}{1 + 2\sqrt{K_c}}$. [2025H Exam solution.pdf, pp. 5–6]

**Q:** H2025 P4.2: compute $\Delta H_R$ for $2A \to B + C$ with $H_{f,A} = -20$ and $H_{f,B} = H_{f,C} = -40$ kJ/mol. Exo or endo?
**A:** $\Delta H_R = (-40 - 40) - 2(-20) = -40$ kJ per reaction as written (−20 kJ per mol A). Exothermic. [2025H Exam solution.pdf, p. 6]

**Q:** Why does an adiabatic exothermic PFR reach a lower final conversion than an isothermal PFR at the feed temperature?
**A:** Its temperature rises along the reactor, which lowers $X_{eq}$. The reaction stops where the rising T meets the falling equilibrium curve. [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slides 23–24]

**Q:** In the isothermal PFR comparison, why does 375 K give a low outlet conversion despite a high $X_{eq}$?
**A:** Kinetics: $k$ is small at 375 K, so the reactor is too short to approach equilibrium. [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slides 20–22]

**Q:** Lecture 17: what is the main safety reason to know the adiabatic temperature?
**A:** It is the worst case: the highest possible temperature rise for an exothermic reaction if cooling fails. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 4]

## Sources
- [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slides 3, 15–24]
- [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slides 3–11]
- [Lecture 16 - Equilibrium reaction - Isothermal and adiabatic PFR.xlsx]
- [Lecture 15 Chapter 11 non-isothemal reactor design.pdf, slide 22]
- [2016H Løsning.pdf, p. 1]
- [2017H Exam  DEC.pdf, p. 5]; [2017H Solution DEC.pdf, p. 5]
- [2022H Exam.pdf, p. 4]; [2022H Exam solution.pdf, p. 4]
- [2024H Exam.pdf, pp. 1–8]; [2024H Exam solution.pdf, pp. 2–3]
- [2025H Exam.pdf, pp. 2, 5]; [2025H Exam solution.pdf, pp. 5–8, 11]
