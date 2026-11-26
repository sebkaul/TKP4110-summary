---
slug: 18-site-counting-tof-differential-reactor
title: Active-site counting, turnover frequency and catalytic PBR design
topic: heterogeneous-catalysis
exam_weight: low
exam_weight_note: "0 of 8 exams; covered by Exercises 6, 7 and 13 and the Lecture 13 toluene example"
builds_on:
  [
    10-lab-reactors-data-analysis,
    15-catalysis-basics-adsorption,
    16-lhhw-rate-determining-step,
  ]
used_in:
  [26-external-diffusion-film, 29-internal-diffusion-thiele-effectiveness]
sources:
  [
    "Lecture 11.pdf",
    "Lecture 13.pdf",
    "Lecture 14.pdf",
    "Lecture 2.pdf",
    "TKP4110 Exercise 6 2026.pdf",
    "TKP4110 Exercise 7 2026.pdf",
    "TKP4110 Exercise 13 2026.pdf",
  ]
---

## Pretest

**Q:** How is the concentration of active sites on a catalyst typically measured?
**A:** By H₂ or CO chemisorption. [Lecture 13.pdf, slide 16]

**Q:** Define the turnover frequency (TOF).
**A:** The rate per active site: $\text{TOF} = \dfrac{-r_A}{C_T}$, with $-r_A$ in mmol/(g$_\text{cat}$·h) and $C_T$ in mmol/g$_\text{cat}$, converted to s⁻¹. [Lecture 13.pdf, slide 22; Lecture 11.pdf, slide 17]

**Q:** H₂ adsorbs dissociatively on Pt. Which plot linearises the Langmuir isotherm?
**A:** $1/C_V$ vs $1/P^{0.5}$, with intercept $1/C_T$ and slope $1/(C_TK^{0.5})$. [Lecture 13.pdf, slide 18]

## Mental model

A catalyst's rate per gram says little about how good each active site is. Two catalysts can differ simply in how much metal is exposed. [Lecture 11.pdf, slide 17] So you count the sites. Expose the catalyst to a gas that sticks only to the active metal (H₂ or CO), measure the uptake at several pressures, and fit a Langmuir isotherm. The saturation uptake is the number of sites, $C_T$. [Lecture 13.pdf, slides 16–18] Dividing the measured rate by $C_T$ gives the TOF, an intrinsic, site-based activity. Conversely, $-r_A = C_T\cdot\text{TOF}$ lets you predict the rate of a catalyst with a different loading. [Lecture 13.pdf, slide 22] With the sites counted and a rate law fitted from differential-reactor data, sizing a real packed bed is just the PBR design equation from page 02 with the LHHW rate inserted. [Lecture 13.pdf, slides 13, 19–21, 26–29]

## Concepts and definitions

- **Scale-up workflow (toluene hydrodealkylation)**: Step 1, characterise the Pt catalyst (site count); Step 2, kinetic study to find the rate expression and parameters; Step 3, catalytic reactor design. [Lecture 13.pdf, slides 13, 15]
- **Chemisorption for site counting**: H₂ or CO chemisorption gives the active-site concentration. From the isotherm you determine (1) the Langmuir isotherm and (2) the Pt surface area or dispersion. [Lecture 13.pdf, slide 16]
- **Associative adsorption**: $H_2 + * \rightleftharpoons H_2^*$, $\theta = \frac{KP}{1 + KP}$; linearise $1/C_V$ vs $1/P$. [Lecture 13.pdf, slide 17]
- **Dissociative adsorption**: $H_2 + 2* \rightleftharpoons 2H^*$, $\theta = \frac{(KP)^{1/2}}{1 + (KP)^{1/2}}$; linearise $1/C_V$ vs $1/P^{1/2}$. [Lecture 13.pdf, slide 18]
- **$C_T$**: total concentration of active sites (mmol/g$_\text{cat}$); in the Lecture 13 example $C_T = 0.135$ mmol/g$_\text{cat}$. [Lecture 13.pdf, slide 18]
- **$C_V$**: here, the adsorbed amount (the y-axis plots $1/C_V$ in g/mmol). [Lecture 13.pdf, slides 17–18]
- **TOF (turnover frequency)**: $\text{TOF} = -r_A/C_T$ (s⁻¹), the rate per active site. [Lecture 13.pdf, slide 22; Lecture 11.pdf, slide 17]
- **Kinetic modelling steps**: (1) select a proper reactor (here a differential fixed bed); (2) perform kinetic experiments; (3) develop an algebraic rate expression; (4) analyse it so the parameters can be found from data; (5) find a mechanism and r.d.s. consistent with the data. [Lecture 13.pdf, slides 19–20]
- **Differential conditions**: low conversion, so the rate is $-r' = F_{A0}X/W = F_P/W$ and concentrations are nearly uniform. [Lecture 7.pdf, slide 10; Lecture 13.pdf, slide 10]

## Visuals

