h) CSTR followed by PFR.

- On click, highlight (b) and (d) in green with the solution text: "the concentration of B keeps low in order to have high selectivity of R".
- **Interactive plot**: none.
  > GAP: the Polymath parameters ($C_{A0}$, $C_{B0}$, $V_0$, $v_0$, $k$) behind the plot on Lecture 10, slide 42 are not given in the files, so there is no course-sourced value set to drive a slider.

## Equations

### Volume

$$\frac{dV}{dt} = \varphi_v\quad\Rightarrow\quad V = V_0 + \varphi_vt$$
| Symbol | Meaning | Unit |
|---|---|---|
| $V_0$ | initial liquid volume | dm³ |
| $\varphi_v$ ($v_0$) | volumetric feed rate of B | dm³/s |
| $t$ | time | s |
Constant density. [Lecture 10.pdf, slide 34]

### Mole balance on A (not fed)

$$\frac{dN_A}{dt} = r_AV\quad\Rightarrow\quad \frac{dC_A}{dt} = r_A - \frac{\varphi_vC_A}{V}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $C_A$ | concentration of A in the tank | mol/dm³ |
| $r_A$ | rate of formation of A | mol/(dm³·s) |
From $\frac{dN_A}{dt} = V\frac{dC_A}{dt} + C_A\frac{dV}{dt}$. [Lecture 10.pdf, slide 35]

### Mole balance on B (fed)

$$\frac{dN_B}{dt} = F_{B0} + r_BV\quad\Rightarrow\quad \frac{dC_B}{dt} = r_B + \frac{(C_{B0} - C_B)\varphi_v}{V}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $F_{B0}$ | molar feed of B, $C_{B0}\varphi_v$ | mol/s |
| $C_{B0}$ | concentration of B in the feed | mol/dm³ |
[Lecture 10.pdf, slide 36]

### Products C and D

$$\frac{dC_C}{dt} = r_C - \frac{\varphi_vC_C}{V},\qquad \frac{dC_D}{dt} = r_D - \frac{\varphi_vC_D}{V}$$
[Lecture 10.pdf, slide 37]

### Rate law and stoichiometry for $A + B \to C + D$

$$-r_A = kC_AC_B,\qquad \frac{-r_A}{1} = \frac{-r_B}{1} = \frac{r_C}{1} = \frac{r_D}{1},\qquad X = \frac{N_{A0} - N_A}{N_{A0}} = \frac{C_{A0}V_0 - C_AV}{C_{A0}V_0}$$
Parameters needed: $C_{A0}$, $V_0$, $v_0$, $k$, $C_{B0}$. [Lecture 10.pdf, slide 38]

### Variable density with a gas product leaving

$$\frac{dV}{dt} = \varphi_v - \frac{r_{CO_2}V\cdot MW_{CO_2}}{\rho},\qquad 0 = r_{CO_2}V - F_{CO_2}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $MW_{CO_2}$ | molar mass of the escaping gas | g/mol |
| $\rho$ | liquid density | g/dm³ |
For $A + B \to C + D + CO_2$. [Lecture 10.pdf, slides 39–41]

## Worked example

**Derive the semibatch balances for $A + B \to C + D$ with B fed to A** [Lecture 10.pdf, slides 34–38]

1. **Overall mass balance**: $\dot m_\text{in} = dm/dt$ with $\dot m = \rho\varphi_v$ and $m = \rho V$. At constant density, $dV/dt = \varphi_v$, so $V = V_0 + \varphi_vt$. [slide 34]
2. **Species A**: in − out + gen = acc gives $0 - 0 + r_AV = dN_A/dt$. [slide 35]
3. Expand $\dfrac{dN_A}{dt} = \dfrac{d(C_AV)}{dt} = V\dfrac{dC_A}{dt} + C_A\dfrac{dV}{dt} = V\dfrac{dC_A}{dt} + C_A\varphi_v$. [slide 35]
4. Divide by $V$: $\dfrac{dC_A}{dt} = r_A - \dfrac{\varphi_vC_A}{V}$. The second term is pure dilution. [slide 35]
5. **Species B**: $F_{B0} - 0 + r_BV = dN_B/dt$ with $F_{B0} = C_{B0}\varphi_v$. Expanding the same way: $\dfrac{dC_B}{dt} = r_B + \dfrac{(C_{B0} - C_B)\varphi_v}{V}$. [slide 36]
6. **C and D** (not fed): same form as A, $\dfrac{dC_j}{dt} = r_j - \dfrac{\varphi_vC_j}{V}$. [slide 37]
7. **Rate law**: $-r_A = kC_AC_B$; relative rates give $r_B = r_A$, $r_C = r_D = -r_A$. [slide 38]
8. **Conversion**: $X = (N_{A0} - N_A)/N_{A0}$ with $N_{A0} = C_{A0}V_0$ and $N_A = C_AV$. [slide 38]
9. Solve equations 1–5 (four concentrations and $V$) simultaneously with an ODE solver. This gives curves like those on slide 42: $C_A$ falls from its initial value, and $C_B$ builds up as A runs out. [slides 37, 42]

