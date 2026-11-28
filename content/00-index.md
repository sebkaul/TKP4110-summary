---
subject: TKP4110
name: "Chemical Reaction Engineering (Kjemisk reaksjonsteknikk)"
topics:
  - id: reactor-fundamentals
    title: "Reactor fundamentals: mole balances, design equations, reactors in series"
    weight: high
    weight_note: "Foundation of every exam; isothermal CSTR/PFR sizing is problem 1 on 6 of 8 exams"
    summary: "General mole balance applied to batch, CSTR, PFR and PBR; design equations in terms of conversion, space time and space velocity; Levenspiel plots and how to order reactors in series."
    pages: [01-mole-balances-ideal-reactors, 02-design-equations-conversion, 03-levenspiel-reactors-in-series]
  - id: rate-laws-stoichiometry
    title: "Rate laws and stoichiometry"
    weight: high
    weight_note: "k(T) is given on 6 of 8 exams; gas-phase stoichiometry with ε on H2016, H2017, H2020, H2022, H2024, H2025"
    summary: "Power-law and reversible rate laws, relative rates, Arrhenius; batch and flow stoichiometric tables, gas-phase volume change (δ, ε), equilibrium conversion."
    pages: [04-rate-laws-arrhenius, 05-stoichiometry-tables, 06-gas-phase-volume-change-equilibrium]
  - id: isothermal-design
    title: "Isothermal reactor design"
    weight: high
    weight_note: "Design algorithm on 6 of 8 exams; pressure drop on 2 (H2020, H2025); semibatch only as an option (H2018 P5)"
    summary: "The mole balance → rate law → stoichiometry → combine algorithm for batch, CSTR, PFR and PBR; PBR pressure drop (Ergun, α); semibatch reactors."
    pages: [07-isothermal-design-algorithm, 08-pbr-pressure-drop, 09-semibatch-reactors]
  - id: kinetic-data-analysis
    title: "Lab reactors and kinetic data analysis"
    weight: low
    weight_note: "Only qualitative questions (H2017 P2.4, H2022 P3a-ii); no numerical exam task"
    summary: "Batch, CSTR, differential and recycle lab reactors; differential, integral and nonlinear-regression methods for finding rate parameters."
    pages: [10-lab-reactors-data-analysis]
  - id: mechanisms-bio
    title: "Reaction mechanisms (PSSH) and enzyme kinetics"
    weight: medium
    weight_note: "PSSH on 4 of 8 exams (H2018, H2020, H2023, H2025); Michaelis–Menten 0 of 8"
    summary: "Active intermediates, the pseudo-steady-state hypothesis and radical chain mechanisms; Michaelis–Menten kinetics and the three types of inhibition."
    pages: [11-pssh-radical-mechanisms, 12-michaelis-menten-inhibition]
  - id: multiple-reactions
    title: "Multiple reactions"
    weight: low
    weight_note: "2 of 8 exams (H2018 P5, H2020 P3c); net rates otherwise only in Exercise 4"
    summary: "Selectivity and yield, choosing reactors and conditions for parallel and series reactions, net rates for multiple-reaction design."
    pages: [13-selectivity-parallel-series, 14-multiple-reactions-net-rates]
  - id: heterogeneous-catalysis
    title: "Heterogeneous catalysis"
    weight: medium
    weight_note: "LHHW / rate-determining step on 4 of 8 exams (H2016, H2017, H2022, H2024); site counting and TOF 0 of 8"
    summary: "Adsorption isotherms, surface reaction and desorption steps; LHHW rate laws from an assumed rate-determining step; apparent order and activation energy in limiting cases; site counting, TOF and differential-reactor data."
    pages: [15-catalysis-basics-adsorption, 16-lhhw-rate-determining-step, 17-apparent-order-limiting-cases, 18-site-counting-tof-differential-reactor]
  - id: non-isothermal-design
    title: "Non-isothermal reactor design"
    weight: high
    weight_note: "The non-isothermal CSTR is on 8 of 8 exams; adiabatic X_e on 4; multiple steady states on 2 (+MC); PFR heat exchange MC only"
    summary: "Steady-state energy balance and ΔH_rx(T); adiabatic equilibrium conversion and interstage cooling; PFR with heat exchange; CSTR energy balance, G(T)/R(T), multiple steady states and ignition–extinction; heat effects with multiple reactions."
    pages: [19-energy-balance-enthalpy, 20-adiabatic-equilibrium-conversion, 21-interstage-cooling-converters, 22-pfr-heat-exchange, 23-cstr-energy-balance, 24-multiple-steady-states, 25-multiple-reactions-heat-effects]
  - id: mass-transfer
    title: "Mass transfer in heterogeneous reactions"
    weight: high
    weight_note: "Thiele modulus and η on 6 of 8 exams; external film on 4; shrinking core, PBR mass transfer and Ω on 0–2 each (+MC H2025)"
    summary: "External film diffusion and the Frössling correlation; shrinking core model; conversion in packed beds limited by external mass transfer; Thiele modulus, internal and overall effectiveness factors; diagnosing which step limits."
    pages: [26-external-diffusion-film, 27-shrinking-core-model, 28-mass-transfer-packed-bed, 29-internal-diffusion-thiele-effectiveness, 30-overall-effectiveness-diagnosing-limitations]
