ams. System 1: CSTR to $X_1 = 0.3$, then PFR to $X_2 = 0.7$. System 2: PFR to $X_1 = 0.3$, then CSTR to $X_2 = 0.7$.

- Toggle between the systems to shade the matching rectangle and area.
- **Interactive plot**: Levenspiel plot built from the Exercise 1 data with $v_0 = 50$ L/min, so $V = v_0\cdot$(area or rectangle in min). Slider: intermediate conversion $X_1$ from 0 to 0.7, with the final conversion fixed at $X_2 = 0.7$. Show the two arrangements (CSTR→PFR and PFR→CSTR) as shaded shapes and print their total volumes. Interpolate linearly between the data points and integrate with the trapezoidal rule, as the exercise's Python template does. [TKP4110 Exercise 1 2026.pdf, pp. 1–2]

## Equations

### CSTR volume from the Levenspiel plot

$$V = \left(\frac{F_{A0}}{-r_A}\right)_{X}\cdot X$$
| Symbol | Meaning | Unit |
|---|---|---|
| $F_{A0}/(-r_A)$ | Levenspiel ordinate at the exit conversion | dm³ |
| $X$ | exit conversion | – |
[Lecture 2.pdf, slide 13]

### PFR volume from the Levenspiel plot

$$V = \int_0^X \frac{F_{A0}}{-r_A}\,dX$$
Area under the curve. [Lecture 2.pdf, slide 13]

### Reactors in series (conversion based on feed to reactor 1)

$$F_{Ai} = F_{A0} - F_{A0}X_i$$
$$\text{CSTR } i:\; V_i = \frac{F_{A0}(X_i - X_{i-1})}{-r_{A,i}} \qquad \text{PFR } i:\; V_i = F_{A0}\int_{X_{i-1}}^{X_i}\frac{dX}{-r_A}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $X_i$ | conversion at the exit of reactor $i$, based on the feed to reactor 1 | – |
| $F_{Ai}$ | molar flow of A leaving reactor $i$ | mol/s |
| $-r_{A,i}$ | rate evaluated at the exit of CSTR $i$ (at $X_i$) | mol/(dm³·s) |
Valid only without side streams. [Lecture 2.pdf, slides 16, 18–20; Lecture 3.pdf, slide 15]
(Slide 16 of Lecture 2 prints the flow at point $i$ as "$F_{Ai} = F_{A0}X_i$". The balance on slide 18, $F_{A1} = F_{A0} - F_{A0}X_1$, shows the intended form.)

### Simpson's one-third rule

$$V = \int_0^X \frac{F_{A0}}{-r_A}dX \approx F_{A0}\frac{\Delta X}{3}\left[\frac{1}{-r_A(0)} + \frac{4}{-r_A(X/2)} + \frac{1}{-r_A(X)}\right],\quad \Delta X = \frac{X}{2}$$
| Symbol | Meaning | Unit |
|---|---|---|
| $\Delta X$ | spacing between the three equally spaced points | – |
For a series stage, replace 0 and $X$ with the stage's inlet and outlet conversions. [Lecture 2.pdf, slide 14; 2016H Løsning.pdf, p. 2]

### Trapezoidal rule (as used in the Exercise 1 code)

$$\int_{X_0}^{X_n} f\,dX \approx \sum_{j=1}^{n}\frac{f_{j-1}+f_j}{2}(X_j - X_{j-1})$$
Two points per interval; implemented with `scipy.integrate.cumulative_trapezoid` in the exercise. [Lecture 2.pdf, slide 14; TKP4110 Exercise 1 2026.pdf, p. 2]

## Worked example

**H2016 P1: reversible reaction, CSTR then the smallest second reactor** [2016H Eksamen.pdf, p. 3; 2016H Løsning.pdf, pp. 1–2]
Given: $2A \rightleftharpoons C + D$, liquid, elementary; $v_0 = 100$ L/min; $C_{A0} = 1.5$ mol/L; $k = 10$ L/(mol·min); $K_C = 16$.

