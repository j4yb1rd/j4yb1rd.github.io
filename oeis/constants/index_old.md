# Constants (index)

Running log of constants derived in the Integer Sequences project. Each entry gives the value, the definition, where it comes from (with the background needed to re-derive it), how confident we are, and the date. Entries 2 to 4 were moved here from their original project docs, which remain the full sources; entry 2 groups the five related constants 2.1 to 2.5 of the critical-base tower. Entry 5a was derived in `constants-section-5`, entries 5b and 5c in `constants-section-5-part-2`; entry 6 in `constants-section-6` (6.1 to 6.7), the table docs `compositions-and-iterations-table-2` to `-table-5` (6.8) and the plain-text C-label list `compositions-and-iterations-table-1`. Entry 7 (the stacking constants; 7.2 was derived from the uploaded document `Stacking_constant.docx`) is written up in full in its section file. Entry 8 (the alternating prime sum 8.1 and the self-referential continued fraction 8.2, with OEIS A402040 to A402042) is written up in full in its section file. Entry 8.3 (the prime generating function $P(z)=\sum_p z^p$, its reciprocal fixed point and inverse, and generating functions $G_S(z)=\sum_{s\in S}z^s$ over a set with the Fibonacci example) is written up in full in its own section file, in generating function notation; it was formerly 8.2 and 8.4 of the section 8 file and was moved and renumbered on 2026-12-09, and the continued fraction, formerly 8.3, became 8.2. Entry 9 (the mediant-square maps, the doubling constant of A003095 and the limit of the root recurrence $a(n+1)=(a(n)^n+1)^{1/n}$) is written up in full in its section file. Those docs hold the full write-ups and lists; this index keeps the summary rows. All decimal constants are truncated (not rounded) to 25 significant digits.

## Files

Each section is its own doc in this folder (`claude/constants/`):

| Section | File | Contents |
|---------|------|----------|
| 1 | `section-1-critical-starting-values` | Critical starting values of recursions: 1.1 $(1+1/n)$ tower, 1.2 squaring recursion, 1.3 power-and-divide recursion, 1.3.1 the family with $n^\alpha$ |
| 2 | `section-2-critical-tetration-base` | Critical tetration base $e^{1/e}$ and its bottleneck constants, 2.1 to 2.5 |
| 3 | `section-3-taylor-coefficients` | Taylor coefficients of the tower $T(a)$ |
| 4 | `section-4-convergence-exponent` | Convergence exponent $S(n)$ for $T(a)$ |
| 5 | `claude/constants-section-5`, `claude/constants-section-5-part-2` | Summary rows only here; full write-ups are the existing docs |
| 6 | `claude/constants-section-6` and the `compositions-and-iterations-table-*` docs | Summary row only here; full write-ups are the existing docs |
| 7 | `section-7-stacking-constants` | Stacking constants 7.1 to 7.3 |
| 8 | `section-8-prime-constants-and-continued-fraction` | The alternating prime sum 8.1 and the self-referential continued fraction 8.2 |
| 8.3 | `section-8-3-prime-constant-and-sums-over-a-set` | 8.3.1 the prime generating function $P(z)$ at $z=1/b$ (table of values) with 8.3.1.1 its reciprocal fixed point and inverse function; 8.3.2 generating functions over a set $G_S(z)=\sum_{s\in S}z^s$ with references, 8.3.2.1 examples, 8.3.2.1.1 the Fibonacci numbers |
| 9 | `section-9-mediant-square-maps-and-root-recurrences` | Mediant-square maps $f$ and $g$ (only fixed point $1/1$), the doubling constant of A003095, and the limit $L$ of the root recurrence 9.1 to 9.3 |

## Summary table

