---
slug: 10-lab-reactors-data-analysis
title: Laboratory reactors and kinetic data analysis
topic: kinetic-data-analysis
exam_weight: low
exam_weight_note: "only qualitative on exams: experiment design in H2017 P2.4 and H2022 3a; MC H2025 Q3; numerical data fitting only in Exercise 3"
builds_on: [04-rate-laws-arrhenius, 07-isothermal-design-algorithm, 16-lhhw-rate-determining-step]
used_in: [16-lhhw-rate-determining-step, 18-site-counting-tof-differential-reactor, 30-overall-effectiveness-diagnosing-limitations, 12-michaelis-menten-inhibition]
sources: ["Lecture 7.pdf", "Lecture 8.pdf", "Lecture 4.pdf", "TKP4110 Exercise 3 2026.pdf", "2017H Exam  DEC.pdf", "2017H Solution DEC.pdf", "2022H Exam.pdf", "2022H Exam solution.pdf", "2025H Exam solution.pdf"]
---

## Pretest
**Q:** In a differential packed-bed reactor, how is the rate calculated from measurements?
**A:** $-r_A' = \dfrac{F_{A0} - F_A}{W} = \dfrac{F_{A0}X}{W}$, with conversion kept low (below 5–10 %) so the bed is approximately gradientless. [Lecture 7.pdf, slide 10]

**Q:** Batch data give a straight line when $\ln(C_{A0}/C_A)$ is plotted against $t$. What is the order?
**A:** First order. [Lecture 7.pdf, slides 25–26; Lecture 8.pdf, slides 4–6]

**Q:** Why is a CSTR convenient for kinetics?
**A:** The rate can be measured directly as a function of outlet concentration and temperature: $-r_A = (F_{A0} - F_A)/V$. [Lecture 7.pdf, slide 9]

## Mental model
To find a rate law you need rate data at known concentrations, so the lab reactor should either give the rate directly or give data that are easy to differentiate. [Lecture 7.pdf, slides 8–12] A CSTR, a recycle reactor or a differential bed gives the rate as one algebraic number per experiment, at one uniform concentration. [Lecture 7.pdf, slides 9–11] A batch reactor gives $C_A(t)$, and you have three ways to get from that to a rate law. Differentiate the data and plot $\ln(-dC_A/dt)$ vs $\ln C_A$; the slope is the order. Or guess the order, integrate, and see which plot is linear. Or fit $k$ and $\alpha$ by least squares. [Lecture 7.pdf, slides 21, 24–37] For catalytic reactions the measurements have to be free of deactivation and of heat- and mass-transfer disguises. Otherwise you measure transport, not kinetics. [Lecture 7.pdf, slide 14; 2022H Exam solution.pdf, p. 6]

