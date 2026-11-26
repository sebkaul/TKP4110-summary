-s length. [Lecture 9.pdf, slides 21, 23]

- **$t_\text{opt}$ / $\tau_\text{max}$**: the time (batch, PFR) or space time (CSTR) that maximises $C_B$ in $A \to B \to C$. [Lecture 9.pdf, slides 28, 33]

## Visuals

- **Concentration profiles for $A \to B \to C$** · curve sketch / plot [Lecture 9.pdf, slides 24, 28; Lecture 10.pdf, slide 4]
  - x-axis: $t$ (or $\tau$). y-axis: $C_i$.
  - $C_A$ decays exponentially from $C_{A0}$; $C_B$ rises from 0 to a maximum at $t_\text{opt}$, then falls; $C_C$ rises in an S-shape towards $C_{A0}$.
  - Vertical dashed line at $t_\text{opt}$ labelled "stop here for maximum B".
- **Selectivity vs temperature** · curve sketch, two panels [Lecture 9.pdf, slide 20]
  - Left, "Case 3: $E_D > E_U$": $S_{D/U}$ rising with $T$ (K), convex upward. Right, "Case 4: $E_D < E_U$": $S_{D/U}$ falling with $T$.
  - Formula above: $S_{D/U} = \frac{A_1}{A_2}e^{-(E_D - E_U)/RT}C_A^{\alpha_1 - \alpha_2}$.
- **Reactor selection for A + B** · process diagram grid [Lecture 9.pdf, slide 22]
  - Nine small sketches: 1 batch (A+B); 2 CSTR (A and B fed); 3 PBR (A and B at inlet); 3 (second panel) semibatch with A fed into B; 4 semibatch with B fed into A; 5 CSTR with A and B fed, D out; 6 CSTR with recycle; 7 CSTRs in series with B fed to every tank; 8 PBR with multiple inlets of B along the side; 9 PBR with recycle.
  - Key printed on the slide: "1): 3; 2): 4+8; 3): 6+4; 4) 7".
    > GAP: the slide does not state which concentration cases the numbers 1)–4) refer to, so the site should show the key as printed without a case mapping. [Lecture 9.pdf, slide 22] (The two-reactant example on slides 21 and 23, high $C_A$ and low $C_B$, gives semibatch with B fed and a PFR with B fed along its length, which matches key 2) "4+8".)
- **Interactive plot**: $C_A$, $C_B$, $C_C$ vs $\tau$ for $A \to B \to C$ in a PFR (or batch) and a CSTR on the same axes. Sliders: $k_1$ and $k_2$, each from 0.05 to 2 (time⁻¹), with $C_{A0} = 1$ (normalised). Mark $t_\text{opt} = \frac{1}{k_2 - k_1}\ln\frac{k_2}{k_1}$ (PFR) and $\tau_\text{max} = 1/\sqrt{k_1k_2}$ (CSTR) and print both $C_{B,\max}$ values.
  > GAP: the series-reaction slides give no numerical $k$ values; the plot uses normalised concentrations. [Lecture 9.pdf, slides 27–34]

## Equations

### Selectivity and yield

$$S_{D/U} = \frac{r_D}{r_U},\quad \tilde S_{D/U} = \frac{F_D}{F_U},\quad Y_D = \frac{r_D}{-r_A},\quad \tilde Y_D = \frac{F_D}{F_{A0} - F_A}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $r_D$, $r_U$ | formation rates of D and U | mol/(dm³·s) |
| $F_D$, $F_U$ | exit molar flows of D and U | mol/s |
[Lecture 9.pdf, slide 12]

### Parallel reactions, power law

$$S_{D/U} = \frac{r_D}{r_U} = \frac{k_DC_A^{\alpha_1}}{k_UC_A^{\alpha_2}} = \frac{k_D}{k_U}C_A^{\alpha_1 - \alpha_2} = \frac{A_1}{A_2}e^{-(E_D - E_U)/RT}C_A^{\alpha_1 - \alpha_2}$$
$$-r_A = k_DC_A^{\alpha_1} + k_UC_A^{\alpha_2}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $\alpha_1$, $\alpha_2$ | orders of the desired and undesired reactions | – |
| $E_D$, $E_U$ | activation energies | J/mol |
| $A_1$, $A_2$ | pre-exponential factors | order-dependent |
[Lecture 9.pdf, slides 17–20]

### Batch (or PFR with $t \to \tau$) series $A \xrightarrow{k_1} B \xrightarrow{k_2} C$

