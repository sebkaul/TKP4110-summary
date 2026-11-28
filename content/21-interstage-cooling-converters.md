---
slug: 21-interstage-cooling-converters
title: Interstage cooling/heating and industrial converters
topic: non-isothermal-design
exam_weight: low
exam_weight_note: "1 of 8 exams (H2024 1e: heat or cool to beat the adiabatic limit); otherwise lecture and Excel material"
builds_on: [20-adiabatic-equilibrium-conversion, 03-levenspiel-reactors-in-series, 19-energy-balance-enthalpy]
used_in: [22-pfr-heat-exchange]
sources: ["Lecture 16 Chapter 11 non-isothemal reactor design.pdf", "Lecture 17 Chapter 11 non-isothermal reactor design.pdf", "Lecture 18 Chapter 8 non-isothemal reactor design.pdf", "Lecture 17 - Equilibrium reaction - polytropic PFR.xlsx", "Lecture 18 - non-isothermal-PFR.xlsx", "2024H Exam.pdf", "2024H Exam solution.pdf"]
---

## Pretest
**Q:** Why are adiabatic reactors for exothermic equilibrium reactions often split into stages with coolers in between?
**A:** To push towards a high equilibrium conversion. Each cooler brings T back down, where $X_e$ is higher. [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 25; Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 12]

**Q:** What is assumed about reaction in the heat exchanger between stages?
**A:** No reaction during cooling, because $k$ is much smaller at the low temperature. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 12]

**Q:** For an endothermic reaction run adiabatically, would you put heaters or coolers between stages?
**A:** Heaters. The temperature drops in each stage, so it is reheated to $T_0$ before the next. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 13]

## Mental model
A single adiabatic bed with an exothermic equilibrium reaction runs up its energy-balance line until it hits the falling $X_e(T)$ curve, and then it is stuck. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slides 10, 12] Interstage cooling resets the temperature without changing conversion. On the X–T diagram that is a horizontal jump to the left back to $T_0$. From there the next bed climbs a new, parallel adiabatic line from a higher starting conversion, towards the higher $X_e$ at lower temperature. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 12] The result is a staircase that hugs the equilibrium curve, and each extra stage adds conversion. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 13; Lecture 17 - Equilibrium reaction - polytropic PFR.xlsx] Endothermic reactions are the mirror image: each bed cools itself and stalls, so you reheat between beds. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 13] Industry implements the same idea as cold-feed quench converters (e.g. ammonia) or steam-raising converters (e.g. methanol), where the heat removed is used to make steam. [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slides 26–27; Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slides 14, 16]

## Concepts and definitions
- **Interstage cooling (exothermic)**: adiabatic reactors in series with heat exchangers ($Q_1$, $Q_2$) between them; feed of each stage at $T_0$, conversions $X_1 < X_2 < X_3$. [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 25; Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 12]
- **Assumption**: $k_{T_\text{high}} \gg k_{T_\text{low}}$, so no reactions occur during cooling. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 12]
- **Conversion bookkeeping**: X at the end of reactor 1 = X at the start of reactor 2; only T is reset by the heat exchanger. [Lecture 17 - Equilibrium reaction - polytropic PFR.xlsx, sheet "PFR's_adiabatic_inter-cool"]
- **Interstage heating (endothermic)**: same layout, with heat added between stages; $T_{in} = 1035$ K for each reactor in the acetone example. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 13]
- **Quench-type converter**: the ammonia synthesis example (ARC converter), referenced to Moulijn, Makkee & van Diepen, *Chemical Process Technology*, ch. 6. [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 26; Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 14]
- **Steam-raising converter**: Lurgi SRC for methanol synthesis (Tjeldbergodden methanol plant). [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 27; Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 16; Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 4]
- **Heat or cool to beat the adiabatic limit**: for an endothermic reaction, $T < T_0$ in the adiabatic reactor; heating ($T_a > T$) steepens and shifts the $X_{EB}$ line so that higher conversion is reached. [2024H Exam solution.pdf, pp. 3–4]