- **H₂ chemisorption isotherm and its linearisations** · plot, three panels [Lecture 13.pdf, slides 16–18]
  - Panel 1: x-axis $P$ (mmHg), 0–250; y-axis H₂ adsorbed (cm³ STP), 0–2.5. Data rising steeply then levelling off (Langmuir shape).
  - Panel 2 (associative): $1/C_V$ (g/mmol), 0–25, vs $1/P$ (mmHg⁻¹), 0–0.12. Straight line.
  - Panel 3 (dissociative): $1/C_V$ vs $1/P^{0.5}$ (mmHg⁻⁰·⁵), 0–0.4. Straight line, "slope = $1/(C_TK^{0.5})$", intercept $1/C_T$, with the result "$C_T$ = 0.135 mmol/g$_\text{cat}$".
- **Toluene kinetics from differential-reactor data** · plot, four small panels [Lecture 13.pdf, slides 21, 23–25]
  - $-r_T$ (mmol/(g$_\text{cat}$·h)) vs $p_M$ (flat at ≈ 71), vs $p_B$ (flat at ≈ 71), vs $p_{H_2}$ (linear: 71.8, 142, 284 at 1, 2, 3 atm), vs $p_T$ (saturating: 47, 71.3, 117, 127, 131, 133 at 0.5, 1, 5, 10, 15, 20 atm).
  - Captions: "$K_Mp_M \ll 1$", "$K_Bp_B \ll 1$", "$K_{H_2}p_{H_2} \ll 1$", "$-r = p_T/(1 + K_Tp_T + \dots)$".
- **Workflow: characterise → kinetics → design** · flowchart [Lecture 13.pdf, slides 13, 19]
  - Three boxes with arrows: "Chemisorption → $C_T$" → "Differential PBR data → rate law $-r_T = \frac{kp_{H_2}p_T}{1 + K_Tp_T}$, TOF" → "PBR design: $W$ for X = 0.8".
- **Interactive plot**: catalyst mass vs conversion for the Lecture 13 toluene PBR, $W = \dfrac{F_{T0}}{kp_{H_2}p_{T0}}\left[K_Tp_{T0}X - \ln(1-X)\right]$ with $F_{T0} = 50$ mol/min = 3·10⁶ mmol/h, $k = 142.9$ mmol/(g·atm²·h), $p_{H_2} = 32$ atm, $p_{T0} = 8$ atm, $K_T = 1$ atm⁻¹. X from 0 to 0.95. Slider: $K_T$ from 0.1 to 5 atm⁻¹. Mark $X = 0.8$ → $W = 656.8$ g. [Lecture 13.pdf, slides 13, 27–29]

## Equations

### Langmuir isotherm for chemisorption (linear forms)

$$\text{Associative: }\frac{1}{C_V} = \frac{1}{C_T}\left(1 + \frac{1}{KP_{H_2}}\right)\qquad \text{Dissociative: }\frac{1}{C_V} = \frac{1}{C_T}\left(1 + \frac{1}{(KP_{H_2})^{1/2}}\right)$$
| Symbol | Meaning | Unit |
|---|---|---|
| $C_V$ | amount adsorbed | mmol/g$_\text{cat}$ |
| $C_T$ | total active sites (monolayer uptake) | mmol/g$_\text{cat}$ |
| $K$ | adsorption equilibrium constant | mmHg⁻¹ |
| $P$ | gas pressure | mmHg |
Intercept $1/C_T$; slope $1/(C_TK)$ or $1/(C_TK^{0.5})$. [Lecture 13.pdf, slides 17–18]

### Turnover frequency

$$\text{TOF} = \frac{-r_A}{C_T},\qquad -r_A = C_T\cdot\text{TOF}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $-r_A$ | rate per catalyst mass | mmol/(g$_\text{cat}$·h) |
| $C_T$ | active-site concentration | mmol/g$_\text{cat}$ |
| TOF | rate per site | s⁻¹ (after dividing by 3600 s/h) |
[Lecture 13.pdf, slide 22]

### Toluene hydrodealkylation rate law (fitted)

$$-r_T = \frac{kp_{H_2}p_T}{1 + K_Tp_T},\qquad k = 142.9\ \frac{\text{mmol}}{g_\text{cat}\,\text{atm}^2\,\text{h}},\quad K_T = 1\ \text{atm}^{-1}$$
[Lecture 13.pdf, slides 26–28]

### Catalytic PBR, toluene ($\varepsilon = 0$, $p_{H_2} \approx$ const)

$$F_{T0}\frac{dX}{dW} = \frac{kp_{H_2}^0p_{T0}(1-X)}{1 + K_Tp_{T0}(1-X)}\;\Rightarrow\; W = \frac{F_{T0}}{kp_{H_2}^0p_{T0}}\left[K_Tp_{T0}X - \ln(1-X)\right]$$
| Symbol | Meaning | Unit |
|---|---|---|
| $F_{T0}$ | toluene feed rate | mmol/h |
| $p_{T0}$, $p_{H_2}^0$ | inlet partial pressures | atm |
| $W$ | catalyst mass | g |
$\delta = 1 + 1 - 1 - 1 = 0$, so $\varepsilon = 0$; isothermal, no ΔP; $p_T = p_{T0}(1-X)$. [Lecture 13.pdf, slides 28–29]