## Concepts and definitions
- **Batch reactor (kinetics)**: select a stirring speed that gives good mixing, measure concentration vs time, and determine rates at different $C_{A0}$ and temperatures. [Lecture 7.pdf, slide 8]
- **CSTR (kinetics)**: $-r_A = (F_{A0} - F_A)/V$; rate measured directly vs outlet concentration. [Lecture 7.pdf, slide 9]
- **Differential reactor**: $F_{A0} - F_A + r_AW = 0$, so $-r_A = F_{A0}X/W$, with $X$ kept below 5–10 % so concentrations are nearly gradientless. [Lecture 7.pdf, slide 10]
- **Recycle reactor**: a mixing point balance gives $\Phi_{v0}C_{A0} + \Phi_RC_A = (\Phi_{v0} + \Phi_R)C_{A,in}$. With large $\Phi_R$, $C_{A,in}\to C_A$ and $-r_A' = \Phi_{v0}(C_{A0} - C_A)/W = F_{A0}X_\text{out}/W$. [Lecture 7.pdf, slide 11]
- **Mixed-flow (gradientless) catalytic reactors**: e.g. Berty (recycling of reaction gases) and Carberry (catalyst in a rotating basket). Difficult to measure the temperature; should not be used for highly exothermic or endothermic reactions. $-r_A' = F_{A0}X_{A,out}/W$. [Lecture 7.pdf, slide 12]
- **Selection guidelines**: liquid phase: batch (most used, rich data) or CSTR. Gas homogeneous: PFR, differential or integral. Gas heterogeneous: differential (easy rate determination and temperature control, hard at high conversion); integral (easy product analysis, temperature gradients hard to remove); recycle (combines both: rates at different conversions, gradientless, but complex). [Lecture 7.pdf, slide 15]
- **Seven criteria for catalytic lab reactors** (Bartholomew & Farrauto): e.g. satisfy the purpose of measurement; avoid catalyst deactivation; avoid inter- and intraparticle gradients. Slow decay is best studied in a CSTR or differential reactor. [Lecture 7.pdf, slide 14]
- **Goals of CRE data analysis**: (1) an algebraic rate expression consistent with the data; (2) a form whose parameters can readily be determined; (3) for non-elementary reactions, a mechanism and rate-determining step consistent with the data. [Lecture 7.pdf, slide 19]
- **Six-step procedure**: (1) postulate a rate law (power law or LH); (2) select reactor type and mole balance; (3) process data in measured variables; (4) look for simplifications (excess reactant, $\varepsilon = 0$ for dilute A); (5) find $-r_A(C_A)$: differential, integral or nonlinear regression (or, for a differential PBR, $-r_A = F_P/W = C_Pv_0/W$ and nonlinear regression); (6) check goodness of fit. [Lecture 7.pdf, slides 20–22]
- **Integral method**: guess $\alpha = 0, 1, 2$, integrate, and check which plot is linear. [Lecture 7.pdf, slides 25–26]
- **Differential method**: $\ln(-dC_A/dt) = \ln k + \alpha\ln C_A$; slope = order. $-dC_A/dt$ can be obtained graphically (equal-area), by numerical differentiation formulas, or by differentiating a polynomial fit. Graphical differentiation accentuates measurement error. [Lecture 7.pdf, slides 27–31]
- **Nonlinear least squares**: minimise $\sigma^2 = \sum(r_{mi} - r_{ci})^2/(N - K)$, or for concentration data $s^2 = \sum(C_{Ami} - C_{Aci})^2$. [Lecture 7.pdf, slides 34–36]

## Visuals
- **Lab reactors for kinetics** · process diagram, four panels [Lecture 7.pdf, slides 8–12]
  - Batch: closed stirred vessel, "$dN_A/dt = r_AV$". CSTR: stirred tank with inlet and outlet, "$-r_A = (F_{A0} - F_A)/V$". Differential PBR: a short thin bed, "$X$ < 5–10 %, $-r_A' = F_{A0}X/W$". Recycle reactor: bed with a recycle loop $\Phi_R$ and mixing point $C_{A,in}$, "$\Phi_R$ large → behaves like a CSTR".
  - Fifth small panel: Berty and Carberry mixed-flow reactors, with the warning "not for highly exo/endothermic reactions".
- **Integral method: three test plots** · plot, three panels side by side [Lecture 7.pdf, slides 25–26; Lecture 8.pdf, slides 4–6]
  - Panel α = 0: $C_A$ vs $t$ (linear if zero order, slope $-k$). Panel α = 1: $\ln(C_{A0}/C_A)$ vs $t$ (slope $k$). Panel α = 2: $1/C_A$ vs $t$ (slope $k$, intercept $1/C_{A0}$).
  - Plot the lecture data ($t$ = 0, 1, 2, 3 min; $C_A$ = 1, 0.7, 0.5, 0.35 mol/L) on all three. Only the α = 1 panel is a straight line.
- **Equal-area graphical differentiation** · plot [Lecture 7.pdf, slides 29–32]
  - x-axis: $t$ (min), 0–3. y-axis: $-\Delta C_A/\Delta t$ (mol/(L·min)), 0–0.4.
  - Histogram bars: 0.3 (0–1 min), 0.2 (1–2), 0.15 (2–3). A smooth curve drawn through them so that the areas above and below each bar are equal. Read-off points at $t$ = 0, 1, 2, 3: 0.35, 0.25, 0.175, 0.12.
  - Caption: "The method accentuates measurement error!"
