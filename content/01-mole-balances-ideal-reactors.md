---
slug: 01-mole-balances-ideal-reactors
title: General mole balance and the four ideal reactors
topic: reactor-fundamentals
exam_weight: high
exam_weight_note: "underlies every reactor-sizing task (8 of 8 exams); asked directly in H2025 P6 Q4, H2017 P4.4, H2024 2(f)"
builds_on: []
used_in: [02-design-equations-conversion, 07-isothermal-design-algorithm, 08-pbr-pressure-drop, 09-semibatch-reactors, 28-mass-transfer-packed-bed, 03-levenspiel-reactors-in-series, 04-rate-laws-arrhenius, 19-energy-balance-enthalpy]
sources: ["Lecture 1.pdf", "Lecture 2.pdf", "Lecture 3.pdf", "Lecture 14.pdf", "2025H Exam.pdf", "2025H Exam solution.pdf", "2017H Exam  DEC.pdf", "2024H Exam.pdf"]
---

## Pretest
**Q:** In which ideal reactor is the accumulation term $dN_A/dt$ *not* zero during normal operation?
**A:** The batch reactor. CSTR and PFR are analysed at steady state, so $dN_A/dt = 0$ there. [Lecture 1.pdf, slides 34–36; Lecture 3.pdf, slide 6]

**Q:** Is $-r_A = kC_A^2$ a differential or an algebraic equation?
**A:** Algebraic. A rate law $r_j$ is an algebraic function of concentration, temperature, pressure and catalyst, and it does not depend on the reactor type. [Lecture 1.pdf, slide 31]

**Q:** What is the unit of $-r_A'$ (with a prime)?
**A:** mol per gram of catalyst per second. It is the rate on a catalyst-mass basis, used for catalytic reactions. [Lecture 1.pdf, slide 30]

## Mental model
Every reactor is the same bookkeeping on species A: what flows in, minus what flows out, plus what reaction generates, equals what piles up. [Lecture 1.pdf, slides 32–33] The four ideal reactors are just four ways of simplifying that one equation. The batch reactor has no flows. The CSTR is perfectly mixed and at steady state, so the rate is the same everywhere and the integral collapses to $r_AV$. [Lecture 1.pdf, slides 34–35] The PFR and PBR are at steady state but the composition changes along the reactor, so you balance a thin slice ($\Delta V$ or $\Delta W$) and let it shrink to a differential. [Lecture 1.pdf, slides 36–38] Mole balance, rate law and stoichiometry build on each other; this page is the first block. [Lecture 1.pdf, slide 22; Lecture 14.pdf, slide 4]

## Concepts and definitions
- **Reaction (loss of chemical identity)**: a species has reacted when it has lost its chemical identity, by decomposition, combination or isomerization. [Lecture 1.pdf, slide 27]
- **Reaction rate**: the rate at which a species loses its chemical identity per unit volume, expressed either as the rate of disappearance of a reactant, $-r_A$, or the rate of formation of a product, $r_P$. [Lecture 1.pdf, slide 28]
- **$r_A$ / $-r_A$ / $r_B$**: $r_A$ is the rate of formation of A per unit volume (mol/m³/s); $-r_A$ is the rate of disappearance of A; $r_B$ is the rate of formation of B. [Lecture 1.pdf, slide 29]
- **$-r_A'$**: rate of disappearance of A per mass of catalyst (mol/g$_\text{cat}$/s), used for catalytic reactions. [Lecture 1.pdf, slide 30]
- **Properties of $r_j$**: a function of concentration, temperature, pressure and catalyst type; independent of the reactor type; an algebraic equation, not a differential one. [Lecture 1.pdf, slide 31]
- **$dC_A/dt$ is not always the rate of reaction**. [Lecture 1.pdf, slide 30]
- **General mole balance (GMBE)**: In − Out + Generation = Accumulation, applied to species $j$ over a system volume $V$. [Lecture 1.pdf, slide 32]
- **Batch reactor**: no flow in or out ($F_{A0} = F_A = 0$), well mixed. [Lecture 1.pdf, slide 34]
- **CSTR**: continuous, well mixed, steady state. [Lecture 1.pdf, slide 35]
- **PFR**: continuous tubular reactor, steady state, reactants in at one end and products out at the other. [Lecture 1.pdf, slide 36]
- **PBR (packed bed)**: tubular reactor filled with catalyst; balanced on catalyst weight $W$ instead of volume. [Lecture 1.pdf, slides 37–38]
- **Molar flow rate**: $F_A = C_A v$ (concentration × volumetric flow rate). [Lecture 2.pdf, slide 10]

