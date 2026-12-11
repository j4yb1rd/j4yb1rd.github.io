# Constants (index)

Running log of constants derived while exploring integer sequences and related recursions. Each entry gives the value, the definition, how it was obtained, the code, how confident the result is, and the date; the full write-ups are in the section files listed below, and this index keeps one summary row per constant. All decimal constants are truncated (not rounded) to 25 significant digits.

## Files

Each section is its own file in this folder:

| Section | File | Contents |
|---------|------|----------|
| 1 | [`section-1-critical-starting-values`](section-1-critical-starting-values.md) | Critical starting values of recursions: 1.1 $$(1+1/n)$$ tower, 1.2 squaring recursion, 1.3 power-and-divide recursion, 1.3.1 the family with $$n^\alpha$$ |
| 2 | [`section-2-critical-tetration-base`](section-2-critical-tetration-base.md) | Critical tetration base $$e^{1/e}$$ and its bottleneck constants, 2.1 to 2.5 |
| 5 | [`constants-section-5`](constants-section-5.md), [`constants-section-5-part-2`](constants-section-5-part-2.md) | Compositions $$f(g(1))$$ and $$f(g(0))$$ of the 24 trigonometric and hyperbolic functions (5a to 5c) |
| 6 | [`constants-section-6`](constants-section-6.md) | Limits of repeated application of the 24 functions (6.1 to 6.7) |
| 7 | [`section-7-stacking-constants`](section-7-stacking-constants.md) | Stacking constants 7.1 to 7.3 |
| 8 | [`section-8-prime-constants-and-continued-fraction`](section-8-prime-constants-and-continued-fraction.md) | The alternating prime sum 8.1 and the self-referential continued fraction 8.2 |
| 8.3 | [`section-8-3-prime-constant-and-sums-over-a-set`](section-8-3-prime-constant-and-sums-over-a-set.md) | 8.3.1 the prime generating function $$P(z)$$ at $$z=1/b$$ (table of values) with 8.3.1.1 its reciprocal fixed point and inverse function; 8.3.2 generating functions over a set $$G_S(z)=\sum_{s\in S}z^s$$ with references, 8.3.2.1 examples, 8.3.2.1.1 the Fibonacci numbers |
| 9 | [`section-9-mediant-square-maps-and-root-recurrences`](section-9-mediant-square-maps-and-root-recurrences.md) | Mediant-square maps $$f$$ and $$g$$ (only fixed point $$1/1$$), the doubling constant of A003095, and the limit $$L$$ of the root recurrence 9.1 to 9.3 |

## Summary table