1. Rate law: $-r_A = k\left(C_A^2 - \dfrac{C_CC_D}{K_C}\right)$ with $C_A = C_{A0}(1-X)$ and $C_C = C_D = C_{A0}X/2$.
2. **Equilibrium (part 1)**: set $-r_A = 0$, so $C_{A0}^2(1-X)^2 = C_{A0}^2X^2/64$. Taking the root, $1-X = X/8$, which gives $X_e = 0.8888$.
3. **CSTR (part 2)**: target $X = 0.8\cdot 0.8888 = 0.711$.
4. $\dfrac{\tau}{C_{A0}} = \dfrac{X}{-r_A}$ with $-r_A = 10\cdot 2.25\left[(0.289)^2 - (0.711)^2/64\right] \approx 1.70$ mol/(L·min). So $\tau = 1.5\cdot 0.711/1.70 = 0.627$ min and $V = \tau v_0 = 62.7$ L.
5. **Choice of second reactor (part 3)**: $F_{A0} = 100\cdot 1.5 = 150$ mol/min. Tabulate the Levenspiel ordinate $F_{A0}/(-r_A)$: 6.67 (X = 0), 10.43 (0.2), 18.65 (0.4), 43.19 (0.6), 88.16 (0.711), 166.41 (0.778), 504.83 (0.844).
6. The curve rises steeply between 0.711 and the new target $0.95\cdot 0.8888 = 0.844$. A CSTR would be the rectangle at height 504.83, far bigger than the area under the curve, so **a PFR is selected**.
7. **PFR volume (part 4)** with Simpson's rule over $0.711 \to 0.844$, $\Delta X = 0.0665$: $V = \dfrac{0.0665}{3}(88.16 + 4\cdot 166.41 + 504.83) \approx 27.9$ L.
8. The printed solution states 33.8 L for this same expression. The expression evaluates to 27.9 L, and the exact integral is ≈ 26.9 L (see Exam traps).

## Faded example

**Exercise 1a: which order, CSTR→PFR or PFR→CSTR, gives the smaller total volume?** [TKP4110 Exercise 1 2026.pdf, pp. 1–2]
Given: $A \to P$, liquid, $v_0 = 50$ L/min; $C_{A0}/(-r_A)$ (min) at $X$ = 0, 0.1, …, 0.8: 12, 30, 54, 56, 45, 27, 20, 30, 50. Both systems go to $X_1 = 0.3$, then $X_2 = 0.7$. For a liquid, $V = v_0\cdot\big(C_{A0}/(-r_A)\big)\cdot\Delta X$ (CSTR) or $V = v_0\int C_{A0}/(-r_A)\,dX$ (PFR).

> GAP: no official solution for Exercise 1 in the files. The numbers below are computed from the exercise's data array with the trapezoidal rule (as in its Python template), not taken from a solution.

1. **System 1, CSTR to 0.3**: $V = 50\cdot 56\cdot 0.3 = 840$ L.
2. **(try)** System 1, PFR from 0.3 to 0.7, trapezoidal over the data points.
   → area $= 0.1\left(\tfrac{56}{2} + 45 + 27 + 20 + \tfrac{30}{2}\right) = 13.5$ min, so $V = 675$ L.
3. System 1 total: 1515 L.
4. **(try)** System 2, PFR from 0 to 0.3.
   → area $= 0.1\left(\tfrac{12}{2} + 30 + 54 + \tfrac{56}{2}\right) = 11.8$ min, so $V = 590$ L.
5. **(try)** System 2, CSTR from 0.3 to 0.7. Which ordinate do you use?
   → the one at the CSTR exit, $X = 0.7$: $V = 50\cdot 30\cdot (0.7-0.3) = 600$ L.
6. System 2 total: 1190 L, so **system 2 is smaller**. The CSTR is placed where the curve is low (around its minimum), and the PFR covers the region where the curve is high and rising.

## Exam traps

