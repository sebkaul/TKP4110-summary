---
slug: 11-pssh-radical-mechanisms
title: Active intermediates and the pseudo-steady-state hypothesis (PSSH)
topic: mechanisms-bio
exam_weight: medium
exam_weight_note: "4 of 8 exams (H2018 P2, H2020 P3, H2023 P2, H2025 P2), always a full derivation"
builds_on: [04-rate-laws-arrhenius]
used_in: [12-michaelis-menten-inhibition, 16-lhhw-rate-determining-step]
sources: ["Lecture 8.pdf", "Lecture 14.pdf", "Lecture 3.pdf", "TKP4110 Exercise 5 2026.pdf", "2018H Exam problem DEC.pdf", "2018H Solution DEC.pdf", "2023H Exam.pdf", "2020H Exam_EngBokmålNynorsk.pdf", "2020H Solution DEC.pdf", "2025H Exam.pdf", "2025H Exam solution.pdf"]
---

## Pretest
**Q:** What is an active intermediate?
**A:** A molecule in a highly energetic and reactive state. It is short lived, disappearing virtually as fast as it is formed. [Lecture 8.pdf, slide 17]

**Q:** What does the PSSH state?
**A:** The net rate of reaction of an active intermediate is zero: $r_{A^*} = 0$. [Lecture 8.pdf, slide 17]

**Q:** If a species' concentration appears in the *denominator* of an experimental rate law, what does that suggest about the mechanism?
**A:** That species probably collides with the active intermediate (e.g. $A + A^* \to$ collision products). [Lecture 8.pdf, slide 24]

## Mental model
Many reactions that look like one overall equation actually run through short-lived intermediates: radicals, ions, or enzyme–substrate complexes. [Lecture 8.pdf, slide 19] You cannot measure their concentrations, so you need to eliminate them from the rate law. An intermediate is consumed almost as fast as it is formed, so its concentration stays tiny and nearly constant. Setting its l. Show the local slope switching from 2 (low $C_A$) to 1 (high $C_A$). Illustrative only.
  > GAP: no numerical values for $k$ or $k'$ are given in the files; use normalised axes. [Lecture 8.pdf, slides 18, 22]                                                                                                                                                                                                                                                                       slide 24]

**Q:** For $-r_A = kC_A^2/(1 + k'C_A)$, what are the apparent orders at very low and very high $C_A$?
**A:** Second order when $k'C_A \ll 1$; first order when $k'C_A \gg 1$. [Lecture 8.pdf, slide 22]

## Sources
- [Lecture 8.pdf, slides 15–24]
- [Lecture 14.pdf, slide 28]
- [Lecture 3.pdf, slide 26]
- [TKP4110 Exercise 5 2026.pdf]
- [2018H Exam problem DEC.pdf, p. 5]; [2018H Solution DEC.pdf, p. 2]
- [2023H Exam.pdf, p. 5]
- [2020H Exam_EngBokmålNynorsk.pdf, p. 2]; [2020H Solution DEC.pdf, pp. 7–8]
- [2025H Exam.pdf, p. 1]; [2025H Exam solution.pdf, p. 2]_{-2}[HBr]}$. Step 2 contributes no net rate, so $r_{HBr} = k_3[H][Br_2] = \dfrac{k_3k_2\sqrt{k_1/k_{-1}}\,[H_2][Br_2]^{3/2}}{k_{-2}[HBr]}$.