$$C_A = C_{A0}e^{-k_1t},\qquad C_B = \frac{k_1C_{A0}}{k_2 - k_1}\left(e^{-k_1t} - e^{-k_2t}\right),\qquad C_C = \frac{C_{A0}}{k_2 - k_1}\left[k_2\left(1 - e^{-k_1t}\right) - k_1\left(1 - e^{-k_2t}\right)\right]$$
$$t_\text{opt} = \frac{1}{k_2 - k_1}\ln\frac{k_2}{k_1},\qquad C_{B,\max} = C_{A0}\left(\frac{k_1}{k_2}\right)^{\frac{k_2}{k_2 - k_1}}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $k_1$, $k_2$ | first-order rate constants | s⁻¹ |
For the PFR, replace $t$ with $\tau$. [Lecture 9.pdf, slides 26–28, 34; Lecture 10.pdf, slide 5] ($C_{B,\max}$ in this compact form is obtained by inserting $t_\text{opt}$ into $C_B$; slide 28 prints the expression in an equivalent expanded form.)

### CSTR series

$$C_A = \frac{C_{A0}}{1 + k_1\tau},\qquad C_B = \frac{k_1C_{A0}\tau}{(1 + k_1\tau)(1 + k_2\tau)},\qquad \tau_\text{max} = \frac{1}{\sqrt{k_1k_2}},\qquad C_{B,\max} = \frac{C_{A0}\,k_1/\sqrt{k_1k_2}}{\left(1 + \sqrt{k_1/k_2}\right)\left(1 + \sqrt{k_2/k_1}\right)}$$
($C_{B,\max}$ follows from inserting $\tau_\text{max}$ into $C_B$; slides 33 and 9 print it in a rearranged form.) [Lecture 9.pdf, slides 30–33; Lecture 10.pdf, slides 6–9]

## Worked example

**Batch series reaction $A \to B \to C$: concentration of B and the optimal stopping time** [Lecture 9.pdf, slides 24–28]

1. **Mole balances** (constant volume): $\dfrac{dC_A}{dt} = r_A$, $\dfrac{dC_B}{dt} = r_B$, $\dfrac{dC_C}{dt} = r_C$. [slide 24]
2. **Rate laws**: $-r_{1A} = k_1C_A$, $-r_{2B} = k_2C_B$. **Relative rates**: $r_{1A}/(-1) = r_{1B}/1$ and $r_{2B}/(-1) = r_{2C}/1$. [slide 25]
3. **Net rates**: $r_A = r_{1A} = -k_1C_A$; $r_B = r_{1B} + r_{2B} = k_1C_A - k_2C_B$. [slides 25–26]
4. **Species A**: $-\dfrac{dC_A}{dt} = k_1C_A$, so $C_A = C_{A0}e^{-k_1t}$. [slide 26]
5. **Species B**: $\dfrac{dC_B}{dt} + k_2C_B = k_1C_{A0}e^{-k_1t}$, a linear first-order ODE. Solve with an integrating factor and $C_B(0) = 0$: $C_B = \dfrac{k_1C_{A0}}{k_2 - k_1}\left(e^{-k_1t} - e^{-k_2t}\right)$. [slides 26–27]
6. **Species C**: $C_C = C_{A0} - C_A - C_B$. [slide 27]
7. **Maximum B**: set $dC_B/dt = 0$, so $k_1e^{-k_1t} = k_2e^{-k_2t}$, which gives $t_\text{opt} = \dfrac{1}{k_2 - k_1}\ln\dfrac{k_2}{k_1}$. [slide 28]

## Faded example

**CSTR series reaction $A \to B \to C$: optimal space time** [Lecture 9.pdf, slides 30–33]

1. **Mole balances** (constant $\varphi_v$): A: $C_{A0} - C_A + r_A\tau = 0$. B (none in the feed): $-C_B + r_B\tau = 0$. [slide 30]
2. **Net rates**: $r_A = -k_1C_A$; $r_B = k_1C_A - k_2C_B$. [slide 31]
3. **(try)** Solve for $C_A$.
   → $C_A = \dfrac{C_{A0}}{1 + k_1\tau}$. [slide 32]
4. **(try)** Solve for $C_B$.
   → $-C_B + (k_1C_A - k_2C_B)\tau = 0$ gives $C_B = \dfrac{k_1C_A\tau}{1 + k_2\tau} = \dfrac{k_1C_{A0}\tau}{(1 + k_1\tau)(1 + k_2\tau)}$. [slide 32]
5. **(try)** Differentiate with respect to $\tau$ and set to zero.
   → $\tau_\text{max} = \dfrac{1}{\sqrt{k_1k_2}}$. [slide 33]