- **Series conversion is always based on the feed to reactor 1**: in a second CSTR use $F_{A0}(X_2 - X_1)$, not $F_{A0}X_2$, and evaluate the rate at $X_2$. [Lecture 2.pdf, slides 16, 20; Lecture 3.pdf, slide 15]
- **PFR is not always smaller**: when $F_{A0}/(-r_A)$ falls with $X$ (e.g. the adiabatic, non-elementary reaction of Exercise 1), the CSTR rectangle can be smaller than the area. Look at the shape of the curve before choosing. [Lecture 3.pdf, slide 16; TKP4110 Exercise 1 2026.pdf, p. 1; Lecture 2.pdf, slide 22]
- **Near equilibrium the curve shoots up**: $-r_A \to 0$ as $X \to X_e$, so any CSTR operating close to $X_e$ is huge. That is why H2016 picks a PFR for the last stretch. [2016H Løsning.pdf, p. 2; Lecture 2.pdf, slides 21–22]
- **Simpson needs equally spaced points**: $\Delta X$ is half the integration interval and the middle point gets weight 4. [Lecture 2.pdf, slide 14]
- **Error in the H2016 solution**: it writes $V = 0.0665/3\cdot(88.1 + 4\cdot 166.4 + 504.8) = 33.8$ L, but that expression equals 27.9 L, and the exact integral is ≈ 26.9 L. Do not copy 33.8 L. [2016H Løsning.pdf, p. 2] (The solution PDF's header also says "november 2017", but the content matches the H2016 exam. [2016H Løsning.pdf, p. 1])
- **Recycle reactor = CSTR**: at high recycle ratio, treat it with the CSTR equation. Also check the phase: H2018 (no volume change) gives $k = 0.15$ s⁻¹, H2023 (gas, $A\to 2B$, $\varepsilon = 1$) gives $k = 0.24$ s⁻¹ from the same numbers. [2018H Solution DEC.pdf, p. 1; 2023H Exam solution.pdf, p. 1]

## Past exam tasks

- H2016 P1.1–4: equilibrium conversion, CSTR volume at 80 % of $X_e$, choice of second reactor for 95 % of $X_e$, and its volume. [2016H Eksamen.pdf, p. 3]
- H2018 P1.2: replace the recycle reactor by a 50 L CSTR + PFR; find the PFR volume (answer ≈ 80 L, via $X_1 = 0.27$). [2018H Exam problem DEC.pdf, p. 5; 2018H Solution DEC.pdf, p. 1]
- H2023 P1b–d: same as H2018 but gas phase, $\varepsilon = 1$ ($X_1 = 0.31$, PFR ≈ 66 L); explain why CSTR+PFR is smaller; pick the minimum-volume reactor at 60 % (single PFR, ≈ 102 L). [2023H Exam.pdf, p. 5; 2023H Exam solution.pdf, pp. 1–3]
- H2025 P6 Q1: two identical CSTRs in series vs one CSTR of the same total volume, first order (higher conversion). [2025H Exam.pdf, p. 4]

## Test yourself

**Q:** H2018 P1.2: $k = 0.15$ s⁻¹ (first order, no volume change), $v_0 = 20$ L/s. What is the conversion after a 50 L CSTR?
**A:** $k\tau = 0.15\cdot 50/20 = 0.375$, so $X_1 = 0.375/1.375 = 0.27$. [2018H Solution DEC.pdf, p. 1]

**Q:** Continue: what PFR volume takes the stream from $X_1 = 0.27$ to $X = 0.6$?
**A:** $V = \dfrac{v_0}{k}\ln\dfrac{1-X_1}{1-X} = \dfrac{20}{0.15}\ln\dfrac{0.73}{0.4} \approx 80$ L. [2018H Solution DEC.pdf, p. 1]

**Q:** On a Levenspiel plot that first falls and then rises, where would you put a CSTR to make it as small as possible?
**A:** End it at or near the minimum of the curve, where the rectangle's height is lowest. Use a PFR where the curve is rising. [Lecture 2.pdf, slide 22; TKP4110 Exercise 1 2026.pdf, p. 1]

**Q:** Why can conversions of reactors in series be added along the same X axis?
**A:** Because every $X_i$ is defined relative to the moles of A fed to the _first_ reactor (no side streams). [Lecture 2.pdf, slide 16]

**Q:** Many equal CSTRs in series, total volume fixed. What does the system approach as the number of tanks grows?
**A:** A PFR. The thin rectangles approach the area under the Levenspiel curve. [Lecture 3.pdf, slide 16]

## Sources

- [Lecture 2.pdf, slides 12–23]
- [Lecture 3.pdf, slides 14–16]
- [Lecture 5.pdf, slide 8]
- [TKP4110 Exercise 1 2026.pdf, pp. 1–2]
- [2016H Eksamen.pdf, p. 3]
- [2016H Løsning.pdf, pp. 1–2]
- [2018H Exam problem DEC.pdf, p. 5]; [2018H Solution DEC.pdf, p. 1]
- [2023H Exam.pdf, p. 5]; [2023H Exam solution.pdf, pp. 1–3]
- [2025H Exam.pdf, p. 4]; [2025H Exam solution.pdf, p. 10]---
  slug: 03-levenspiel-reactors-in-series
  title: Levenspiel plots and reactors in series
  topic: reactor-fundamentals
  exam_weight: medium
  exam_weight_note: "3 of 8 exams (H2016 P1, H2018 P1, H2023 P1); also MC H2025 Q1"
  builds_on: [01-mole-balances-ideal-reactors, 02-design-equations-conversion]
  used_in: [07-isothermal-design-algorithm, 21-interstage-cooling-converters]
  sources: ["Lecture 2.pdf", "Lecture 3.pdf", "Lecture 5.pdf", "TKP4110 Exercise 1 2026.pdf", "2016H Eksamen.pdf", "2016H Løsning.pdf", "2018H Exam problem DEC.pdf", "2018H Solution DEC.pdf", "2023H Exam.pdf", "2023H Exam solution.pdf", "2025H Exam.pdf", "2025H Exam solution.pdf"]

---

## Pretest

**Q:** On a plot of $F_{A0}/(-r_A)$ vs $X$, what geometric shape is the volume of a CSTR, and what is the volume of a PFR?
**A:** CSTR: the rectangle of width $X$ and height $F_{A0}/(-r_A)$ at the exit conversion. PFR: the area under the curve from 0 to $X$. [Lecture 2.pdf, slides 12–13]

**Q:** For a first-order reaction, do two identical CSTRs in series give lower, the same or higher conversion than one CSTR of the same total volume?
**A:** Higher. [2025H Exam solution.pdf, p. 10, P6 Q1]

**Q:** Is a PFR always smaller than a CSTR for the same conversion?
**A:** No. It depends on the shape of the Levenspiel curve. If $F_{A0}/(-r_A)$ falls with $X$ over the range, the CSTR rectangle can be smaller than the area under the curve. [Lecture 3.pdf, slide 16; TKP4110 Exercise 1 2026.pdf, p. 1]

## Mental model

If you know $-r_A$ as a function of $X$, you can size any reactor or chain of reactors from one plot. That plot is the Levenspiel plot: $F_{A0}/(-r_A)$ (or $1/(-r_A)$) against $X$. [Lecture 2.pdf, slide 12] A CSTR runs entirely at its exit conversion, so its volume is a rectangle. A PFR passes through every conversion on the way, so its volume is the area under the curve. [Lecture 2.pdf, slide 13] For the usual case where the rate falls as A is used up, the curve rises with $X$, so the area under it is smaller than the rectangle and the PFR wins. [2023H Exam solution.pdf, p. 3, 1c] Chaining reactors means stacking these shapes side by side along the $X$ axis. Many small CSTRs in series fill the area with thin rectangles that approach the PFR area. [Lecture 2.pdf, slides 16–21; Lecture 3.pdf, slide 16] To minimise total volume, pick for each stretch of $X$ whichever shape (rectangle or area) is smaller. [Lecture 2.pdf, slide 22]

## Concepts and definitions

- **Levenspiel plot**: $F_{A0}/(-r_A)$ (or $1/(-r_A)$) plotted against $X$; CSTR and PFR volumes appear as shaded areas. [Lecture 2.pdf, slide 12]
- **Requirement**: $-r_A$ must be known as a function of conversion, $-r_A = f(X)$. [Lecture 2.pdf, slide 12]
- **Conversion in a series**: $X_i = \dfrac{\text{moles of A reacted up to point } i}{\text{moles of A fed to the first reactor}}$, only valid if there are no side streams. [Lecture 2.pdf, slide 16]
- **Why reactors in series**: the lecture lists the criteria for comparing reactors: productivity (A converted per volume), ability to remove or supply heat, phase (gas, liquid, multiphase), and catalyst loading. [Lecture 2.pdf, slides 15–16]
- **Numerical integration**: the PFR integral can be evaluated with Simpson's one-third rule (three points), the trapezoidal rule (two points), Simpson's three-eighths rule (four points) or a five-point quadrature formula. [Lecture 2.pdf, slide 14]
- **Recycle reactor**: with a large recycle ratio (20 in the exam) the external recycle reactor operates like a CSTR. [2018H Exam problem DEC.pdf, p. 5; 2023H Exam.pdf, p. 5]

## Visuals

- **Levenspiel plot: CSTR rectangle vs PFR area** · plot, two panels side by side [Lecture 2.pdf, slide 13]
  - x-axis: Conversion $X$ (–), 0–1. y-axis: $F_{A0}/(-r_A)$ (dm³), 0–40.
  - Same rising curve in both panels (about 6 dm³ at $X = 0$, about 28 dm³ at $X = 0.8$, steep near $X = 0.9$).
  - Left panel "CSTR, $V = \frac{F_{A0}}{-r_A}X$": shade the rectangle from 0 to 0.8 at height ≈ 28.
  - Right panel "PFR, $V = \int_0^{0.8}\frac{F_{A0}}{-r_A}dX$": shade the area under the curve from 0 to 0.8.
  - Caption question from the slide: "Why is the required PFR volume smaller than the CSTR volume in this case?"
- **Reactor sequence CSTR → PFR → CSTR on one Levenspiel plot** · plot [Lecture 2.pdf, slides 21–22]
  - x-axis: Conversion $X$, 0–0.7, with $X_e$ (equilibrium) marked near 0.67. y-axis: $F_{A0}/(-r_A)$ (m³), 0–2.5.
  - Curve: starts at about 1.3 at $X = 0$, dips to a minimum of about 0.8 near $X \approx 0.33$, then rises steeply towards $X_e$.
  - Three shaded regions in different greys: first CSTR, rectangle 0–0.2 at height ≈ 0.94 (188 dm³); PFR, area under the curve 0.2–0.6 (380 dm³); second CSTR, rectangle 0.6–0.65 at height ≈ 2.0 (100 dm³).
  - Legend with the three volumes. Highlight: the CSTR sits on the falling part of the curve, where a rectangle at the low point beats the area.
- **Many CSTRs in series approach a PFR** · process diagram + plot [Lecture 3.pdf, slide 16]
  - Top: a row of small stirred tanks "…" in series. Arrow down to a single tube (PFR).
  - Right: rising Levenspiel curve with a staircase of thin rectangles under and over it; each rectangle is one CSTR, $-r_A = F_{A0}x_i/V_i$.
  - Caption: "Is the PFR always better than the CSTR in terms of reactor size to achieve an identical conversion?"
- **Exercise 1: non-monotonic Levenspiel curve and two series arrangements** · plot + process diagram [TKP4110 Exercise 1 2026.pdf, p. 1]
  - x-axis: $X_A$ (–), 0–1. y-axis: $C_{A0}/(-r_A)$ (min), 0–70.
  - Curve through the data points (0, 12), (0.1, 30), (0.2, 54), (0.3, 56), (0.4, 45), (0.5, 27), (0.6, 20), (0.7, 30), (0.8, 50): a maximum near $X \approx 0.27$, a minimum near $X \approx 0.6$, then rising. [TKP4110 Exercise 1 2026.pdf, p. 2, data array]
  - Below it, two flow diagr