## Exam traps
- **Stoichiometric factors on intermediates**: a step that makes 2 Br contributes $2k_1[Br_2]$ to $r_{Br}$, and if $k_{-1}$ is defined on Br₂, the reverse is $-2k_{-1}[Br]^2$. The H2018 solution writes $-k_{-1}[Br]^2$ in part (c), giving $[Br] = \sqrt{2k_1[Br_2]/k_{-1}}$, but uses $\sqrt{k_1[Br_2]/k_{-1}}$ in its QE part (d). With the problem's stated convention, (d)'s form is the consistent one. [2018H Exam problem DEC.pdf, p. 5; 2018H Solution DEC.pdf, p. 2]
- **Add the intermediate balances**: in chain mechanisms, adding (or subtracting) the PSSH equations cancels the propagation terms and leaves initiation = termination. That is usually the fastest route. [2018H Solution DEC.pdf, p. 2; 2025H Exam solution.pdf, p. 2]
- **Termination can re-form the reactant**: in H2025 P2, step t ($H\cdot + C_2H_5\cdot \to C_2H_6$) gives back ethane. The solution leaves it out of $-d[C_2H_6]/dt$ ("minimal cross-termination") and gets $k_\text{eff} = k_1 + \sqrt{k_1k_2k_3/k_t}$. Keeping it, $k_tHR = k_1E$ from the PSSH relations, which cancels initiation and leaves $k_\text{eff} = \sqrt{k_1k_2k_3/k_t}$. Both are first order in ethane, and they agree for long chains. State your assumption. [2025H Exam solution.pdf, p. 2]
- **PSSH ≠ QE**: QE drops the $k_3[Br_2]$ term from the denominator and the factor 2. The two give different rate laws; read which one is asked for. [2018H Solution DEC.pdf, p. 2]
- **Write the product rate before simplifying**: the HBr rate has contributions from both steps 2 and 3. Only after using $r_H = 0$ does it collapse to $2k_3[H][Br_2]$. [2018H Solution DEC.pdf, p. 2]
- **Do not use the H2020 P3 solution as a template**: its PSSH algebra ends with $[OH] = -k_3/(2k_5)$, a negative concentration. Follow the six-step procedure and check the signs. [2020H Solution DEC.pdf, pp. 7–8]

## Past exam tasks
- H2018 P2 / H2023 P2: HBr. Rate expressions for H and Br, rate of HBr, PSSH rate law, QE rate law. [2018H Exam problem DEC.pdf, p. 5; 2023H Exam.pdf, p. 5]
- H2020 P3: oxidative decomposition of ethane (five-step radical mechanism). Rate of ethylene formation, rate of CO formation, ethylene selectivity. [2020H Exam_EngBokmålNynorsk.pdf, p. 2; 2020H Solution DEC.pdf, pp. 7–8]
- H2025 P2: ethane radical system (initiation, two propagation steps, cross-termination). Derive $-d[C_2H_6]/dt$ with constant $[C_2H_6]$. [2025H Exam.pdf, p. 1; 2025H Exam solution.pdf, p. 2]
- Exercise 5 P1: acetaldehyde free-radical chain. Chain carriers, step names, rate law. > GAP: no solution for Exercise 5 in the files. [TKP4110 Exercise 5 2026.pdf]

## Test yourself
**Q:** Exercise 5 P1: in $CH_3CHO \to CH_3\cdot + CHO\cdot$ (2); $CH_3\cdot + CH_3CHO \to CH_4 + CH_3CO\cdot$ (3); $CH_3CO\cdot \to CH_3\cdot + CO$ (4); $CH_3\cdot + CH_3\cdot \to C_2H_6$ (5), which species are chain carriers, and what are the steps called?
**A:** Chain carriers: CH₃· and CH₃CO·. Step (2) is initiation, (3) and (4) are propagation, and (5) is termination. (Reasoned from the mechanism; no solution in the files.) [TKP4110 Exercise 5 2026.pdf]

**Q:** Continue: applying PSSH to CH₃· and CH₃CO· (and neglecting initiation in the overall consumption), what order in acetaldehyde results?
**A:** Adding the two PSSH equations gives $k_1C_A = 2k_4[CH_3\cdot]^2$ (with $r_5 = k_4[CH_3\cdot]^2$), so $[CH_3\cdot] = \sqrt{k_1C_A/2k_4}$. Then $-r_A \approx k_2[CH_3\cdot]C_A \propto C_A^{3/2}$. This is the 3/2 order the course lists for $CH_3CHO$. (Derived; the factor 2 depends on how $k_4$ is defined.) [Lecture 3.pdf, slide 26; TKP4110 Exercise 5 2026.pdf]