## Faded example

**H2018 P5: which reactor schemes favour R in $A + B \to R$, $R + B \to S$?** [2018H Exam problem DEC.pdf; 2018H Solution DEC.pdf, pp. 7–8]

1. Both reactions are elementary and liquid-phase. R is desired; S forms when R meets B.
2. **(try)** Which concentration should be kept low, and why?
   → $C_B$. The undesired reaction $R + B \to S$ needs B, and it competes for B against the main reaction.
3. **(try)** Which of the eight schemes keep $C_B$ low throughout?
   → (b), a PFR with B fed gradually along the side, and (d), a semibatch with A in the tank and B dripped in.
4. **(try)** Why is (f), semibatch with B in the tank and A fed, the wrong way round?
   → The tank is then full of B the whole time, so any R formed meets plenty of B and goes on to S.
5. Official answer: (b) and (d), "in both cases, the concentration of B keeps low in order to have high selectivity of R". [2018H Solution DEC.pdf, p. 8]

## Exam traps

- **Do not use the batch equation $dC_A/dt = r_A$**: in a semibatch the volume changes, so a dilution term $-\varphi_vC_A/V$ appears. [Lecture 10.pdf, slide 35]
- **Write the balance in moles first**: $dN_A/dt = r_AV$ is always right; the concentration form only follows after expanding $d(C_AV)/dt$. [Lecture 10.pdf, slides 35–36]
- **Conversion is based on the initial charge**: $X = (N_{A0} - N_A)/N_{A0}$, not on concentrations, because $V$ changes. [Lecture 10.pdf, slide 38]
- **Which reactant goes in the tank**: the reactant you want to keep at low concentration is the one you _feed_. In H2018 that is B, so B is fed and A charged, i.e. option (d) and not (f). [2018H Solution DEC.pdf, p. 8]
- **Escaping gas**: if a product leaves as gas, it has no accumulation term, and $dV/dt$ is reduced by its mass loss. [Lecture 10.pdf, slides 39–40]

## Past exam tasks

- H2018 P5: choose the best scheme for the series-parallel reactions $A + B \to R$, $R + B \to S$ among PFR, side-fed PFR, CSTR, two semibatch layouts, batch, 2 CSTRs and CSTR+PFR (answer: b and d). [2018H Exam problem DEC.pdf; 2018H Solution DEC.pdf, pp. 7–8]

## Test yourself

**Q:** Write the concentration balance for a species that is fed, and identify the dilution and feed terms.
**A:** $\dfrac{dC_B}{dt} = r_B + \dfrac{(C_{B0} - C_B)\varphi_v}{V}$. The $C_{B0}\varphi_v/V$ part is the feed and the $-C_B\varphi_v/V$ part is dilution. [Lecture 10.pdf, slide 36]

**Q:** With no reaction at all, what happens to $C_A$ in a semibatch where only B is fed?
**A:** It falls by dilution alone: $dC_A/dt = -\varphi_vC_A/V$. Since $V = V_0 + \varphi_vt$, $C_A = C_{A0}V_0/V$. (Follows from [Lecture 10.pdf, slides 34–35] with $r_A = 0$.)

**Q:** Why are semibatch reactors used to maximise selectivity?
**A:** Feeding one reactant slowly keeps its concentration low, which suppresses side reactions that depend on it. [Lecture 10.pdf, slide 32; 2018H Solution DEC.pdf, p. 8]

**Q:** In the CO₂-releasing example, why is the CO₂ balance written as $0 = r_{CO_2}V - F_{CO_2}$?
**A:** The CO₂ leaves the liquid as fast as it is formed, so it does not accumulate. [Lecture 10.pdf, slide 39]

## Sources