past_exams:
  - id: h2016
    title: "Autumn 2016, with solutions"
    files: ["2016H Eksamen.pdf", "2016H Løsning.pdf"]
  - id: h2017
    title: "Autumn 2017, with solutions"
    files: ["2017H Exam  DEC.pdf", "2017H Solution DEC.pdf"]
  - id: h2018
    title: "Autumn 2018, with solutions"
    files: ["2018H Exam problem DEC.pdf", "2018H Solution DEC.pdf"]
  - id: h2020
    title: "Autumn 2020, with solutions"
    files: ["2020H Exam_EngBokmålNynorsk.pdf", "2020H Solution DEC.pdf"]
  - id: h2022
    title: "Autumn 2022, with solutions"
    files: ["2022H Exam.pdf", "2022H Exam solution.pdf"]
  - id: h2023
    title: "Autumn 2023, with solutions"
    files: ["2023H Exam.pdf", "2023H Exam solution.pdf"]
  - id: h2024
    title: "Autumn 2024, with solutions"
    files: ["2024H Exam.pdf", "2024H Exam solution.pdf"]
  - id: h2025
    title: "Autumn 2025, with solutions"
    files: ["2025H Exam.pdf", "2025H Exam solution.pdf"]
---

## Topic map

### How the course hangs together
The course is one long chain:

1. **Reactor fundamentals** (01–03) gives the mole balance for each ideal reactor.
2. **Rate laws and stoichiometry** (04–06) turns −r_A into a function of X.
3. **Isothermal design** (07–09) combines the two into V(X) or X(V).

Everything later is a modification of that algorithm:

- **Kinetic data analysis** (10) runs it backwards: from measured X or C to the rate law.
- **Mechanisms** (11–12) and **catalysis** (15–18) explain where non-power-law rate expressions come from: PSSH, Michaelis–Menten, LHHW.
- **Multiple reactions** (13–14) replaces the single conversion with molar flows of every species, plus selectivity.
- **Non-isothermal design** (19–25) adds the energy balance, so T becomes a second unknown alongside X:
  - adiabatic T–X lines and equilibrium limits (20–21);
  - heat exchange in a PFR (22);
  - the CSTR as G(T) = R(T), with multiple steady states (23–24);
  - multiple reactions with heat (25), which combines 14 and 22.
- **Mass transfer** (26–30) changes which concentration enters the rate law:
  - the surface concentration, through an external film (26–28);
  - the pore interior, through η and the Thiele modulus (29);
  - both together, through Ω, plus tests for which resistance controls (30).
  - The shrinking core (27) applies the same film and diffusion balances to a solid that is consumed.

### How exam weight was judged
- **Rule:** each page is counted against the 8 exams H2016, H2017, H2018, H2020, H2022, H2023, H2024 and H2025, all with solutions.
  - **high:** the topic is a written task on 5 or more exams.
  - **medium:** 3–4 exams.
  - **low:** 0–2 exams.
- **Multiple choice:** H2025 has 20 multiple-choice questions. Those hits are noted on the pages but don't count toward the weight.
- **Repeats:** H2023 P1–P4 repeat H2018 P1–P4 almost verbatim. Both are counted, because repeats show what the course keeps examining.
- **Topic weight:** reflects its most-examined pages. A topic can be high even though some of its pages are low.

### What to prioritise
- **Almost always examined (high):**
  - non-isothermal CSTR energy balance (23): 8 of 8;
  - the isothermal design algorithm with gas stoichiometry (02, 05–07): problem 1 on 6 of 8;
  - Thiele modulus and effectiveness factor (29): 6 of 8;
  - energy balance basics (19);
  - rate laws with k(T) (04).