6. Insert to get $C_{B,\max}$ (formula above). [slide 33]

## Exam traps

- **No conversion with multiple reactions**: write balances in $F_j$ or $N_j$ for every species. [Lecture 9.pdf, slide 11]
- **Instantaneous vs overall**: $S_{D/U} = r_D/r_U$ is local; $\tilde S_{D/U} = F_D/F_U$ is for the reactor exit. They are equal only in a CSTR (uniform composition). [Lecture 9.pdf, slide 12] (The CSTR equality follows from the CSTR balance $F_j = r_jV$ for products not in the feed.)
- **Typo on Lecture 9, slide 34**: the PFR expression reads $\exp(k_2\tau)$; it must be $\exp(-k_2\tau)$, as in the batch result on slide 27 and on [Lecture 10.pdf, slide 5].
- **Time scale for PFR vs batch**: in a batch, $t$ is the operation time; in a PFR, $\tau$ is the residence time (space time). [Lecture 10.pdf, slide 5 (quiz)]
- **Temperature also changes selectivity**: if the activation energies differ, temperature moves $S_{D/U}$ even when the concentration orders are equal. Check both levers. [Lecture 9.pdf, slide 20]
- **Keep the _feed_ reactant low in a semibatch**: to keep B low, feed B to a tank of A (H2018 option d), not the reverse. [2018H Solution DEC.pdf, p. 8]
- **Rate constants defined on different species**: Lecture 10 shows four candidate forms of $r_A$ for $2A \rightleftharpoons B$ depending on whether $k$ is defined on A or B. Convert with the relative rates before writing net rates. [Lecture 10.pdf, slides 10–11]

## Past exam tasks

- H2018 P5: best reactor scheme for $A + B \to R$, $R + B \to S$ (keep $C_B$ low: side-fed PFR or semibatch with B fed). [2018H Exam problem DEC.pdf; 2018H Solution DEC.pdf, pp. 7–8]
- H2020 P3.3: expression for the selectivity of ethylene (vs CO) from a PSSH-derived radical mechanism. [2020H Exam_EngBokmålNynorsk.pdf, p. 2]
- Exercise 4 P1: most convenient conditions and reactor for maximum $S_{D/U_1}$ with $r_D = 900e^{-2000/T}C_A^{0.5}C_C$ and $r_{U1} = 10e^{-300/T}C_AC_C$. > GAP: no solution for Exercise 4 in the files. [TKP4110 Exercise 4 2026.pdf]

## Test yourself

**Q:** Exercise 4 P1: what conditions maximise $S_{D/U_1}$?
**A:** $S = 90\,e^{-1700/T}C_A^{-0.5}$; $C_C$ cancels. So use high $T$ (since $E_D > E_U$) and low $C_A$: e.g. a CSTR (or a recycle reactor) with diluted A. (Derived here from [Lecture 9.pdf, slides 17–20]; no solution in the files.) [TKP4110 Exercise 4 2026.pdf]

**Q:** For $2A + B \to D$ ($r_D = k_1C_A^2C_B$) and $A + 2B \to U$ ($r_U = k_2C_AC_B^2$), what is $S_{D/U}$, and which reactors are suggested?
**A:** $S_{D/U} = \frac{k_1}{k_2}\frac{C_A}{C_B}$: high $C_A$, low $C_B$. A semibatch with B fed continuously, or a PFR/membrane reactor with B fed along the length. [Lecture 9.pdf, slides 21, 23]

**Q:** Derive $t_\text{opt}$ for the batch series reaction.
**A:** $dC_B/dt = 0$ gives $k_1e^{-k_1t} = k_2e^{-k_2t}$, so $t_\text{opt} = \frac{1}{k_2 - k_1}\ln\frac{k_2}{k_1}$. [Lecture 9.pdf, slide 28]

**Q:** What is $\tau_\text{max}$ for $A \to B \to C$ in a CSTR?
**A:** $\tau_\text{max} = 1/\sqrt{k_1k_2}$. [Lecture 9.pdf, slide 33]

**Q:** In the gas phase, how do you keep $C_A$ low to favour a lower-order desired reaction?
**A:** Add inerts and run at low pressure. [Lecture 9.pdf, slide 19]

## Sources