## Visuals
- **General mole balance on a system volume** · process diagram [Lecture 1.pdf, slides 32–33]
  - A box labelled "System volume, V". Arrow in from the left labelled $F_{A0}$; arrow out to the right labelled $F_A$; inside the box, $G_A$ (generation).
  - Under it, the word equation "In − Out + Generation = Accumulation", with each word lined up over its term in $F_{A0} - F_A + \int r_A\,dV = dN_A/dt$, and units "mole/time" under each term.
  - Highlight: this one equation is the parent of all four reactor equations.
- **The four ideal reactors and how the GMBE simplifies** · table-as-picture with small reactor icons [Lecture 1.pdf, slides 34–39; Lecture 3.pdf, slide 9]
  - Four columns (Batch, CSTR, PFR, PBR), each with a small sketch: closed stirred tank; stirred tank with inlet and outlet; empty tube; tube filled with pellets.
  - Rows: "In/out flows?", "Steady state?", "Well mixed?", "Differential", "Algebraic", "Integral".
  - Batch: no flows, not steady, well mixed, $dN_A/dt = r_AV$, —, $t=\int_{N_A}^{N_{A0}} dN_A/(-r_AV)$.
  - CSTR: flows, steady, well mixed, —, $V=(F_{A0}-F_A)/(-r_A)$, —.
  - PFR: flows, steady, not mixed axially, $dF_A/dV=r_A$, —, $V=\int_{F_{A0}}^{F_A} dF_A/r_A$.
  - PBR: same as PFR with $W$ and $r_A'$.
  - Highlight which terms of the GMBE are struck out in each column (e.g. cross out $F_{A0}$ and $F_A$ for batch, $dN_A/dt$ for the three flow reactors).
- **PBR differential slice** · cross-section [Lecture 1.pdf, slide 37]
  - A tube with pellets. Mark two planes at $W$ and $W+\Delta W$. Arrow in at the first plane, labelled $F_A(W)$; arrow out at the second, labelled $F_A(W+\Delta W)$; generation in the slice labelled $r_A'\Delta W$.
  - Show the limit $\Delta W \to 0$ turning the slice balance into $dF_A/dW = r_A'$. The same picture with $V$, $\Delta V$ and $r_A$ gives the PFR. [Lecture 1.pdf, slide 36]
- **Concept quiz: where is what zero or constant?** · table-as-picture with three toggles per question [Lecture 3.pdf, slides 4–6]
  - Three questions from the slides: "$r_A$ is constant (in space) in…", "$F_A$ is zero in…", "$dN_A/dt$ is not zero in…", each with options Batch / CSTR / PFR.
  - Answers follow from the reactor assumptions on [Lecture 1.pdf, slides 34–36]: $r_A$ is uniform in space in the well-mixed reactors (batch, CSTR) and varies along the PFR; $F_A$ is zero only in the batch; $dN_A/dt \neq 0$ only in the batch.
  - The slides pose these as questions without printing answers.
- **Interactive plot**: none. These slides have no numerical example to parameterise it; the first numerical sizing appears on 02-design-equations-conversion.

## Equations

### General mole balance (GMBE)
$$F_{A0} - F_A + \int^V r_A\,dV = \frac{dN_A}{dt}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $F_{A0}$ | molar flow rate of A in | mol/s |
| $F_A$ | molar flow rate of A out | mol/s |
| $r_A$ | rate of formation of A per unit volume (negative for a reactant) | mol/(dm³·s) |
| $V$ | system volume | dm³ |
| $N_A$ | moles of A in the system | mol |
| $t$ | time | s |
Valid for any system volume; the integral is needed when $r_A$ varies in space. [Lecture 1.pdf, slides 32–33]

### Batch reactor
$$\frac{dN_A}{dt} = r_AV \qquad\Longleftrightarrow\qquad t = \int_{N_A}^{N_{A0}} \frac{dN_A}{-r_AV}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $N_{A0}$ | initial moles of A | mol |
| $N_A$ | moles of A at time $t$ | mol |
| $V$ | reactor volume | dm³ |
Assumptions: no flows in or out ($F_{A0}=F_A=0$); well mixed, so $\int r_A\,dV = r_AV$. [Lecture 1.pdf, slides 34, 39]
Lecture 2 and Lecture 3 write the same balance as $\frac{dN_A}{V\,dt} = r_A$. [Lecture 2.pdf, slide 5; Lecture 3.pdf, slide 9]