| # | Constant | Value | Status | Source doc |
|---|----------|-------|--------|------------|
| 1.1 | $$x^*$$, critical start of the $$(1+1/n)$$ tower | 2.424115971558602711993885... | numerical, 25 digits shown | [section-1 file](section-1-critical-starting-values.md) |
| 1.2 | $$x_2^*$$, critical start of the recursion $$f(x,n)=f(x,n-1)^2-1/n$$ | 1.521890386864231504980418... | numerical, 25 digits shown (about 65 reliable) | [section-1 file](section-1-critical-starting-values.md) |
| 1.3 | $$x_3^*$$, critical start of the recursion $$f(x,n)=f(x,n-1)^n/n$$ | 1.829024679563571864389572... | numerical, 25 digits shown (about 200 reliable) | [section-1 file](section-1-critical-starting-values.md) |
| 1.3.1 | $$x^*(\alpha)$$, critical start of $$f(x,n)=f(x,n-1)^{n^\alpha}/n^\alpha$$ (1.3 is $$\alpha=1$$) | $$\alpha=\tfrac12$$: 2.094329946125404505905751...; $$\alpha=2$$: 1.510818761302449143124759...; $$x^*\to1$$ as $$\alpha\to\infty$$, $$\to e$$ as $$\alpha\to0^+$$ | numerical, 25 digits shown (about 57 reliable) | [section-1 file](section-1-critical-starting-values.md) |
| 2.1 | $$a = e^{1/e}$$, critical tower base | 1.4446678610 | exact | power-tower-bottleneck |
| 2.2 | $$A = 1/(2e)$$, $$B = e^2/a$$, $$AB = \tfrac12 e^{1-1/e}$$ | $$AB$$ = 0.940798 | exact | power-tower-bottleneck |
| 2.3 | $$K^*$$ constant $$\pi/\sqrt{AB}$$ | 3.2389 | asymptotic, matches numerics | power-tower-bottleneck |
| 2.4 | $$a_n$$ constant $$C_1$$ | 1.619465 | asymptotic, matches numerics | power-tower-bottleneck |
| 2.5 | $$\kappa_1,\dots,\kappa_7$$ and $$C_i$$ | see section 2.5 | exact (closed forms) | power-tower-bottleneck |
| 5a | Values $$f(g(1))$$ for $$f,g$$ among the 24 trigonometric, inverse trigonometric, hyperbolic and inverse hyperbolic functions | 221 distinct real values, 36 distinct non-real values, 84 undefined | numerical (first 25 digits kept), closed forms exact | [constants-section-5](constants-section-5.md) |
| 5b | Values $$f(g(0))$$ and the base values $$f(0)$$ for the same 24 functions | 31 distinct real values (5 closed forms), 22 distinct non-real values, 272 undefined | numerical (first 25 digits kept), closed forms exact | [constants-section-5-part-2](constants-section-5-part-2.md) |
| 5c | Real values common to the lists of 5a and 5b | 17 shared real values (0, 1, π/2 and 14 values $$f(\pi/2)$$) | numerical (first 25 digits kept) | [constants-section-5-part-2](constants-section-5-part-2.md) |
| 6 | Limits of repeated application $$f(f(\cdots))$$ and $$f(g(f(g(\cdots))))$$ of the 24 functions, with the real solutions of $$x=f(g(x))$$ | 576 nests: 155 single limit, 94 cycles, 163 start-dependent, 96 identity-like, 53 aperiodic, 11 divergent, 4 undetermined | numerical (first 25 digits kept), zeros exact | [constants-section-6](constants-section-6.md), compositions-and-iterations-table-2 to -table-5, compositions-and-iterations-table-1 (C labels) |
| 7.1 | Inverted stacking constant $$\mathcal T$$, limit of $$g(n,k)=n+g(n+1,k-1)/g(n+2,k-1)$$ at $$n=1$$; levels 1, 5/3, 131/76, ... | 1.728755218358345774717517... | numerical, 25 digits shown (80 computed) | [section-7 file](section-7-stacking-constants.md) |
| 7.2 | Stacking constant $$\mathcal S=G(1)$$, limit of $$g(n,k)=n+g(n+2,k-1)/g(n+1,k-1)$$, with numerators $$p_k$$ and denominators $$q_k$$ of the levels $$S_k=p_k/q_k$$ | $$\mathcal S$$ = 2.296418682479249148856745...; $$p$$: 1, 5, 91, 98249, 134164682343, ...; $$q$$: 1, 2, 40, 42744, 58428089600, ... | numerical, 25 digits shown (60 computed); numerators and denominators exact | [section-7 file](section-7-stacking-constants.md) |
| 7.3 | Ratio $$\mathcal R=\lim g(1,k)/g(2,k)$$ of the inverted stack; levels 1/2, 20/33, 18995/30704, ... | 0.6199540817710530130162370... | numerical, 25 digits shown (80 computed) | [section-7 file](section-7-stacking-constants.md) |
| 8.1 | $$\sum_{k\ge1}(-1)^{k+1}/p_k$$, alternating sum of prime reciprocals (OEIS A078437) | 0.26960635197167... | known (A078437); our computation agrees to 10 digits | [section-8 file](section-8-prime-constants-and-continued-fraction.md) |
| 8.2 | $$\mathcal C$$, self-referential continued fraction (decimal expansion A402040, numerators A402041, denominators A402042) | 1.488869067977066594121068... | numerical, 25 digits shown (100 computed) | [section-8 file](section-8-prime-constants-and-continued-fraction.md) |
| 8.3.1a | $$P(1/2)=\sum_p 2^{-p}$$, binary prime constant (OEIS A051006) | 0.4146825098511116602481096... | known (A051006, checked against oeisdata); numerical, 25 digits shown (60 computed) | [section-8.3 file](section-8-3-prime-constant-and-sums-over-a-set.md) |
| 8.3.1b | $$P(1/10)=\sum_p 10^{-p}$$ | 0.011010100010100010100010000010... | exact; its digits are OEIS A010051 | [section-8.3 file](section-8-3-prime-constant-and-sums-over-a-set.md) |
| 8.3.1.1 | Reciprocal fixed point $$z^*$$ of $$P$$, defined by $$zP(z)=1$$, and $$P^{-1}(1)$$, $$P^{-1}(2)$$ | $$z^*$$ = 0.7386489950969010697935785... ($$1/z^*$$ = 1.353823002045529220263318...); $$P^{-1}(1)$$ = 0.6774017761306604279763063...; $$P^{-1}(2)$$ = 0.8111730840925220012535158... | numerical, 25 digits shown; uniqueness exact (monotonicity); not looked up in the OEIS | [section-8.3 file](section-8-3-prime-constant-and-sums-over-a-set.md) |
| 8.3.2.1.1 | Fibonacci generating function $$G_F(z)=\sum_{k\ge1}z^{F_k}$$ (1 counted twice): $$G_F(1/2)$$, reciprocal fixed point $$z_F^*$$ ($$zG_F(z)=1$$), $$G_F^{-1}(1)$$, $$G_F^{-1}(2)$$ | $$G_F(1/2)$$ = 1.410278797207865891794043...; $$z_F^*$$ = 0.5740921806145681463572828... ($$1/z_F^*$$ = 1.741880544217647595834427...); $$G_F^{-1}(1)$$ = 0.3897080988389548972338269...; $$G_F^{-1}(2)$$ = 0.6239700747283154535125301... | numerical, 25 digits shown (70 to 90 computed); $$G_F(1/2)$$ is the Fibonacci binary number (OEIS A084119, transcendental per its comment); the rest not looked up in the OEIS | [section-8.3 file](section-8-3-prime-constant-and-sums-over-a-set.md) |
| 9.1 | $$c=\lim a(n)^{1/2^n}$$ for $$a(n+1)=a(n)^2+1$$, $$a(0)=0$$ (A003095); the map $$f(a/b)=(a^2+1)/(b^2+1)$$ reduced has $$1/1$$ as its only fixed point, every other positive rational tends to 0 or $$\infty$$ | $$c$$ = 1.225902443528748538627947... (OEIS A076949) | known (A076949, checked against oeisdata); numerical, 25 digits shown (40 computed); dichotomy exact | [section-9 file](section-9-mediant-square-maps-and-root-recurrences.md) |
| 9.2 | The map $$g(a/b)=((a+1)/(b+1))^2$$: only fixed point $$1/1$$, hubs $$1/4$$ and $$4/1$$, same dichotomy | no new constant | exact (rational orbits) | [section-9 file](section-9-mediant-square-maps-and-root-recurrences.md) |
| 9.3 | $$L=\lim a(n)$$ for $$a(n+1)=(a(n)^n+1)^{1/n}$$, $$a(1)=1$$ (terms $$1,2,\sqrt5,2.3008,\dots$$) | 2.331810148643664256207362... | numerical, 25 digits shown (100 computed) | [section-9 file](section-9-mediant-square-maps-and-root-recurrences.md) |