- **Differential method: log-log plot** · plot [Lecture 7.pdf, slides 27, 33]
  - x-axis: $\ln C_A$. y-axis: $\ln(-dC_A/dt)$. Four points from the equal-area table; fitted line with slope α and intercept $\ln k$ (at $C_A = 1$).
- **Interactive plot**: lecture batch data ($t$ = 0, 1, 2, 3 min; $C_A$ = 1, 0.7, 0.5, 0.35 mol/L) together with the model $C_A = \left[C_{A0}^{1-\alpha} - (1-\alpha)kt\right]^{1/(1-\alpha)}$ (use $C_{A0}e^{-kt}$ at α = 1). Sliders: α from 0 to 2.5 (step 0.1) and $k$ from 0.05 to 2. Show $s^2 = \sum(C_{Am} - C_{Ac})^2$ live. Checkpoint from the slides: α = 2, k = 1 gives $s^2 = 0.07$; α = 2, k = 2 gives $s^2 = 0.27$. [Lecture 7.pdf, slides 35–37]

## Equations

### CSTR / gradientless reactor rate
$$-r_A = \frac{F_{A0} - F_A}{V}\qquad -r_A' = \frac{F_{A0}X_\text{out}}{W}$$
[Lecture 7.pdf, slides 9, 11–12]

### Differential reactor rate
$$-r_A' = \frac{F_{A0} - F_A}{W} = \frac{F_{A0}X}{W} = \frac{F_P}{W} = \frac{C_Pv_0}{W}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $W$ | catalyst mass | g |
| $F_P$, $C_P$ | outlet molar flow / concentration of product | mol/min, mol/dm³ |
| $v_0$ | volumetric flow | dm³/min |
Valid at low conversion (< 5–10 %). [Lecture 7.pdf, slides 10, 20, 22]

### Integral method, constant-volume batch
$$\alpha = 0:\; C_A = C_{A0} - kt\qquad \alpha = 1:\; \ln\frac{C_{A0}}{C_A} = kt\qquad \alpha = 2:\; \frac{1}{C_A} - \frac{1}{C_{A0}} = kt$$
[Lecture 7.pdf, slides 25–26]

### Differential method
$$\ln\left(-\frac{dC_A}{dt}\right) = \ln k + \alpha\ln C_A,\qquad k = \frac{(-dC_A/dt)_P}{C_{AP}^{\alpha}}$$
[Lecture 7.pdf, slides 27, 33; Lecture 8.pdf, slide 11]

### Graphical (finite-difference) estimate
$$-\frac{\Delta C_A}{\Delta t} = -\frac{C_{A2} - C_{A1}}{t_2 - t_1}$$
[Lecture 7.pdf, slide 29]

### Nonlinear least squares
$$\sigma^2 = \sum_{i=1}^{N}\frac{(r_{mi} - r_{ci})^2}{N - K},\qquad s^2 = \sum_{i=1}^{N}\left(C_{Ami} - \left[C_{A0}^{1-\alpha} - (1-\alpha)kt_i\right]^{\frac{1}{1-\alpha}}\right)^2$$
| Symbol | Meaning | Unit |
|---|---|---|
| $r_{mi}$, $r_{ci}$ | measured / calculated rate | mol/(dm³·s) |
| $N$ | number of runs | – |
| $K$ | number of parameters | – |
[Lecture 7.pdf, slides 34–36]