### Differential-reactor rate

$$-r' = \frac{F_{A0}X}{W} = \frac{F_P}{W} = \frac{C_Pv_0}{W}$$
[Lecture 7.pdf, slide 10; Lecture 13.pdf, slide 10]

## Worked example

**Lecture 13: toluene + H₂ → benzene + CH₄ over Pt: sites, TOF and PBR size** [Lecture 13.pdf, slides 13–29]
Design target: feed 20 % toluene / 80 % H₂, toluene 50 mol/min, 640 °C, 40 atm, $X = 0.8$.

1. **Sites**: H₂ chemisorption at 298 K, plotted for dissociative adsorption as $1/C_V$ vs $1/P^{0.5}$. The intercept gives $C_T = 0.135$ mmol/g$_\text{cat}$. [slides 16, 18]
2. **Kinetics** from a differential fixed bed: the rate is unaffected by $p_M$ and $p_B$, linear in $p_{H_2}$, and saturating in $p_T$. So $-r_T = \frac{kp_{H_2}p_T}{1 + K_Tp_T}$. [slides 21, 23–26]
3. **Parameters**: $\frac{1}{-r_T} = \frac{K_T}{kp_{H_2}} + \frac{1}{kp_{H_2}}\frac{1}{p_T}$; at $p_{H_2} = 1$ atm the slope 0.007 gives $k = 142.9$ mmol/(g·atm²·h), and $K_T = 1$ atm⁻¹. [slide 27]
4. **TOF** at the reference run (71 mmol/(g·h)): $\text{TOF} = \dfrac{71}{0.135\cdot 3600} = 0.146$ s⁻¹. [slide 22]
5. **Design**: $p_{T0} = 0.2\cdot 40 = 8$ atm, $p_{H_2}^0 = 32$ atm; $\varepsilon = 0$, so $p_T = p_{T0}(1-X)$; take $p_{H_2} \approx p_{H_2}^0$. [slide 28]
6. Integrate: $W = \dfrac{F_{T0}}{kp_{H_2}p_{T0}}\left[K_Tp_{T0}X - \ln(1-X)\right]$. [slide 29]
7. Numbers: $F_{T0} = 50\cdot 60 = 3000$ mol/h = 3·10⁶ mmol/h; $kp_{H_2}p_{T0} = 142.9\cdot 32\cdot 8 = 36\,582$ mmol/(g·h). Bracket: $1\cdot 8\cdot 0.8 - \ln 0.2 = 6.4 + 1.609 = 8.009$. So $W = \frac{3\cdot10^6}{36\,582}\cdot 8.009 = 656.8$ g. [slide 29]

## Faded example

**Exercise 6: CO methanation over Ni/Al₂O₃: space velocity and site count** [TKP4110 Exercise 6 2026.pdf]
Given: 543 K, 1 bar, H₂/CO = 8, $X = 0.10$, rate $6\cdot10^{-7}$ mol CO/(g·s). CO chemisorption at 298 K on a 1 g sample: $p_{CO}$ (kPa) / uptake (cm³ STP) = 1.200/0.67, 1.933/0.87, 4.800/1.201, 12.866/1.397, 25.132/1.697, 38.131/1.897. 1 mol = 22 400 cm³ STP.

> GAP: no official solution for Exercise 6 in the files. The numbers below are computed here.

1. **(try)** (a) Feed per gram from the differential-reactor relation.
   → $F_{CO,0}/W = (-r)/X = 6\cdot10^{-7}/0.1 = 6\cdot10^{-6}$ mol CO/(g·s). Total feed (y_CO = 1/9): $5.4\cdot10^{-5}$ mol/(g·s) ≈ 1.21 cm³ STP/(g·s) ≈ 4.4 dm³ STP/(g·h).
2. Space velocity is defined per reactor _volume_ ($SV = \varphi_v/V$) [Lecture 2.pdf, slide 10]; without a bed density, only this mass-based value can be given.
3. **(try)** (b) Non-dissociative CO, so which linear plot?
   → $1/V$ vs $1/p$ (associative): $\frac{1}{V} = \frac{1}{V_m} + \frac{1}{V_mK}\frac{1}{p}$.
4. **(try)** Fit and convert to sites.
   → $V_m \approx 1.77$ cm³ STP/g and $K \approx 0.50$ kPa⁻¹, so $C_T = 1.77/22\,400 \approx 7.9\cdot10^{-5}$ mol/g (≈ 79 µmol/g).