- **Frequently examined (medium):**
  - LHHW and the rate-determining step (16–17);
  - PSSH (11);
  - adiabatic equilibrium conversion (20);
  - external film diffusion (26);
  - Levenspiel and reactors in series (03).
- **Rarely or never examined with numbers (low):**
  - Michaelis–Menten (12), site counting and TOF (18), PFR heat exchange (22) and multiple reactions with heat (25);
  - shrinking core (27), PBR mass transfer (28) and Ω (30);
  - lab-data analysis (10), semibatch (09) and pressure drop (08);
  - multiple steady states (24), 2 written tasks (H2018/H2023 P3, the same problem) plus MC.
  - Read these once for the multiple-choice questions and qualitative questions.

### Recurring exam patterns
- **Problem 1** is nearly always an isothermal CSTR/PFR sizing or comparison problem, often gas-phase with ε.
- **One problem** is a non-isothermal CSTR: adiabatic, with a heat exchanger, or with multiple steady states. It often includes van't Hoff for $K_e(T)$.
- **One problem** is a catalysis mechanism: LHHW derivation, r.d.s., limiting orders. On other exams it's a PSSH radical mechanism.
- **Since 2018** one problem is usually Thiele/η in a PBR. Since 2024 there's also an external-film calculation.

### Known errors in the source files (flagged on the pages)
**Exam solutions**
- **H2016:** the Simpson PFR volume (33.8 L) is wrong; it should be 27.9 L (exact 26.9 L) (page 03).
- **H2017:** "7.107" means 7·10⁷.
- **H2018/H2023 P2c (HBr):** factor-2 inconsistency.
- **H2018/H2023 P4:** η uses the bulk density where the lecture uses the pellet density (page 29, flagged as a trap, not an error).
- **H2020 P1 and P3:** internally inconsistent (583 vs 823 K, the (1−ε) term, a 40 kg root, a negative [OH]).
- **H2020 P4b:** conversion divided instead of multiplied; X ≈ 9.4·10⁻⁷, not 0.0095 (page 29).
- **H2024:**
  - typos: C_C, and √K1 should be √K2;
  - P2f/P2h catalyst masses ≈ 10× too high; ≈ 200 kg and ≈ 34 kg, not 2024 kg and 344 kg;
  - "R = 2d_p" should be "R = d_p/2" (page 29).
- **H2025:**
  - P1: unstated assumption $C_B \approx C_{B0}$;
  - P2: termination term dropped;
  - P3: W should be 0.78 kg, not 1.95 kg;
  - P4.5: uses ΔH per reaction; ΔH per mole A gives T = 403 K and V ≈ 0.69 L.

**Lecture slides**
- **Lecture 5, slide 30:** integration error.
- **Lecture 7, slide 46:** NH₃ values doubled.
- **Lecture 9:** slide 34 exponent typo; slide 22 key printed without its case mapping.
- **Lecture 10, slide 26:** 3/2 should be 2/3.
- **Lecture 12, slide 29:** sign of ΔH_CO.
- **Lecture 17, slide 7:** wrong X_EB slope; the true intercept is ≈ 460 K, X ≈ 0.40.
- **Lecture 19:**
  - slide 13 (CSTR form) is missing the factor V;
  - ΔH₂ is −10 kcal on the slide but −12 in the Excel;
  - the Excel's Euler step is too coarse, so S_C/D comes out ≈ 56 instead of ≈ 47–49 (page 25).
- **Lecture 25, slide 15:** $\rho_b$ printed as 1.4·10⁻⁶ instead of 1.4·10⁶ g/m³ (page 30).
- **Lecture 21, slide 18:** flags an integration error in the book's eq. 14-58 (page 27).

**Exercises**
- No solutions in the files for Exercises 3, 4, 5, 6, 7, 9, 10, 11 and 13.
- Every number taken from them on the pages is marked "computed here".

### Notes for the build
- **Page order is 01 → 30**, grouped by the topics above. Each page's `builds_on` and `used_in` give the cross-links.
- **Citations** have been normalised to the exact project filenames (Lectures 15–25 included). Note that "Lecture 23 Chapter 15 Internal diffusion effects .pdf" has a space before `.pdf`.
- **Ignore the duplicates:** Lectures 15–20 with an id in brackets, and "Lecture 22 Chapter 14 External diffusion SC and PBR (1).pdf", are byte-identical to the originals. Don't cite them.