| # | Constant | Value | Status | Source doc |
|---|----------|-------|--------|------------|
| 1.1 | $x^*$, critical start of the $(1+1/n)$ tower | 2.424115971558602711993885... | numerical, 25 digits shown | section-1 file |
| 1.2 | $x_2^*$, critical start of the recursion $f(x,n)=f(x,n-1)^2-1/n$ | 1.521890386864231504980418... | numerical, 25 digits shown (about 65 reliable) | section-1 file |
| 1.3 | $x_3^*$, critical start of the recursion $f(x,n)=f(x,n-1)^n/n$ | 1.829024679563571864389572... | numerical, 25 digits shown (about 200 reliable) | section-1 file |
| 1.3.1 | $x^*(\alpha)$, critical start of $f(x,n)=f(x,n-1)^{n^\alpha}/n^\alpha$ (1.3 is $\alpha=1$) | $\alpha=\tfrac12$: 2.094329946125404505905751...; $\alpha=2$: 1.510818761302449143124759...; $x^*\to1$ as $\alpha\to\infty$, $\to e$ as $\alpha\to0^+$ | numerical, 25 digits shown (about 57 reliable) | section-1 file |
| 2.1 | $a = e^{1/e}$, critical tower base | 1.4446678610 | exact | power-tower-bottleneck |
| 2.2 | $A = 1/(2e)$, $B = e^2/a$, $AB = \tfrac12 e^{1-1/e}$ | $AB$ = 0.940798 | exact | power-tower-bottleneck |
| 2.3 | $K^*$ constant $\pi/\sqrt{AB}$ | 3.2389 | asymptotic, matches numerics | power-tower-bottleneck |
| 2.4 | $a_n$ constant $C_1$ | 1.619465 | asymptotic, matches numerics | power-tower-bottleneck |
| 2.5 | $\kappa_1,\dots,\kappa_7$ and $C_i$ | see section 2.5 | exact (closed forms) | power-tower-bottleneck |
| 3 | Taylor coefficients of $T(a)$ | $1,0,1,\tfrac12,-\tfrac16,\tfrac{19}{12},\dots$ | exact rationals | general-perturbed-tower-convergence |
| 4 | Convergence exponent $S(n)$ for $T(a)$ | $\tfrac{(n+1)(n+2)}{2}$ | derived, checked numerically | general-perturbed-tower-convergence |
| 5a | Values $f(g(1))$ for $f,g$ among the 24 trigonometric, inverse trigonometric, hyperbolic and inverse hyperbolic functions | 221 distinct real values, 36 distinct non-real values, 84 undefined | numerical (first 25 digits kept), closed forms exact | constants-section-5 |
| 5b | Values $f(g(0))$ and the base values $f(0)$ for the same 24 functions | 31 distinct real values (5 closed forms), 22 distinct non-real values, 272 undefined | numerical (first 25 digits kept), closed forms exact | constants-section-5-part-2 |
| 5c | Real values common to the lists of 5a and 5b | 17 shared real values (0, 1, π/2 and 14 values $f(\pi/2)$) | numerical (first 25 digits kept) | constants-section-5-part-2 |
| 6 | Limits of repeated application $f(f(\cdots))$ and $f(g(f(g(\cdots))))$ of the 24 functions, with the real solutions of $x=f(g(x))$ | 576 nests: 155 single limit, 94 cycles, 163 start-dependent, 96 identity-like, 53 aperiodic, 11 divergent, 4 undetermined | numerical (first 25 digits kept), zeros exact | constants-section-6, compositions-and-iterations-table-2 to -table-5, compositions-and-iterations-table-1 (C labels) |
| 7.1 | Inverted stacking constant $\mathcal T$, limit of $g(n,k)=n+g(n+1,k-1)/g(n+2,k-1)$ at $n=1$; levels 1, 5/3, 131/76, ... | 1.728755218358345774717517... | numerical, 25 digits shown (80 computed) | section-7 file |
| 7.2 | Stacking constant $\mathcal S=G(1)$, limit of $g(n,k)=n+g(n+2,k-1)/g(n+1,k-1)$, with numerators $p_k$ and denominators $q_k$ of the levels $S_k=p_k/q_k$ | $\mathcal S$ = 2.296418682479249148856745...; $p$: 1, 5, 91, 98249, 134164682343, ...; $q$: 1, 2, 40, 42744, 58428089600, ... | numerical, 25 digits shown (60 computed); numerators and denominators exact | section-7 file |
| 7.3 | Ratio $\mathcal R=\lim g(1,k)/g(2,k)$ of the inverted stack; levels 1/2, 20/33, 18995/30704, ... | 0.6199540817710530130162370... | numerical, 25 digits shown (80 computed) | section-7 file |
| 8.1 | $\sum_{k\ge1}(-1)^{k+1}/p_k$, alternating sum of prime reciprocals (OEIS A078437) | 0.26960635197167... | known (A078437); our computation agrees to 10 digits | section-8 file |
| 8.2 | $\mathcal C$, self-referential continued fraction (decimal expansion A402040, numerators A402041, denominators A402042); formerly 8.3 | 1.488869067977066594121068... | numerical, 25 digits shown (100 computed) | section-8 file |
| 8.3.1a | $P(1/2)=\sum_p 2^{-p}$, binary prime constant (OEIS A051006); formerly 8.2a | 0.4146825098511116602481096... | known (A051006, checked against oeisdata); numerical, 25 digits shown (60 computed) | section-8.3 file |
| 8.3.1b | $P(1/10)=\sum_p 10^{-p}$; formerly 8.2b | 0.011010100010100010100010000010... | exact; its digits are OEIS A010051 | section-8.3 file |
| 8.3.1.1 | Reciprocal fixed point $z^*$ of $P$, defined by $zP(z)=1$ (equivalently $P(1/x)=x$ at $x=1/z^*$), and $P^{-1}(1)$, $P^{-1}(2)$ | $z^*$ = 0.7386489950969010697935785... ($1/z^*$ = 1.353823002045529220263318...); $P^{-1}(1)$ = 0.6774017761306604279763063...; $P^{-1}(2)$ = 0.8111730840925220012535158... | numerical, 25 digits shown; uniqueness exact (monotonicity); not looked up in the OEIS | section-8.3 file |
| 8.3.2.1.1 | Fibonacci generating function $G_F(z)=\sum_{k\ge1}z^{F_k}$ (1 counted twice): $G_F(1/2)$, reciprocal fixed point $z_F^*$ ($zG_F(z)=1$), $G_F^{-1}(1)$, $G_F^{-1}(2)$ | $G_F(1/2)$ = 1.410278797207865891794043...; $z_F^*$ = 0.5740921806145681463572828... ($1/z_F^*$ = 1.741880544217647595834427...); $G_F^{-1}(1)$ = 0.3897080988389548972338269...; $G_F^{-1}(2)$ = 0.6239700747283154535125301... | numerical, 25 digits shown (70 to 90 computed); $G_F(1/2)$ is the Fibonacci binary number (OEIS A084119, transcendental per its comment); the rest not looked up in the OEIS | section-8.3 file |
| 9.1 | $c=\lim a(n)^{1/2^n}$ for $a(n+1)=a(n)^2+1$, $a(0)=0$ (A003095); the map $f(a/b)=(a^2+1)/(b^2+1)$ reduced has $1/1$ as its only fixed point, every other positive rational tends to 0 or $\infty$ | $c$ = 1.225902443528748538627947... (OEIS A076949) | known (A076949, checked against oeisdata); numerical, 25 digits shown (40 computed); dichotomy exact | section-9 file |
| 9.2 | The map $g(a/b)=((a+1)/(b+1))^2$: only fixed point $1/1$, hubs $1/4$ and $4/1$, same dichotomy | no new constant | exact (rational orbits) | section-9 file |
| 9.3 | $L=\lim a(n)$ for $a(n+1)=(a(n)^n+1)^{1/n}$, $a(1)=1$ (terms $1,2,\sqrt5,2.3008,\dots$) | 2.331810148643664256207362... | numerical, 25 digits shown (100 computed) | section-9 file |