5. Follow-up (derived): TOF = $6\cdot10^{-7}/7.9\cdot10^{-5} \approx 7.6\cdot10^{-3}$ s⁻¹.
6. **(c) Switch to H₂** (reasoned): H₂ adsorbs dissociatively, so use $\theta = \frac{(Kp)^{1/2}}{1 + (Kp)^{1/2}}$ and plot against $1/p^{1/2}$. Each H₂ occupies two sites, so count sites as $2\times$ the molar H₂ uptake. [Lecture 13.pdf, slides 17–18]

## Exam traps

- **Pick the isotherm form by how the probe adsorbs**: CO on Ni is taken as non-dissociative ($1/P$); H₂ on Pt is dissociative ($1/P^{0.5}$). The wrong form gives a wrong $C_T$. [Lecture 13.pdf, slides 17–18; TKP4110 Exercise 6 2026.pdf]
- **Units in TOF**: rates are often per hour and site concentrations in mmol/g. Divide by 3600 to get s⁻¹ (0.146 s⁻¹ in the toluene example). [Lecture 13.pdf, slide 22]
- **Notation clash**: on slide 28, $C_T$ denotes the _toluene_ concentration, while on slides 18 and 22 $C_T$ is the _total site_ concentration. [Lecture 13.pdf, slides 18, 22, 28]
- **$p_{H_2}$ assumed constant in the design**: the lecture integrates with $p_{H_2} = p_{H_2}^0 = 32$ atm, although H₂ is consumed (32 → 25.6 atm at $X = 0.8$). This is an approximation justified by the H₂ excess (4:1), and it is not stated on the slide. [Lecture 13.pdf, slides 28–29]
- **Rate from a differential reactor uses the product flow**: Exercise 7 gives the outlet CO₂ concentration. The rate is $C_{CO_2}v_0/W$, not a conversion-based value. [TKP4110 Exercise 7 2026.pdf; Lecture 7.pdf, slide 10]
- **Space velocity is volume-based**: $SV = \varphi_v/V$ at STP. Per-mass values need the bed density to convert. [Lecture 2.pdf, slide 10]

## Past exam tasks

- No exam task in H2016–H2025 asks for chemisorption site counting or TOF.
- Exercise 6: space velocity, site concentration from CO chemisorption, effect of switching to H₂, rate law with C·S hydrogenation as r.d.s. [TKP4110 Exercise 6 2026.pdf]
- Exercise 7: CO + NO on Rh/Al₂O₃ in a differential PBR. Elementary or not, rate of NO reduction, LH rate law. [TKP4110 Exercise 7 2026.pdf]
- Exercise 13a: conversion and catalyst mass for a fluidised-bed CSTR using the differential-reactor rate. [TKP4110 Exercise 13 2026.pdf]

## Test yourself

**Q:** Exercise 13a: A + B → V from an equimolar feed, outlet 37.5 % A, 37.5 % B, 25 % V, rate 0.0162 kmol/(h·kg), 1 kmol V/h required in a CSTR. Find $X$ and $W$.
**A:** $y_V = X/(2-X) = 0.25$ gives $X = 0.4$. $F_{A0} = 1/0.4 = 2.5$ kmol/h, so $W = F_{A0}X/(-r) = 1/0.0162 \approx 62$ kg. (Computed here; no solution in the files.) [TKP4110 Exercise 13 2026.pdf]

**Q:** Exercise 7b: outlet $C_{CO_2} = 3\cdot10^{-5}$ mol/dm³ at 6 dm³/min over 10 g catalyst. Rate of NO reduction?
**A:** $-r_{NO} = r_{CO_2} = \frac{3\cdot10^{-5}\cdot 6}{10} = 1.8\cdot10^{-5}$ mol/(g·min), using CO + NO → CO₂ + ½N₂ (1:1). (Computed here; differential conditions, $v \approx v_0$.) [TKP4110 Exercise 7 2026.pdf]

**Q:** What is the TOF in the Lecture 13 reference run?
**A:** $71/(0.135\cdot 3600) = 0.146$ s⁻¹. [Lecture 13.pdf, slide 22]

**Q:** How does the toluene data show that H₂ is weakly adsorbed?
**A:** The rate is proportional to $p_{H_2}$ (71.8, 142, 284 at 1, 2, 3 atm), so $K_{H_2}p_{H_2} \ll 1$ and H₂ does not appear in the denominator. [Lecture 13.pdf, slides 21, 25]

**Q:** Why is a catalyst's activity better compared by TOF than per gram?
**A:** TOF is per active site, so it removes the effect of how much active metal is exposed. It is the intrinsic activity, with $-r_A = C_T\cdot\text{TOF}$. [Lecture 11.pdf, slide 17; Lecture 13.pdf, slide 22]

## Sources