## Worked example
**Lecture 7: order and rate constant from batch data by equal-area differentiation** [Lecture 7.pdf, slides 30–33, 37]
Data: $t$ = 0, 1, 2, 3 min; $C_A$ = 1, 0.7, 0.5, 0.35 mol/L.
1. Finite differences: $-\Delta C_A/\Delta t$ = 0.3, 0.2, 0.15 mol/(L·min) over the three intervals. [slide 30]
2. Draw the histogram and a smooth curve with equal areas on both sides of each bar. Read off $-dC_A/dt$ at each data point: 0.35, 0.25, 0.175, 0.12. [slide 32]
3. Plot $\ln(-dC_A/dt)$ vs $\ln C_A$; the slope is α. [slide 33]
4. Slope between the first and last points: $\alpha = \dfrac{\ln(0.35/0.12)}{\ln(1/0.35)} = \dfrac{1.070}{1.050} \approx 1.0$. *(Computed here from the slide data; the slides stop at "determine reaction order by slope".)*
5. Rate constant at $C_{AP} = 1$: $k = (-dC_A/dt)_P/C_{AP}^{\alpha} = 0.35/1 \approx 0.35$ min⁻¹. *(Computed here.)*
6. Cross-check with the integral method: for α = 1, $C_A = e^{-0.35t}$ gives 0.70, 0.50, 0.35 at $t$ = 1, 2, 3 min, matching the data. *(Computed here.)*
7. Cross-check with regression: the slide's trial with α = 2 gives $s^2 = 0.07$ (k = 1) and 0.27 (k = 2), both far worse than α = 1. [slide 37]

## Faded example
**Lecture 7: NH₃ decomposition, $2NH_3 = 3H_2 + N_2$, in a differential fixed bed** [Lecture 7.pdf, slides 16–18, 42–46; Lecture 4.pdf, slides 37–40]
Given: Fe/Al₂O₃, 1 atm, 100 mg catalyst diluted in 1 g SiC, total flow 100 ml/min with Ar as balance; 1 ml/min = 0.045 mmol/min. NH₃ flows 20, 40, 80 ml/min (Ar 80, 60, 20) give $X_{NH_3}$ = 0.050, 0.051, 0.050.
1. Conversion is low, so treat the bed as a gradientless (CSTR-like) reactor: $-r_A' = F_{A0}X/W$. [slide 43]
2. **(try)** Rate for experiment 1. Use $F_{A0}$ or $F_{T0}$?
   → $F_{A0}$ (the NH₃ feed): $F_{A0} = 20\cdot 0.045 = 0.9$ mmol/min, so $-r' = 0.9\cdot 0.05/0.1 = 0.45$ mmol/(g·min). This matches option 2's number on slide 43. The slide labels that option "$F_{T0}X/W$", but $F_{T0}$ (100 ml/min = 4.5 mmol/min) would give 2.25. [slide 43]
3. **(try)** Rates for experiments 2 and 3.
   → 0.92 and 1.8 mmol/(g·min). This matches slide 44 (0.45, 0.9, 1.8).
4. **(try)** Order in NH₃? ($P_{NH_3}$ = 0.2, 0.4, 0.8 bar.)
   → The rate doubles each time $P_{NH_3}$ doubles: first order. Equivalently, $X$ is independent of $P_{NH_3}$ at fixed $W$ and total flow, which is what first-order kinetics gives. [slides 45–46]