**Q:** H2025 P2: subtracting the PSSH balances for H· and C₂H₅· gives which relation?
**A:** $k_2EH = k_3R$, i.e. $R = \frac{k_2}{k_3}EH$. [2025H Exam solution.pdf, p. 2]

**Q:** A rate law has a constant in its denominator. What step does that point to?
**A:** Spontaneous decomposition of the intermediate, $A^* \to$ products. [Lecture 8.pdf,

## Equations

### PSSH
$$r_{A^*} = \sum_i r_{iA^*} = 0$$
| Symbol | Meaning | Unit |
|---|---|---|
| $r_{iA^*}$ | rate of formation of $A^*$ in step $i$ | mol/(dm³·s) |
[Lecture 8.pdf, slides 17, 22; Lecture 14.pdf, slide 28]

### Lindemann-type mechanism for $A \to B + C$
$$\begin{aligned}
(1)\;& A + A \xrightarrow{k_1} A^* + A & r_1 &= k_1C_A^2\\
(2)\;& A^* + A \xrightarrow{k_2} A + A & r_2 &= k_2C_{A^*}C_A\\
(3)\;& A^* \xrightarrow{k_3} B + C & r_3 &= k_3C_{A^*}
\end{aligned}$$
$$C_{A^*} = \frac{k_1C_A^2}{k_3 + k_2C_A},\qquad r_B = k_3C_{A^*} = \frac{k_1k_3C_A^2}{k_3 + k_2C_A} = \frac{k_1C_A^2}{1 + (k_2/k_3)C_A}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $k_1$, $k_2$ | bimolecular rate constants | dm³/(mol·s) |
| $k_3$ | unimolecular decomposition constant | s⁻¹ |
| $C_{A^*}$ | concentration of the active intermediate | mol/dm³ |
Limits: $k_2C_A \ll k_3$ gives second order; $k_2C_A \gg k_3$ gives first order (follows from the expression). [Lecture 8.pdf, slides 18–22]

### HBr by PSSH (H2018 P2c, consistent with "rate constants of step 1 in terms of Br₂")
$$[Br] = \sqrt{\frac{k_1}{k_{-1}}[Br_2]},\qquad r_{HBr} = 2k_3[H][Br_2] = \frac{2k_3k_2\sqrt{\frac{k_1}{k_{-1}}}\,[H_2][Br_2]^{3/2}}{k_{-2}[HBr] + k_3[Br_2]}$$
(The printed solution writes $\sqrt{2k_1/k_{-1}}$; see Exam traps.) [2018H Solution DEC.pdf, p. 2]

### HBr by quasi-equilibrium (H2018 P2d)
$$r_{HBr} = k_3[H][Br_2] = \frac{k_3k_2\sqrt{\frac{k_1}{k_{-1}}}\,[H_2][Br_2]^{3/2}}{k_{-2}[HBr]}$$
Steps 1 and 2 taken to be at equilibrium. [2018H Solution DEC.pdf, p. 2]

## Worked example
**Lecture 8: suggest a mechanism for $-r_A = \dfrac{kC_A^2}{1 + k'C_A}$ and derive it with PSSH** [Lecture 8.pdf, slides 18–22]
1. Read the rate law with the search rules: $C_A^2$ on top means A + A forms the intermediate; $C_A$ in the denominator means A collides with $A^*$; the constant 1 means $A^*$ also decomposes on its own. [slide 24]
2. **Mechanism**: (1) $A + A \to A^* + A$; (2) $A^* + A \to A + A$; (3) $A^* \to B + C$. [slide 20]
3. **Rate laws per step**: $r_1 = k_1C_A^2$, $r_2 = k_2C_{A^*}C_A$, $r_3 = k_3C_{A^*}$. [slide 20]
4. **Rate of product**: $r_B = k_3C_{A^*}$, so we need $C_{A^*}$. [slide 21]
5. **PSSH on $A^*$**: $r_{A^*} = r_{1A^*} + r_{2A^*} + r_{3A^*} = k_1C_A^2 - k_2C_AC_{A^*} - k_3C_{A^*} = 0$. [slide 22]
6. Solve: $C_{A^*} = \dfrac{k_1C_A^2}{k_3 + k_2C_A}$. [slide 22]
7. Substitute: $r_B = \dfrac{k_1k_3C_A^2}{k_3 + k_2C_A} = \dfrac{k_1C_A^2}{1 + (k_2/k_3)C_A}$. This matches the experimental form with $k = k_1$ and $k' = k_2/k_3$. [slide 22]

## Faded example
**H2018 P2 / H2023 P2: HBr from H₂ + Br₂, PSSH vs QE** [2018H Exam problem DEC.pdf, p. 5; 2018H Solution DEC.pdf, p. 2]
Mechanism: $Br_2 \underset{k_{-1}}{\overset{k_1}{\rightleftharpoons}} 2Br$; $Br + H_2 \underset{k_{-2}}{\overset{k_2}{\rightleftharpoons}} H + HBr$; $H + Br_2 \xrightarrow{k_3} HBr + Br$. The rate constants of the first reaction are given in terms of Br₂. Intermediates: H and Br.
1. **(try)** Net rates of the intermediates.
   → $r_H = k_2[Br][H_2] - k_{-2}[H][HBr] - k_3[H][Br_2]$. $r_{Br} = 2k_1[Br_2] - 2k_{-1}[Br]^2 - k_2[Br][H_2] + k_{-2}[H][HBr] + k_3[H][Br_2]$ (factor 2 on both step-1 terms, since $k_{\pm1}$ refer to Br₂).
2. **(try)** Rate of HBr formation.
   → $r_{HBr} = k_2[Br][H_2] - k_{-2}[H][HBr] + k_3[H][Br_2]$.
3. **(try)** Apply PSSH ($r_H = 0$, $r_{Br} = 0$). Add the two equations first: what remains?
   → $2k_1[Br_2] = 2k_{-1}[Br]^2$, so $[Br] = \sqrt{\frac{k_1}{k_{-1}}[Br_2]}$. From $r_H = 0$: $[H] = \dfrac{k_2[Br][H_2]}{k_{-2}[HBr] + k_3[Br_2]}$.
4. **(try)** Simplify $r_{HBr}$ using $r_H = 0$.
   → $r_{HBr} = 2k_3[H][Br_2] = \dfrac{2k_3k_2\sqrt{k_1/k_{-1}}\,[H_2][Br_2]^{3/2}}{k_{-2}[HBr] + k_3[Br_2]}$.
5. **(QE, part 4)** Steps 1 and 2 at equilibrium: $[Br] = \sqrt{\frac{k_1}{k_{-1}}[Br_2]}$ and $[H] = \dfrac{k_2[Br][H_2]}{knet rate to zero (PSSH) gives one algebraic equation per intermediate. [Lecture 8.pdf, slides 17, 22] Solve those for the intermediate concentrations and substitute into the rate of the product. The result is a rate law in measurable species, often with fractional orders or a denominator, which is how non-elementary rate laws like $kC^{3/2}$ or $kC^2/(1+k'C)$ arise. [Lecture 8.pdf, slides 18–22; Lecture 3.pdf, slide 26] Working backwards, the shape of an experimental rate law hints at the mechanism. [Lecture 8.pdf, slide 24]

## Concepts and definitions
- **Active intermediate $A^*$**: highly energetic, reactive, short-lived species, e.g. a free radical (unpaired electrons, CH₃·), an ionic intermediate, or an enzyme–substrate complex. [Lecture 8.pdf, slides 17, 19]
- **PSSH**: the assumption that the net rate of reaction of the active intermediate is zero. [Lecture 8.pdf, slide 17]
- **Activation by collision**: occurs when translational kinetic energy is transferred into internal energy (vibrational and rotational). [Lecture 8.pdf, slide 19]
- **Reaction coordinate with an intermediate**: the curve has a trough, and the active intermediate sits in it. [Lecture 8.pdf, slide 19]
- **Six-step PSSH procedure**: (1) propose intermediates; (2) write the mechanism; (3) rate law for each elementary step; (4) rate of formation of the product; (5) rate of formation of each intermediate, set to zero (PSSH); (6) eliminate the intermediate concentrations from the rate law. [Lecture 8.pdf, slides 16, 23]
- **Mechanism-search rules**: (i) species in the *denominator* probably collide with the intermediate ($A + A^* \to$ products); (ii) a *constant* in the denominator suggests a step where the intermediate decomposes ($A^* \to$ products); (iii) species in the *numerator* probably produce the intermediate (reactant $\to A^*$). [Lecture 8.pdf, slide 24]
- **Initiation / propagation / termination**: steps that create radicals, carry the chain forward while regenerating radicals, and remove radicals. Terms used in the exam and exercise mechanisms. [2025H Exam.pdf, p. 1; TKP4110 Exercise 5 2026.pdf]
- **Quasi-equilibrium (QE) assumption**: the alternative to PSSH, in which fast reversible steps are taken to be at equilibrium, so their forward rate equals their reverse rate. [2018H Exam problem DEC.pdf, p. 5; 2018H Solution DEC.pdf, p. 2]

## Visuals
- **Reaction coordinate with an active intermediate** · curve sketch [Lecture 8.pdf, slide 19]
  - x-axis: reaction coordinate. y-axis: energy.
  - Curve: reactants "A + A" → hump ($k_1$) → trough labelled "A* + A" → second hump ($k_3$) → products "B + C". A dashed arrow back from the trough to "A + A" labelled $k_2$ (deactivation).
  - Callout: "A*: free radical, ionic intermediate, enzyme–substrate complex".
- **Six-step PSSH flowchart** · flowchart [Lecture 8.pdf, slides 16, 23]
  - Boxes 1 → 6 as listed above. Loop marker on step 5 ("one equation per intermediate"). Output box: "rate law in measurable species only".
- **Mechanism detective: reading a rate law** · table-as-picture [Lecture 8.pdf, slides 18, 24]
  - Take $-r_A = \dfrac{kC_A^2}{1 + k'C_A}$. Colour $C_A^2$ in the numerator green with "→ A + A forms A*"; colour $C_A$ in the denominator orange with "→ A collides with A* (deactivation)"; colour the 1 in the denominator blue with "→ A* decomposes on its own".
  - Map each colour to steps (1), (2), (3) of the mechanism.
- **Radical chain cycle (H2025 P2)** · process diagram [2025H Exam.pdf, p. 1]
  - A loop of two arrows between the H· and C₂H₅· nodes: H· + C₂H₆ → H₂ + C₂H₅· ($k_2$) and C₂H₅· → C₂H₄ + H· ($k_3$). Entry arrow from C₂H₆ (initiation, $k_1$) feeding both radicals. Exit arrow H· + C₂H₅· → C₂H₆ (termination, $k_t$).
  - Label the cycle "propagation". Highlight that each pass of the loop consumes one C₂H₆ and makes one C₂H₄.
- **Interactive plot**: apparent order of $-r_A = \dfrac{kC_A^2}{1 + k'C_A}$. Plot $\log(-r_A/k)$ vs $\log C_A$ with a slider for $k' = k_2/k_3$ from 0.1 to 10 dm³/mo