- [Lecture 11.pdf, slide 17]
- [Lecture 13.pdf, slides 10, 13–29]
- [Lecture 14.pdf, slides 36–37]
- [Lecture 2.pdf, slide 10]
- [Lecture 7.pdf, slide 10]
- [TKP4110 Exercise 6 2026.pdf]; [TKP4110 Exercise 7 2026.pdf]; [TKP4110 Exercise 13 2026.pdf]---
  slug: 18-site-counting-tof-differential-reactor
  title: Active-site counting, turnover frequency and catalytic PBR design
  topic: heterogeneous-catalysis
  exam_weight: low
  exam_weight_note: "0 of 8 exams; covered by Exercises 6, 7 and 13 and the Lecture 13 toluene example"
  builds_on: [10-lab-reactors-data-analysis, 15-catalysis-basics-adsorption, 16-lhhw-rate-determining-step]
  used_in: [26-external-diffusion-film, 29-internal-diffusion-thiele-effectiveness]
  sources: ["Lecture 11.pdf", "Lecture 13.pdf", "Lecture 14.pdf", "Lecture 2.pdf", "TKP4110 Exercise 6 2026.pdf", "TKP4110 Exercise 7 2026.pdf", "TKP4110 Exercise 13 2026.pdf"]

---

## Pretest

**Q:** How is the concentration of active sites on a catalyst typically measured?
**A:** By H₂ or CO chemisorption. [Lecture 13.pdf, slide 16]

**Q:** Define the turnover frequency (TOF).
**A:** The rate per active site: $\text{TOF} = \dfrac{-r_A}{C_T}$, with $-r_A$ in mmol/(g$_\text{cat}$·h) and $C_T$ in mmol/g$_\text{cat}$, converted to s⁻¹. [Lecture 13.pdf, slide 22; Lecture 11.pdf, slide 17]

**Q:** H₂ adsorbs dissociatively on Pt. Which plot linearises the Langmuir isotherm?
**A:** $1/C_V$ vs $1/P^{0.5}$, with intercept $1/C_T$ and slope $1/(C_TK^{0.5})$. [Lecture 13.pdf, slide 18]

## Mental model

A catalyst's rate per gram says little about how good each active site is. Two catalysts can differ simply in how much metal is exposed. [Lecture 11.pdf, slide 17] So you count the sites. Expose the catalyst to a gas that sticks only to the active metal (H₂ or CO), measure the uptake at several pressures, and fit a Langmuir isotherm. The saturation uptake is the number of sites, $C_T$. [Lecture 13.pdf, slides 16–18] Dividing the measured rate by $C_T$ gives the TOF, an intrinsic, site-based activity. Conversely, $-r_A = C_T\cdot\text{TOF}$ lets you predict the rate of a catalyst with a different loading. [Lecture 13.pdf, slide 22] With the sites counted and a rate law fitted from differential-reactor data, sizing a real packed bed is just the PBR design equation from page 02 with the LHHW rate inserted. [Lecture 13.pdf, slides 13, 19–21, 26–29]

## Concepts and definitions

- **Scale-up workflow (toluene hydrodealkylation)**: Step 1, characterise the Pt catalyst (site count); Step 2, kinetic study to find the rate expression and parameters; Step 3, catalytic reactor design. [Lecture 13.pdf, slides 13, 15]
- **Chemisorption for site counting**: H₂ or CO chemisorption gives the active-site concentration. From the isotherm you determine (1) the Langmuir isotherm and (2) the Pt surface area or dispersion. [Lecture 13.pdf, slide 16]
- **Associative adsorption**: $H_2 + * \rightleftharpoons H_2^*$, $\theta = \frac{KP}{1 + KP}$; linearise $1/C_V$ vs $1/P$. [Lecture 13.pdf, slide 17]
- **Dissociative adsorption**: $H_2 + 2* \rightleftharpoons 2H^*$, $\theta = \frac{(KP)^{1/2}}{1 + (KP)^{1/2}}$; linearise $1/C_V$ vs $1/P^{1/2}$. [Lecture 13.pdf, slide 18]
- **$C_T$**: total concentration of active sites (mmol/g$_\text{cat}$); in the Lecture 13 example $C_T = 0.135$ mmol/g$_\text{cat}$. [Lecture 13.pdf, slide 18]
- **$C_V$**: here, the adsorbed amount (the y-axis plots $1/C_V$ in g/mmol). [Lecture 13.pdf, slides 17–18]
- **TOF (turnover frequency)**: $\text{TOF} = -r_A/C_T$ (s⁻¹), the rate per active site. [Lecture 13.pdf, slide 22; Lecture 11.pdf, slide 17]
- **Kinetic modelling steps**: (1) select a proper reactor (here a differential fixed bed); (2) perform kinetic experiments; (3) develop an algebraic rate expression; (4) analyse it so the parameters can be found from data; (5) find a mechanism and r.d.s. consistent with the data. [Lecture 13.pdf, slides 19–20]
- **Differential conditions**: low conversion, so the rate is $-r' = F_{A0}X/W = F_P/W$ and concentrations are nearly uniform. [Lecture 7.pdf, slide 10; Lecture 13.pdf, slide 10]

## Visuals