5. **(try)** How do you cut conversion from 5 % to 2.5 %?
   → Halve the catalyst amount at the same flow (or double the flow at the same catalyst). Slowing the flow at constant catalyst *raises* conversion. (Reasoned from $X = -r'W/F_{A0}$; the slides pose this as a quiz.) [slides 18, 42]
6. Slide 46 lists −r = 0.9, 1.8, 3.6 mmol/(g·min), twice slide 44's values. With 0.045 mmol per ml and 100 mg catalyst, the data give slide 44's values. The order (1) is the same either way.

## Exam traps
- **Use the reactant feed, not the total flow**: $-r' = F_{A0}X/W$ with $F_{A0}$ the flow of A. Inert diluent (Ar) changes $P_A$, not $F_{A0}$. [Lecture 7.pdf, slides 10, 43]
- **Differential means low conversion**: keep $X$ below 5–10 %, or the bed is no longer gradientless and $F_{A0}X/W$ is an average over a concentration gradient. [Lecture 7.pdf, slide 10]
- **Remove transport disguises before measuring kinetics**: dilute the catalyst (SiC) to avoid heat gradients. Show constant conversion for different pellet sizes (no internal diffusion) and constant rate at constant $W/F$ but different velocities (no external diffusion). [2022H Exam solution.pdf, p. 6; 2017H Solution DEC.pdf, p. 4]
- **Isolate one order at a time**: keep the other reactant in large excess so its concentration is constant. [Lecture 7.pdf, slide 21; 2017H Solution DEC.pdf, p. 4; 2022H Exam solution.pdf, p. 6]
- **Graphical differentiation amplifies noise**: prefer the integral method or regression when the data are scattered. [Lecture 7.pdf, slide 31]
- **A linear $C_A$ vs $t$ means zero order**, not first. [Lecture 7.pdf, slide 25; 2025H Exam solution.pdf, p. 10, Q3]
- **Constant-volume gas batch with mole change**: the total pressure rises with conversion, so $X$ follows from $P_t$ (Exercise 3: $2A \to U + R + S$). [TKP4110 Exercise 3 2026.pdf, p. 1]

## Past exam tasks
- H2017 P2.4: design an experiment to measure the orders in O₂ and CH₄ and discriminate between two mechanisms (exclude diffusion limits, use a differential reactor, vary one partial pressure with the other in excess). [2017H Exam  DEC.pdf, p. 5; 2017H Solution DEC.pdf, p. 4]
- H2022 3a: propose an experimental procedure to determine $k$ and $K_1$ of a LH rate expression for methanation (high H₂/CO, differential conditions, check transport limits, linearised plots). [2022H Exam.pdf, p. 5; 2022H Exam solution.pdf, pp. 6–7]
- H2025 P6 Q3: zero-order batch $C$–$t$ curve. [2025H Exam.pdf, p. 4]
- Exercise 3: $X_A = f(P_t)$, $C_A(t)$, and $k$ and α at 345 °C from total-pressure data. > GAP: no solution for Exercise 3 in the files. [TKP4110 Exercise 3 2026.pdf, p. 1]

## Test yourself
**Q:** Exercise 3: for $2A \to U + R + S$ in a constant-volume batch with pure A, express $X_A$ in terms of $P_t$.
**A:** Per mole A, $\delta = \tfrac32 - 1 = \tfrac12$ and $y_{A0} = 1$, so $N_T = N_{T0}(1 + \tfrac12X)$. At constant $V$ and $T$, $P_t/P_0 = 1 + \tfrac12X$, giving $X_A = 2(P_t/P_0 - 1)$. (Derived from [Lecture 4.pdf, slides 13, 23]; no solution in the files.)

**Q:** Why do the lectures say a Berty or Carberry reactor should not be used for highly exothermic reactions?
**A:** The temperature inside the mixed-flow reactor is difficult to measure. [Lecture 7.pdf, slide 12]

**Q:** In a recycle reactor, what happens to $C_{A,in}$ as the recycle flow $\Phi_R$ grows, and why does that help?
**A:** $C_{A,in}\to C_A$, so the bed is nearly gradientless and $-r_A' = F_{A0}X_\text{out}/W$, as in a CSTR. [Lecture 7.pdf, slide 11]

**Q:** How do you confirm that a measured catalytic rate is not limited by internal diffusion?
**A:** Show that conversion is the same for catalyst pellets of different sizes. [2022H Exam solution.pdf, p. 6]

**Q:** Which goodness-of-fit quantity do the lectures minimise in nonlinear regression?
**A:** $\sigma^2 = \sum(r_{mi} - r_{ci})^2/(N - K)$, or $s^2$ for concentration-time data. [Lecture 7.pdf, slides 34, 36]

## Sources
- [Lecture 7.pdf, slides 8–46]
- [Lecture 8.pdf, slides 3–13]
- [Lecture 4.pdf, slides 13, 23, 37–40]
- [TKP4110 Exercise 3 2026.pdf, p. 1]
- [2017H Exam  DEC.pdf, p. 5]; [2017H Solution DEC.pdf, p. 4]
- [2022H Exam.pdf, p. 5]; [2022H Exam solution.pdf, pp. 6–7]
- [2025H Exam.pdf, p. 4]; [2025H Exam solution.pdf, p. 10]