- [Lecture 9.pdf, slides 11–34]
- [Lecture 10.pdf, slides 4–11]
- [TKP4110 Exercise 4 2026.pdf]
- [2018H Exam problem DEC.pdf, P5]; [2018H Solution DEC.pdf, pp. 7–8]
- [2020H Exam_EngBokmålNynorsk.pdf, p. 2]--
  slug: 13-selectivity-parallel-series
  title: Selectivity and yield; parallel and series reactions
  topic: multiple-reactions
  exam_weight: low
  exam_weight_note: "2 of 8 exams (H2018 P5 reactor choice for series-parallel; H2020 P3.3 ethylene selectivity)"
  builds_on: [07-isothermal-design-algorithm, 09-semibatch-reactors]
  used_in: [14-multiple-reactions-net-rates, 25-multiple-reactions-heat-effects]
  sources: ["Lecture 9.pdf", "Lecture 10.pdf", "TKP4110 Exercise 4 2026.pdf", "2018H Exam problem DEC.pdf", "2018H Solution DEC.pdf", "2020H Exam_EngBokmålNynorsk.pdf"]

---

## Pretest

**Q:** Define the instantaneous selectivity $S_{D/U}$ and the instantaneous yield $Y_D$.
**A:** $S_{D/U} = r_D/r_U$ and $Y_D = r_D/(-r_A)$. [Lecture 9.pdf, slide 12]

**Q:** For parallel reactions $A \to D$ (order $\alpha_1$) and $A \to U$ (order $\alpha_2$) with $\alpha_1 > \alpha_2$, should $C_A$ be kept high or low?
**A:** High. [Lecture 9.pdf, slide 18]

**Q:** Why can you not use conversion $X$ with multiple reactions?
**A:** With multiple reactions you must use molar flows or numbers of moles, not conversion. [Lecture 9.pdf, slide 11]

## Mental model

When A can turn into a wanted product D and an unwanted U, the reactor choice decides the split. [Lecture 9.pdf, slides 12–13] For parallel reactions, the ratio of rates is $S_{D/U} = \frac{k_1}{k_2}C_A^{\alpha_1 - \alpha_2}$. If the desired reaction has the higher order, high concentration favours it, so use a PFR or batch, no diluent, high pressure. If it has the lower order, keep $C_A$ low with a CSTR, diluent or low pressure. [Lecture 9.pdf, slides 17–19] Temperature works the same way through the activation energies: a higher $E_D$ than $E_U$ means raise $T$. [Lecture 9.pdf, slide 20] With two reactants, look at each reactant's order separately and pick a feeding scheme that keeps each one high or low as needed. [Lecture 9.pdf, slides 21–23] For series reactions $A \to B \to C$, the intermediate B first builds up and then is consumed. There is an optimal time (batch, PFR) or space time (CSTR) at which $C_B$ peaks. [Lecture 9.pdf, slides 24–34]

## Concepts and definitions

- **Four types of multiple reactions**: series ($A \to B \to C$); parallel ($A \to D$, $A \to U$); independent ($A \to B$, $C \to D$); complex ($A + B \to C + D$, $A + C \to E$). [Lecture 9.pdf, slide 11]
- **Instantaneous selectivity**: $S_{D/U} = r_D/r_U$ (formation rate of D / formation rate of U). [Lecture 9.pdf, slide 12]
- **Overall selectivity**: $\tilde S_{D/U} = F_D/F_U$ (exit molar flows). [Lecture 9.pdf, slide 12]
- **Instantaneous yield**: $Y_D = r_D/(-r_A)$. **Overall yield**: $\tilde Y_D = F_D/(F_{A0} - F_A)$. [Lecture 9.pdf, slide 12]
- **Incentive**: maximise formation of D and minimise U, which reduces separation cost and environmental load. [Lecture 9.pdf, slide 13]
- **Case 1 ($\alpha_1 > \alpha_2$, isothermal)**: keep $C_A$ as high as possible; gas phase without inerts at high pressure, liquid without diluents. [Lecture 9.pdf, slide 18]
- **Case 2 ($\alpha_1 < \alpha_2$)**: keep $C_A$ as low as possible; gas with inerts at low pressure, liquid with diluents. [Lecture 9.pdf, slide 19]
- **Case 3 ($E_D > E_U$)**: $S_{D/U}$ increases with $T$. **Case 4 ($E_D < E_U$)**: $S_{D/U}$ decreases with $T$. [Lecture 9.pdf, slide 20]
- **Two-reactant example**: for $2A + B \to D$ ($r_D = k_1C_A^2C_B$) and $A + 2B \to U$ ($r_U = k_2C_AC_B^2$), $S_{D/U} = \frac{k_1}{k_2}\frac{C_A}{C_B}$. Run at high $C_A$ and low $C_B$: a semibatch with continuous feeding of B, or a PFR/membrane reactor with B fed along it