- **H₂ chemisorption isotherm and its linearisations** · plot, three panels [Lecture 13.pdf, slides 16–18]
  - Panel 1: x-axis $P$ (mmHg), 0–250; y-axis H₂ adsorbed (cm³ STP), 0–2.5. Data rising steeply then levelling off (Langmuir shape).
  - Panel 2 (associative): $1/C_V$ (g/mmol), 0–25, vs $1/P$ (mmHg⁻¹), 0–0.12. Straight line.
  - Panel 3 (dissociative): $1/C_V$ vs $1/P^{0.5}$ (mmHg⁻⁰·⁵), 0–0.4. Straight line, "slope = $1/(C_TK^{0.5})$", intercept $1/C_T$, with the result "$C_T$ = 0.135 mmol/g$_\text{cat}$".
- **Toluene kinetics from differential-reactor data** · plot, four small panels [Lecture 13.pdf, slides 21, 23–25]
  - $-r_T$ (mmol/(g$_\text{cat}$·h)) vs $p_M$ (flat at ≈ 71), vs $p_B$ (flat at ≈ 71), vs $p_{H_2}$ (linear: 71.8, 142, 284 at 1, 2, 3 atm), vs $p_T$ (saturating: 47, 71.3, 117, 127, 131, 133 at 0.5, 1, 5, 10, 15, 20 atm).
  - Captions: "$K_Mp_M \ll 1$", "$K_Bp_B \ll 1$", "$K_{H_2}p_{H_2} \ll 1$", "$-r = p_T/(1 + K_Tp_T + \dots)$".
- **Workflow: characterise → kinetics → design** · flowchart [Lecture 13.pdf, slides 13, 19]
  - Three boxes with arrows: "Chemisorption → $C_T$" → "Differential PBR data → rate law $-r_T = \frac{kp_{H_2}p_T}{1 + K_Tp_T}$, TOF" → "PBR design: $W$ for X = 0.8".
- **Interactive plot**: catalyst mass vs conversion for the Lecture 13 toluene PBR, $W = \dfrac{F_{T0}}{kp_{H_2}p_{T0}}\left[K_Tp_{T0}X - \ln(1-X)\right]$ with $F_{T0} = 50$ mol/min = 3·10⁶ mmol/h, $k = 142.9$ mmol/(g·atm²·h), $p_{H_2} = 32$ atm, $p_{T0} = 8$ atm, $K_T = 1$ atm⁻¹. X from 0 to 0.95. Slider: $K_T$ from 0.1 to 5 atm⁻¹. Mark $X = 0.8$ → $W = 656.8$ g. [Lecture 13.pdf, slides 13, 27–29]

## Equations

### Langmuir isotherm for chemisorption (linear forms)

$$\text{Associative: }\frac{1}{C_V} = \frac{1}{C_T}\left(1 + \frac{1}{KP_{H_2}}\right)\qquad \text{Dissociative: }\frac{1}{C_V} = \frac{1}{C_T}\left(1 + \frac{1}{(KP_{H_2})^{1/2}}\right)$$
| Symbol | Meaning | Unit |
|---|---|---|
| $C_V$ | amount adsorbed | mmol/g$_\text{cat}$ |
| $C_T$ | total active sites (monolayer uptake) | mmol/g$_\text{cat}$ |
| $K$ | adsorption equilibrium constant | mmHg⁻¹ |
| $P$ | gas pressure | mmHg |
Intercept $1/C_T$; slope $1/(C_TK)$ or $1/(C_TK^{0.5})$. [Lecture 13.pdf, slides 17–18]

### Turnover frequency

$$\text{TOF} = \frac{-r_A}{C_T},\qquad -r_A = C_T\cdot\text{TOF}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $-r_A$ | rate per catalyst mass | mmol/(g$_\text{cat}$·h) |
| $C_T$ | active-site concentration | mmol/g$_\text{cat}$ |
| TOF | rate per site | s⁻¹ (after dividing by 3600 s/h) |
[Lecture 13.pdf, slide 22]

### Toluene hydrodealkylation rate law (fitted)

$$-r_T = \frac{kp_{H_2}p_T}{1 + K_Tp_T},\qquad k = 142.9\ \frac{\text{mmol}}{g_\text{cat}\,\text{atm}^2\,\text{h}},\quad K_T = 1\ \text{atm}^{-1}$$
[Lecture 13.pdf, slides 26–28]

### Catalytic PBR, toluene ($\varepsilon = 0$, $p_{H_2} \approx$ const)

$$F_{T0}\frac{dX}{dW} = \frac{kp_{H_2}^0p_{T0}(1-X)}{1 + K_Tp_{T0}(1-X)}\;\Rightarrow\; W = \frac{F_{T0}}{kp_{H_2}^0p_{T0}}\left[K_Tp_{T0}X - \ln(1-X)\right]$$
| Symbol | Meaning | Unit |
|---|---|---|
| $F_{T0}$ | toluene feed rate | mmol/h |
| $p_{T0}$, $p_{H_2}^0$ | inlet partial pressures | atm |
| $W$ | catalyst mass | g |
$\delta = 1 + 1 - 1 - 1 = 0$, so $\varepsilon = 0$; isothermal, no ΔP; $p_T = p_{T0}(1-X)$. [Lecture 13.pdf, slides 28–29]