### CSTR
$$V = \frac{F_{A0} - F_A}{-r_A}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $V$ | CSTR volume | dm³ |
| $-r_A$ | rate of disappearance of A, evaluated at the **exit** conditions | mol/(dm³·s) |
Assumptions: steady state ($dN_A/dt=0$); perfectly mixed, so the rate is the same everywhere in the tank. [Lecture 1.pdf, slides 35, 39]

### PFR
$$\frac{dF_A}{dV} = r_A \qquad\Longleftrightarrow\qquad V = \int_{F_{A0}}^{F_A}\frac{dF_A}{r_A}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $V$ | reactor volume from the inlet | dm³ |
| $F_A$ | molar flow rate of A at position $V$ | mol/s |
Assumptions: steady state; no radial variation, so composition changes only along the axis. [Lecture 1.pdf, slides 36, 39]

### PBR
$$\frac{dF_A}{dW} = r_A' \qquad\Longleftrightarrow\qquad W = \int_{F_{A0}}^{F_A}\frac{dF_A}{r_A'}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $W$ | catalyst weight from the inlet | g (or kg) cat |
| $r_A'$ | rate of formation of A per mass of catalyst | mol/(g$_\text{cat}$·s) |
Assumptions: steady state; balanced on catalyst mass instead of volume. $W$ is the catalyst weight needed to reduce $F_{A0}$ to $F_A$. [Lecture 1.pdf, slides 37–38; Lecture 3.pdf, slide 9]

### Molar flow rate
$$F_A = C_A\,v$$
| Symbol | Meaning | Unit |
|---|---|---|
| $C_A$ | concentration of A | mol/dm³ |
| $v$ | volumetric flow rate | dm³/s |
Links the flow balances to concentrations. [Lecture 2.pdf, slide 10] The course also writes the volumetric flow as $\Phi_V$, e.g. $F_A = C_A\Phi_V$. [Lecture 3.pdf, slide 11]

## Worked example
**Derive the CSTR and PFR design equations from the general mole balance** [Lecture 1.pdf, slides 33, 35–36]
1. Start from the GMBE on species A: $F_{A0} - F_A + \int r_A\,dV = dN_A/dt$. [slide 33]
2. **CSTR**, steady state: set $dN_A/dt = 0$. [slide 35]
3. Perfect mixing means $r_A$ is the same everywhere in the tank, so $\int r_A\,dV = r_AV$.
4. The balance is now $F_{A0} - F_A + r_AV = 0$. Solve for $V$: $V = \dfrac{F_{A0}-F_A}{-r_A}$. [slide 35]
5. **PFR**, steady state: again $dN_A/dt = 0$, giving $F_{A0} - F_A + \int r_A\,dV = 0$. [slide 36]
6. In a PFR, $r_A$ changes along the tube, so the integral cannot be pulled out. Differentiate with respect to $V$ (equivalently, balance a slice $\Delta V$ and let $\Delta V\to 0$): $F_{A0}$ is constant, so $-\dfrac{dF_A}{dV} + r_A = 0$.
7. Result: $\dfrac{dF_A}{dV} = r_A$. Separate and integrate for the volume: $V = \int_{F_{A0}}^{F_A} dF_A/r_A$. [slides 36, 39]

## Faded example
**Derive the PBR design equation on a catalyst-weight basis** [Lecture 1.pdf, slides 37–38]
1. Take a slice of the bed between catalyst weight $W$ and $W + \Delta W$. Flow in: $F_A(W)$. Flow out: $F_A(W+\Delta W)$. Generation: $r_A'\Delta W$. [slide 37]
2. **(try)** Write the mole balance on the slice.
   → $F_A(W) - F_A(W+\Delta W) + r_A'\Delta W = dN_A/dt$ [slide 37]
3. **(try)** Apply steady state and divide by $\Delta W$.
   → $\dfrac{F_A|_{W+\Delta W} - F_A|_W}{\Delta W} = r_A'$
4. **(try)** Take the limit $\Delta W\to 0$.
   → $\dfrac{dF_A}{dW} = r_A'$ [slide 38]
5. Integrate to get the catalyst weight needed to go from $F_{A0}$ to $F_A$: $W = \int_{F_{A0}}^{F_A} dF_A/r_A'$. [slide 38]