## Verification (2026-12-10)

The numerical values in this folder were double-checked on 2026-12-10 by recomputing them independently from their definitions (mpmath, sympy, exact rational arithmetic) and comparing each with the value printed in the docs, to the number of digits shown. All matched except the three items listed under "Discrepancies".

Recomputed and confirmed:
- Section 1: $x^*$, $x_2^*$, $x_3^*$ (the $x_2^*$ and $x_3^*$ long digit strings too); the $x^*(\alpha)$ table for $\alpha=\tfrac14,\tfrac12,\tfrac34,1,\tfrac32,2,3,5,10,20$; the critical-orbit samples for 1.1, 1.2, 1.3 and the 1.3 ratio $n(f_n-1)/\ln n$.
- Section 2: $a$, $AB$, $\pi/\sqrt{AB}$, $C_1$, $\kappa_1,\dots,\kappa_7$ and the predicted $C_i$, the list $a_n$ for $n=0,\dots,18$, and the relation $a^{(4)}(n)=a^{(2)}(n+2)$ for $n=0,\dots,29$.
- Section 3: all 16 Taylor coefficients (exact rationals).
- Section 5: all 221 real values of 5a.5 and their 412 compositions, the inner values 5a.3, all 36 non-real values and 80 compositions of 5a.7, all 31 real and 22 non-real rows of 5b (304 compositions), the 17 shared values of 5c, the Gudermannian values, and every count and total stated in 5a.2, 5a.8, 5b.2 and 5b.6.
- Section 6: the single-function limits and cycles of 6.3, the Dottie number, the solution of $\operatorname{sech}x=x$, and the totals 576 in 6.2 and 6.5.
- Section 7: $\mathcal T$, $\mathcal S$, $\mathcal R$ (80 digits), $G(2),G(3),G(4)$ for both stacks, all exact levels with their numerators and denominators, the digit-count lists and the error lists.
- Section 8: the continued fraction $\mathcal C$ (100 digits) and its convergents, 8.1 to about 11 digits, and in 8.3 every value in the tables of $P(z)$, $P^{-1}(y)$, $G_F(z)$ and $G_F^{-1}(y)$, with the $1/z$ columns, both reciprocal fixed points, and the Fibonacci ratios near $\varphi$.
- Section 9: $c$ and $L$, the orbits of $f$ and $g$, the terms and the closed forms, and the dichotomy on all reduced fractions $a/b$ with $a,b<40$.
- Index: all 22 long decimals and all long integers in the summary table appear verbatim in the section files.

Discrepancies found (present in the source docs, copied here unchanged, not corrected):
1. Section 1.3.1: $x^*(15)=1.000317347977789918725339$ is rounded, not truncated; recomputed $1.000317347977789918725338862\ldots$, which truncates to $\ldots725338$.
2. Section 9.1: "for example $c^4=2.2587$, $c^8=5.102$, $c^{16}=26.03$" recomputes as $2.2585$, $5.1009$, $26.019$.
3. Section 5a.1 step 11: "for 99 of the 221 distinct values, the reciprocal is also in the set" recomputes as 165 values (164 in 82 reciprocal pairs, plus the value 1).

Not recomputed (statements of method, heuristics, observations and external facts): the 576-map classification counts and the real-solution counts of section 6, the starting-point behaviour in 6.3 to 6.6, the small-$\alpha$ table and gap estimate of 1.3.1, the sensitivity (offset) tables of section 1, the OEIS identifications and the references in 8.3.2.