## Visuals
- **Three-stage adiabatic reactor with interstage cooling** · process diagram [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 25; Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slides 12–13]
  - Three reactor boxes R1, R2, R3 in series. Between them, heat-exchanger symbols with heat $Q_1$, $Q_2$ removed (arrows out).
  - Stream labels: $F_{A0}$, $T_0$, $X = 0$ → R1 → $F_{A1}$, $X_1$ → cooler → $T_0$, $X_1$ → R2 → $F_{A2}$, $X_2$ → cooler → $T_0$ → R3 → $F_{A3}$, $X_3$.
- **Staircase on the X–T diagram** · curve sketch [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 12]
  - x-axis: $T$. y-axis: $X$, 0–1. Falling $X_e(T)$ curve (exothermic).
  - Three parallel adiabatic segments, each starting at $T_0$ and rising to the right until near $X_e$, at $X_1$, $X_2$, $X_3$. Horizontal arrows back to $T_0$ between them, labelled "interstage cooling (heat exchange) between catalytic reactors".
  - Equation label: $X = \dfrac{\sum\theta_iC_{P,i}(T - T_0)}{-\Delta H_{RX}}$, $\Delta H^0_{rx} < 0$.
- **Excel profile, interstage cooling** · plot, dual axis [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 13; Lecture 17 - Equilibrium reaction - polytropic PFR.xlsx]
  - x-axis: volume (vol/vol_total), 0–1. Left y-axis: conversion, 0–1. Right y-axis: temperature, 420–480 K.
  - X rises in three segments: 0 → 0.469 → 0.643 → 0.729. $X_{eq}$ (dashed) dips in each stage as T rises, then jumps back up. T is a sawtooth: 435 → 458 K, back to 435 → 444 K, back to 435 → 439 K.
  - Vertical markers "$Q_1$ interstage cooling", "$Q_2$ interstage cooling".
- **Excel profile, interstage heating (endothermic acetone cracking)** · plot, dual axis [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 13; Lecture 18 - non-isothermal-PFR.xlsx]
  - x-axis: volume (L), 0–5. Left y-axis: conversion, 0–0.6. Right y-axis: temperature, 920–1040 K.
  - X rises in three segments to 0.204, 0.386, 0.548. T is an inverted sawtooth: 1035 → 926 K, reheated to 1035 → 936 K, reheated to 1035 → 947 K.
  - Caption: "$T_{in}$ = 1035 K for each reactor, $V_\text{total}$ = 5 L; compare with the single adiabatic PFR (X = 25.2 %)".
- **Industrial converters** · picture reference [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slides 26–27; Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slides 14, 16]
  > GAP: the converter drawings (ARC quench converter, Lurgi SRC) are third-party figures from a textbook and a plant; describe them in words only.
- **Interactive plot**: reversible exothermic $A \rightleftharpoons B$ in adiabatic PFR stages, from the Lecture 17 Excel model. Parameters: $k_1 = 5\cdot10^6e^{-50\,000/RT}$ s⁻¹, $k_2 = 10^{12}e^{-100\,000/RT}$ s⁻¹, $C_{A0} = 1000$ mol/m³, $F_{A0} = 500$ mol/s, $c_p = 1000$ J/(mol·K), $\Delta_RH = -50$ kJ/mol (so $T = T_\text{in} + 50\,\Delta X$), total volume 0.15 m³ split equally. Model: $dX/dV = (k_1(1-X) - k_2X)C_{A0}/F_{A0}$. Sliders: number of stages 1–5 (default 3) and $T_\text{in}$ for every stage, 400–470 K (default 435 K). Plot X, $X_{eq}(T)$ and T vs volume, and print the final X. Checkpoints: 1 stage gives X = 0.655 ($T_\text{out}$ = 468 K); 3 stages give X = 0.729. [Lecture 17 - Equilibrium reaction - polytropic PFR.xlsx]

## Equations

### Adiabatic segment of stage $j$ ($\Delta\hat C_p = 0$)
$$T = T_0 + \frac{-\Delta H^0_{rx}(X - X_{j-1})}{\sum_i\Theta_i\tilde C_{p,i}}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $X_{j-1}$ | conversion entering stage $j$ (= exit of stage $j-1$) | – |
| $T_0$ | inlet temperature of every stage | K |
Each stage follows its own line, parallel to the first. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 12]