### Differential-reactor rate

$$-r' = \frac{F_{A0}X}{W} = \frac{F_P}{W} = \frac{C_Pv_0}{W}$$
[Lecture 7.pdf, slide 10; Lecture 13.pdf, slide 10]

## Worked example

**Lecture 13: toluene + H₂ → benzene + CH₄ over Pt: sites, TOF and PBR size** [Lecture 13.pdf, slides 13–29]
Design target: feed 20 % toluene / 80 % H₂, toluene 50 mol/min, 640 °C, 40 atm, $X = 0.8$.

1. **Sites**: H₂ chemisorption at 298 K, plotted for dissociative adsorption as $1/C_V$ vs $1/P^{0.5}$. The intercept gives $C_T = 0.135$ mmol/g$_\text{cat}$. [slides 16, 18]
2. **Kinetics** from a differential fixed bed: the rate is unaffected by $p_M$ and $p_B$, linear in $p_{H_2}$, and saturating in $p_T$. So $-r_T = \frac{kp_{H_2}p_T}{1 + K_Tp_T}$. [slides 21, 23–26]
3. **Parameters**: $\frac{1}{-r_T} = \frac{K_T}{kp_{H_2}} + \frac{1}{kp_{H_2}}\frac{1}{p_T}$; at $p_{H_2} = 1$ atm the slope 0.007 gives $k = 142.9$ mmol/(g·atm²·h), and $K_T = 1$ atm⁻¹. [slide 27]
4. **TOF** at the reference run (71 mmol/(g·h)): $\text{TOF} = \dfrac{71}{0.135\cdot 3600} = 0.146$ s⁻¹. [slide 22]
5. **Design**: $p_{T0} = 0.2\cdot 40 = 8$ atm, $p_{H_2}^0 = 32$ atm; $\varepsilon = 0$, so $p_T = p_{T0}(1-X)$; take $p_{H_2} \approx p_{H_2}^0$. [slide 28]
6. Integrate: $W = \dfrac{F_{T0}}{kp_{H_2}p_{T0}}\left[K_Tp_{T0}X - \ln(1-X)\right]$. [slide 29]
7. Numbers: $F_{T0} = 50\cdot 60 = 3000$ mol/h = 3·10⁶ mmol/h; $kp_{H_2}p_{T0} = 142.9\cdot 32\cdot 8 = 36\,582$ mmol/(g·h). Bracket: $1\cdot 8\cdot 0.8 - \ln 0.2 = 6.4 + 1.609 = 8.009$. So $W = \frac{3\cdot10^6}{36\,582}\cdot 8.009 = 656.8$ g. [slide 29]

## Faded example

**Exercise 6: CO methanation over Ni/Al₂O₃: space velocity and site count** [TKP4110 Exercise 6 2026.pdf]
Given: 543 K, 1 bar, H₂/CO = 8, $X = 0.10$, rate $6\cdot10^{-7}$ mol CO/(g·s). CO chemisorption at 298 K on a 1 g sample: $p_{CO}$ (kPa) / uptake (cm³ STP) = 1.200/0.67, 1.933/0.87, 4.800/1.201, 12.866/1.397, 25.132/1.697, 38.131/1.897. 1 mol = 22 400 cm³ STP.

> GAP: no official solution for Exercise 6 in the files. The numbers below are computed here.

1. **(try)** (a) Feed per gram from the differential-reactor relation.
   → $F_{CO,0}/W = (-r)/X = 6\cdot10^{-7}/0.1 = 6\cdot10^{-6}$ mol CO/(g·s). Total feed (y_CO = 1/9): $5.4\cdot10^{-5}$ mol/(g·s) ≈ 1.21 cm³ STP/(g·s) ≈ 4.4 dm³ STP/(g·h).
2. Space velocity is defined per reactor _volume_ ($SV = \varphi_v/V$) [Lecture 2.pdf, slide 10]; without a bed density, only this mass-based value can be given.
3. **(try)** (b) Non-dissociative CO, so which linear plot?
   → $1/V$ vs $1/p$ (associative): $\frac{1}{V} = \frac{1}{V_m} + \frac{1}{V_mK}\frac{1}{p}$.
4. **(try)** Fit and convert to sites.
   → $V_m \approx 1.77$ cm³ STP/g and $K \approx 0.50$ kPa⁻¹, so $C_T = 1.77/22\,400 \approx 7.9\cdot10^{-5}$ mol/g (≈ 79 µmol/g).