- [Lecture 10.pdf, slides 32–42]
- [Lecture 5.pdf, slide 9]
- [2018H Exam problem DEC.pdf, Problem 5]
- [2018H Solution DEC.pdf, pp. 7–8]---
  slug: 09-semibatch-reactors
  title: Semibatch reactors
  topic: isothermal-design
  exam_weight: low
  exam_weight_note: "1 of 8 exams, and only as an answer option (H2018 P5: semibatch with B fed slowly to A)"
  builds_on: [01-mole-balances-ideal-reactors, 05-stoichiometry-tables, 07-isothermal-design-algorithm]
  used_in: [13-selectivity-parallel-series]
  sources: ["Lecture 10.pdf", "Lecture 5.pdf", "2018H Exam problem DEC.pdf", "2018H Solution DEC.pdf"]

---

## Pretest

**Q:** In a semibatch reactor where B is fed to a tank initially containing A, which reactant is limiting?
**A:** A, the reactant that starts in the reactor is always the limiting reactant. [Lecture 10.pdf, slide 32]

**Q:** How does the liquid volume change with time if B is fed at constant volumetric flow $\varphi_v$ (constant density)?
**A:** Linearly: $V = V_0 + \varphi_v t$. [Lecture 10.pdf, slide 34; Lecture 5.pdf, slide 9]

**Q:** What are semibatch reactors especially good for?
**A:** Maximising selectivity in liquid-phase reactions. [Lecture 10.pdf, slide 32]

## Mental model

A semibatch reactor starts as a batch of A, and B is trickled in over time. Because B is added slowly, its concentration in the tank stays low. This is useful when a side reaction that also consumes B would otherwise steal product. [Lecture 10.pdf, slide 32; 2018H Solution DEC.pdf, p. 8] The price is that the volume grows. The mole balance therefore has to account for both reaction and dilution: $d(C_AV)/dt$ splits into $V\,dC_A/dt$ and $C_A\,dV/dt$. [Lecture 10.pdf, slides 34–35] For A, which is not fed, dilution alone lowers $C_A$ even without reaction. For B, the feed term $(C_{B0} - C_B)\varphi_v/V$ pushes $C_B$ up towards the feed concentration. [Lecture 10.pdf, slides 35–37] The result is a set of coupled ODEs in time, solved numerically just like a multiple-reaction PFR. [Lecture 10.pdf, slides 37–42]

## Concepts and definitions

- **Semibatch reactor**: one reactant (A) charged at $t = 0$; another (B) fed continuously; nothing leaves; liquid level and volume increase. [Lecture 10.pdf, slide 33]
- **Limiting reactant**: the reactant that starts in the reactor. [Lecture 10.pdf, slide 32]
- **Overall mass balance (constant density)**: $\dot m = \varphi_v\rho$, $m = \rho V$, so $dV/dt = \varphi_v$. [Lecture 10.pdf, slide 34]
- **Conversion in a semibatch**: $X = \dfrac{N_{A0} - N_A}{N_{A0}}$ with $N_{A0} = C_{A0}V_0$ and $N_A = C_AV$. [Lecture 10.pdf, slide 38]
- **Semibatch with gas product leaving**: when a product (e.g. CO₂) leaves the liquid, its accumulation is set to zero ($0 = r_{CO_2}V - F_{CO_2}$), and the mass balance loses the mass of the escaping gas. [Lecture 10.pdf, slides 39–40]

## Visuals

- **Semibatch reactor** · process diagram [Lecture 10.pdf, slide 33]
  - An open tank holding liquid A with a wavy surface labelled "Initial V". A feed pipe from the upper left enters the top, labelled "B, $v_0$, $\dot m$". No outlet.
  - Annotation: "Liquid level and volume increase", with an upward arrow on the liquid level. Reaction "A + B → C + D" above.
  - Optional animation: the liquid level rising linearly with $t$.
- **Polymath result: $C_A$ and $C_B$ vs time** · plot [Lecture 10.pdf, slide 42]
  - x-axis: time $t$ (hours), 0–400. y-axis: concentration (mol/dm³), 0–2.5.
  - $C_A$: starts at 1.0 and decays smoothly to ≈ 0 by about 200 h. $C_B$: starts at 0 and rises with decreasing slope towards about 2.1 at 400 h.
  - Caption from the plot: "Irreversible Rxn, Semibatch Reactor".
  - Highlight: $C_B$ stays low while A is still present (early times), which is the selectivity argument.
- **H2018 P5: reactor schemes for $A + B \to R$, $R + B \to S$** · process diagram grid [2018H Solution DEC.pdf, p. 7]
  - Eight small flowsheets: (a) PFR, A and B both at the inlet; (b) PFR, A at the inlet and B fed at several points along the side; (c) CSTR with A and B fed; (d) semibatch, A in the tank, B dripped in; (e) batch, A and B mixed at $t = 0$; (f) semibatch, B in the tank, A dripped in; (g) two CSTRs in series, B into the first, A split to both; (