## Exam traps
- **$dC_A/dt$ is not the rate**: it equals $r_A$ only in a constant-volume batch. In flow reactors, or if the volume changes, you must go through the mole balance. [Lecture 1.pdf, slide 30]
- **Forgetting $V$ in the batch balance**: it is $dN_A/dt = r_AV$, not $dN_A/dt = r_A$. The lectures also write it as $dN_A/(V\,dt) = r_A$. [Lecture 1.pdf, slide 34; Lecture 2.pdf, slide 5]
- **Sign of the rate**: $r_A$ (formation) is negative for a reactant, so the CSTR and the integral forms carry $-r_A$ in the denominator to give a positive volume. [Lecture 1.pdf, slides 29, 35]
- **CSTR rate evaluated at the wrong conditions**: perfect mixing means the rate in the tank equals the rate at the outlet, not the inlet. (This follows from "well mixed" on [Lecture 1.pdf, slides 34–35].)
- **PBR uses $W$ and $r_A'$, not $V$ and $r_A$**: mixing the two bases gives answers off by the catalyst density. [Lecture 1.pdf, slides 30, 37–38]
- **The rate law does not depend on the reactor**: $-r_A = kC_A$ is the same in a batch, CSTR or PFR; only the mole balance changes. [Lecture 1.pdf, slide 31]
- **$F_A$ vs $F_{A0}$ in the PFR balance written in conversion**: the course form is $F_{A0}\,dX/dV = -r_A$ [Lecture 3.pdf, slide 10]. The H2025 multiple-choice question prints $F_A\,dX/dV = -r_A$, and the solution marks it correct [2025H Exam.pdf, p. 5, Q4; 2025H Exam solution.pdf, p. 10]. In terms of flows the correct form is $dF_A/dV = r_A$. Use the lecture form in written answers.

## Past exam tasks
- H2025 P6 Q4: identify the differential mole balance of a PFR (multiple choice). [2025H Exam.pdf, p. 5]
- H2017 P4.4: derive the conversion profile in a PBR with mass transfer, starting from the mass balance; explain symbols and list assumptions. (Main treatment on 28-mass-transfer-packed-bed.) [2017H Exam  DEC.pdf, pp. 5–6]
- H2024 2(f): use a mole balance to calculate the catalyst mass for 80 % conversion in an isothermal PBR. (Main treatment on 28-mass-transfer-packed-bed.) [2024H Exam.pdf, p. 17]
- Every exam from H2016 to H2025 has a sizing task that starts from these balances (see 02-design-equations-conversion and 07-isothermal-design-algorithm).

## Test yourself
**Q:** Which term of the GMBE is zero in a batch reactor, and which is zero in a steady-state CSTR?
**A:** Batch: the flow terms, $F_{A0} = F_A = 0$. CSTR: the accumulation, $dN_A/dt = 0$. [Lecture 1.pdf, slides 34–35]

**Q:** Why can the integral $\int r_A\,dV$ be replaced by $r_AV$ in a CSTR but not in a PFR?
**A:** The CSTR is perfectly mixed, so $r_A$ is uniform in the tank. In a PFR the composition, and therefore $r_A$, changes along the tube, so you must balance a differential slice. [Lecture 1.pdf, slides 34–36]

**Q:** Write the PFR design equation in differential and in integral form, in terms of $F_A$.
**A:** $\dfrac{dF_A}{dV} = r_A$ and $V = \int_{F_{A0}}^{F_A} \dfrac{dF_A}{r_A}$. [Lecture 1.pdf, slide 39]

**Q:** For a catalytic reaction in a packed bed, what replaces $V$ and $r_A$ in the PFR equation?
**A:** The catalyst weight $W$ and the rate per mass of catalyst $r_A'$: $dF_A/dW = r_A'$. [Lecture 1.pdf, slides 30, 38]

**Q:** The equation $F_{A0}\,dX/dV = -r_A$ is the design equation for which reactor: batch, CSTR or PFR?
**A:** PFR. Its integral form is $V = F_{A0}\int_0^X dX/(-r_A)$. [Lecture 3.pdf, slides 8, 10]

## Sources
- [Lecture 1.pdf, slides 22, 26–39]
- [Lecture 2.pdf, slides 4–5, 10]
- [Lecture 3.pdf, slides 2–11]
- [Lecture 14.pdf, slides 4–6]
- [2025H Exam.pdf, p. 5 (P6 Q4)]
- [2025H Exam solution.pdf, p. 10 (P6 Q4)]
- [2017H Exam  DEC.pdf, pp. 5–6 (P4.4)]
- [2024H Exam.pdf, p. 17 (P2 f)]