### Heat removed (or added) between stages
$$\dot Q_j = F_{A0}\sum_i\Theta_i\tilde C_{p,i}(T_{\text{out},j} - T_0)$$
The sensible heat needed to bring the stream back to $T_0$ (no reaction in the exchanger). This follows from the steady-state energy balance with $X$ constant [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slide 11]; the slides do not print it explicitly.

### PFR energy balance used in the Excel models (adiabatic)
$$\frac{dT}{dV} = \frac{(-r_A)\left(-[\Delta H^0_{rx}(T_R) + \Delta\hat C_p(T - T_R)]\right)}{F_{A0}\left(\sum_i\Theta_i\tilde C_{p,i} + \Delta\hat C_pX\right)}$$
Solved together with $dX/dV = -r_A/F_{A0}$ (Euler, explicit). [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 9; Lecture 18 - non-isothermal-PFR.xlsx]

## Worked example
**Lecture 17 Excel: one adiabatic PFR vs three stages with interstage cooling** [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 13; Lecture 17 - Equilibrium reaction - polytropic PFR.xlsx]
Given: $A \rightleftharpoons B$ with the kinetic and thermal data above, $T_\text{in} = 435$ K, total volume 0.15 m³.
1. **Reference, isothermal at 435 K**: X = 0.695 at the outlet; $X_{eq}(435\text{ K}) = 0.835$. (Sheet "PFR_isotherm")
2. **Single adiabatic PFR**: $T = 435 + 50X$, so T climbs as X rises. At the outlet X = 0.655, T = 467.8 K, and $X_{eq}(467.8\text{ K}) = 0.657$: the reactor is pinned at equilibrium. (Sheet "PFR_adiabatic")
3. **Three equal adiabatic stages, each fed at 435 K**. Stage 1: X 0 → 0.469, T 435 → 435 + 50·0.469 = 458.4 K.
4. Cool to 435 K at constant X. Stage 2: X 0.469 → 0.643, T 435 → 435 + 50·(0.643 − 0.469) = 443.7 K.
5. Cool to 435 K. Stage 3: X 0.643 → 0.729, T 435 → 439.3 K.
6. Interstage duties: $\dot Q_1 = 500\cdot 1000\cdot(458.4 - 435) \approx 11.7$ MW; $\dot Q_2 = 500\cdot 1000\cdot(443.7 - 435) \approx 4.3$ MW (computed here).
7. Result: same total volume, 0.729 vs 0.655 conversion. Staging also beats the isothermal reactor at 435 K (0.695), because the early stages run hotter and faster while later stages stay near the high $X_{eq}$.

## Faded example
**Lecture 18: endothermic acetone cracking $CH_3COCH_3 \to CH_2CO + CH_4$, three adiabatic stages with interstage heating** [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slides 6–7, 10, 13; Lecture 18 - non-isothermal-PFR.xlsx]
Given: $\Delta H_{rx}(298\text{ K}) = +80.77$ kJ/mol; $C_{PA} = 163$, $C_{PB} = 83$, $C_{PC} = 71$ J/(mol·K); pure acetone at $T_0 = 1035$ K; $\ln k = 34.34 - 34\,222/T$; 5 L per tube.
1. **(try)** $\Delta\hat C_p$?
   → $83 + 71 - 163 = -9$ J/(mol·K). [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 7]
2. **(try)** Single adiabatic tube, 5 L: why is conversion low?
   → T falls as X rises (endothermic), so k drops sharply and the reaction stalls at X = 25.2 %. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 10]
3. **(try)** Estimate the outlet T of stage 1 (X = 0.204), neglecting $\Delta\hat C_p$.
   → $T \approx 1035 - 80\,770\cdot 0.204/163 \approx 934$ K. The Excel sheet, which includes $\Delta\hat C_p$, gives 926 K. (Estimate computed here. The ~8 K gap is not explained in the files, and a $\Delta\hat C_p < 0$ correction would be expected to *reduce* the drop.)