5. Follow-up (derived): TOF = $6\cdot10^{-7}/7.9\cdot10^{-5} \approx 7.6\cdot10^{-3}$ s⁻¹.
6. **(c) Switch to H₂** (reasoned): H₂ adsorbs dissociatively, so use $\theta = \frac{(Kp)^{1/2}}{1 + (Kp)^{1/2}}$ and plot against $1/p^{1/2}$. Each H₂ occupies two sites, so count sites as $2\times$ the molar H₂ uptake. [Lecture 13.pdf, slides 17–18]

## Exam traps

- **Pick the isotherm form by how the probe adsorbs**: CO on Ni is taken as non-dissociative ($1/P$); H₂ on Pt is dissociative ($1/P^{0.5}$). The wrong form gives a wrong $C_T$. [Lecture 13.pdf, slides 17–18; TKP4110 Exercise 6 2026.pdf]
- **Units in TOF**: rates are often per hour and site concentrations in mmol/g. Divide by 3600 to get s⁻¹ (0.146 s⁻¹ in the toluene example). [Lecture 13.pdf, slide 22]
- **Notation clash**: on slide 28, $C_T$ denotes the _toluene_ concentration, while on slides 18 and 22 $C_T$ is the _total site_ concentration. [Lecture 13.pdf, slides 18, 22, 28]
- **$p_{H_2}$ assumed constant in the design**: the lecture integrates with $p_{H_2} = p_{H_2}^0 = 32$ atm, although H₂ is consumed (32 → 25.6 atm at $X = 0.8$). This is an approximation justified by the H₂ excess (4:1), and it is not stated on the slide. [Lecture 13.pdf, slides 28–29]
- **Rate from a differential reactor uses the product flow**: Exercise 7 gives the outlet CO₂ concentration. The rate is $C_{CO_2}v_0/W$, not a conversion-based value. [TKP4110 Exercise 7 2026.pdf; Lecture 7.pdf, slide 10]
- **Space velocity is volume-based**: $SV = \varphi_v/V$ at STP. Per-mass values need the bed density to convert. [Lecture 2.pdf, slide 10]

## Past exam tasks

- No exam task in H2016–H2025 asks for chemisorption site counting or TOF.
- Exercise 6: space velocity, site concentration from CO chemisorption, effect of switching to H₂, rate law with C·S hydrogenation as r.d.s. [TKP4110 Exercise 6 2026.pdf]
- Exercise 7: CO + NO on Rh/Al₂O₃ in a differential PBR. Elementary or not, rate of NO reduction, LH rate law. [TKP4110 Exercise 7 2026.pdf]
- Exercise 13a: conversion and catalyst mass for a fluidised-bed CSTR using the differential-reactor rate. [TKP4110 Exercise 13 2026.pdf]

## Test yourself

**Q:** Exercise 13a: A + B → V from an equimolar feed, outlet 37.5 % A, 37.5 % B, 25 % V, rate 0.0162 kmol/(h·kg), 1 kmol V/h required in a CSTR. Find $X$ and $W$.
**A:** $y_V = X/(2-X) = 0.25$ gives $X = 0.4$. $F_{A0} = 1/0.4 = 2.5$ kmol/h, so $W = F_{A0}X/(-r) = 1/0.0162 \approx 62$ kg. (Computed here; no solution in the files.) [TKP4110 Exercise 13 2026.pdf]

**Q:** Exercise 7b: outlet $C_{CO_2} = 3\cdot10^{-5}$ mol/dm³ at 6 dm³/min over 10 g catalyst. Rate of NO reduction?
**A:** $-r_{NO} = r_{CO_2} = \frac{3\cdot10^{-5}\cdot 6}{10} = 1.8\cdot10^{-5}$ mol/(g·min), using CO + NO → CO₂ + ½N₂ (1:1). (Computed here; differential conditions, $v \approx v_0$.) [TKP4110 Exercise 7 2026.pdf]

**Q:** What is the TOF in the Lecture 13 reference run?
**A:** $71/(0.135\cdot 3600) = 0.146$ s⁻¹. [Lecture 13.pdf, slide 22]

**Q:** How does the toluene data show that H₂ is weakly adsorbed?
**A:** The rate is proportional to $p_{H_2}$ (71.8, 142, 284 at 1, 2, 3 atm), so $K_{H_2}p_{H_2} \ll 1$ and H₂ does not appear in the denominator. [Lecture 13.pdf, slides 21, 25]

**Q:** Why is a catalyst's activity better compared by TOF than per gram?
**A:** TOF is per active site, so it removes the effect of how much active metal is exposed. It is the intrinsic activity, with $-r_A = C_T\cdot\text{TOF}$. [Lecture 11.pdf, slide 17; Lecture 13.pdf, slide 22]

## Sources

- [Lecture 11.pdf, slide 17]
- [Lecture 13.pdf, slides 10, 13–29]
- [Lecture 14.pdf, slides 36–37]
- [Lecture 2.pdf, slide 10]
- [Lecture 7.pdf, slide 10]
- [TKP4110 Exercise 6 2026.pdf]; [TKP4110 Exercise 7 2026.pdf]; [TKP4110 Exercise 13 2026.pdf]