4. Reheat to 1035 K. Stage 2: X 0.204 → 0.386 (T → 936 K). Reheat. Stage 3: X → 0.548 (T → 947 K).
5. **(try)** Compare with continuous heating ($T_a$ = 1050 K constant).
   → 94.2 % (co-current 86.3 %, counter-current 88.8 %). Continuous heat exchange beats three interstage heaters. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slides 11–12]

## Exam traps
- **No reaction in the exchanger**: the jump on the X–T diagram is horizontal (X constant). Only T changes. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 12]
- **Each stage's line starts at its inlet X, not at 0**: $X_{EB}$ for stage $j$ is measured from $X_{j-1}$. All lines have the same slope. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 12]
- **Cool for exothermic, heat for endothermic**: H2024 1e asks which. The endothermic CSTR runs below $T_0$, so heating raises both the rate and $X_e$. [2024H Exam.pdf, p. 8; 2024H Exam solution.pdf, pp. 3–4]
- **Diminishing returns**: each extra stage adds less conversion (+0.47, +0.17, +0.09 in the example), because $X_e$ at $T_0$ is the ceiling. [Lecture 17 - Equilibrium reaction - polytropic PFR.xlsx]
- **Per-tube vs total flow in the acetone example**: Lecture 18 gives $F_{A0}$ = 38 mol/s for 1000 tubes (5 m³), and 0.0376 mol/s per 5 dm³ tube. The Excel sheet labels $F_{A0}$ = 38 mol/s with volumes in litres. Keep $F_{A0}$ and $V$ on the same basis. [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slide 7; Lecture 18 - non-isothermal-PFR.xlsx]

## Past exam tasks
- H2024 1e: to reduce the CSTR volume for the endothermic $A + B \rightleftharpoons 2C$, should you cool or heat, and to what temperature? (Heat; the $X_{EB}$ line gets steeper and shifts, so higher conversion is possible.) [2024H Exam.pdf, p. 8; 2024H Exam solution.pdf, pp. 3–4]
- No exam asks for a numerical multi-stage interstage design.

## Test yourself
**Q:** In the Lecture 17 example, why does a single adiabatic PFR end at X ≈ 0.655 although $X_{eq}$ at 435 K is 0.835?
**A:** The temperature rises to about 468 K along the reactor, where $X_{eq}$ ≈ 0.657. The reactor reaches equilibrium at its own outlet temperature. [Lecture 17 - Equilibrium reaction - polytropic PFR.xlsx]

**Q:** Draw (in words) the X–T path of a two-stage exothermic converter with interstage cooling.
**A:** From $(T_0, 0)$ a straight line up and to the right to near $X_e$; a horizontal line left back to $T_0$; a second parallel line up and to the right from $(T_0, X_1)$ to near $X_e$. [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slide 12]

**Q:** How much heat must be removed after stage 1 in the worked example?
**A:** $\dot Q_1 = F_{A0}c_p(T_{\text{out},1} - T_0) = 500\cdot 1000\cdot 23.4 \approx 11.7$ MW (computed from the Excel data).

**Q:** What two industrial converter types are shown for doing this in practice?
**A:** Quench-type converters (ammonia synthesis) and steam-raising converters (Lurgi SRC, methanol). [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slides 26–27]

## Sources
- [Lecture 16 Chapter 11 non-isothemal reactor design.pdf, slides 11, 25–27]
- [Lecture 17 Chapter 11 non-isothermal reactor design.pdf, slides 10–16]
- [Lecture 18 Chapter 8 non-isothemal reactor design.pdf, slides 4, 6–13]
- [Lecture 17 - Equilibrium reaction - polytropic PFR.xlsx, sheets PFR_isotherm, PFR_adiabatic, PFR's_adiabatic_inter-cool]
- [Lecture 18 - non-isothermal-PFR.xlsx, sheets PFR_adiabatic, PFR_adiabatic_inter_heating]
- [2024H Exam.pdf, p. 8]; [2024H Exam solution.pdf, pp. 3–4]
