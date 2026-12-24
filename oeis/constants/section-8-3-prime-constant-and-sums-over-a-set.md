## 8.3 Generating functions over a set: $$G_S(z)=\sum_{s\in S}z^{s}$$

Decimal constants are truncated (not rounded).

**Notation.** For a set $$S$$ of positive integers (or a sequence $$(s_k)$$ with repeats, counted with multiplicity) the generating function of its indicator (or counting) sequence is

$$G_S(z)=\sum_{s\in S}z^{s},\qquad 0\lt z\lt 1.$$

For the primes write $$P(z)=G_{\text{primes}}(z)=\sum_{p\ \text{prime}}z^p=z^2+z^3+z^5+z^7+z^{11}+\cdots$$, the generating function of OEIS A010051.

**Definition.** For a set $$S$$ of positive integers and real $$0\lt z\lt 1$$, $$G_S(z)=\sum_{s\in S}z^s$$. The series converges for every $$z\in(0,1)$$, since it is dominated by the geometric series. This is the ordinary generating function of the indicator sequence $$\chi_S(n)$$. The prime case is $$P=G_{\text{primes}}$$ of 8.3.1, and the plain geometric series is $$S=\mathbb N=\{1,2,3,\dots\}$$. Repeated elements are allowed and are counted with multiplicity, so $$G_S(z)=\sum_k z^{s_k}$$ over a sequence $$(s_k)$$ of positive integers, and the coefficient of $$z^n$$ is then the multiplicity of $$n$$; this is used in 8.3.2, where the value 1 occurs twice. All facts below hold for sequences with repetition as well.

**Examples.**

| $$S$$ | $$G_S(z)$$ | Note |
|-----|----------|------|
| $$\mathbb N$$ (all positive integers) | $$\dfrac{z}{1-z}$$ | geometric series |
| even numbers | $$\dfrac{z^2}{1-z^2}$$ | |
| odd numbers | $$\dfrac{z}{1-z^2}$$ | |
| multiples of $$m$$ | $$\dfrac{z^m}{1-z^m}$$ | |
| squares | $$\tfrac12\big(\vartheta_3(z)-1\big)$$ | $$\vartheta_3(q)=\sum_{n\in\mathbb Z}q^{n^2}$$, no elementary closed form |
| powers of 2 ($$2^k$$, $$k\ge0$$) | $$\sum_{k\ge0}z^{2^k}$$ | no elementary closed form; at $$z=1/2$$ the value is $$0.81642150902189\ldots$$ (Kempner's number) |
| primes | $$P(z)$$ | 8.3.1 |
| Fibonacci numbers (1 counted twice) | $$G_F(z)$$ | 8.3.2 |
| factorials | $$\sum_{k\ge1}z^{k!}$$ | 8.3.3 |
| triangular numbers | $$\psi(z)-1$$ | 8.3.4 |

**General facts.**

- **Digits.** In an integer base $$b\ge2$$ put $$z=1/b$$. The base-$$b$$ digit of $$G_S(1/b)$$ in place $$n$$ is the coefficient of $$z^n$$, which is 1 if $$n\in S$$ and 0 otherwise (for a sequence with repetition it is the multiplicity, which may exceed 1 and then carries). So the digits are the characteristic function of $$S$$ (for the primes, OEIS A010051), and $$G_S(1/b)$$ is rational exactly when $$\chi_S$$ is eventually periodic, that is, exactly when $$G_S$$ is a rational function.
- **Monotonicity.** $$G_S$$ is strictly increasing on $$(0,1)$$ for $$S$$ nonempty. If $$S\subseteq T$$ then $$G_S\le G_T$$.
- **Limits.** $$G_S(z)\to\vert S\vert $$ as $$z\to1^-$$ (infinite for infinite $$S$$), and $$G_S(z)\sim z^{\min S}$$ as $$z\to0^+$$.
- **Plain fixed points.** $$G_S(z)=z$$ holds at $$z=0$$ when $$0\notin S$$. If $$1\in S$$ and $$S$$ has another element (or 1 is counted twice), then $$G_S(z)-z\gt 0$$ on $$(0,1)$$, so there is no other fixed point there. Among the four sets below, only the primes have one in $$(0,1)$$.
- **Inverse and reciprocal fixed point.** For infinite $$S$$, $$G_S$$ is a bijection from $$(0,1)$$ onto $$(0,\infty)$$, so the inverse $$G_S^{-1}$$ exists on $$(0,\infty)$$. The solution of $$zG_S(z)=1$$ (the fixed point of $$x\mapsto G_S(1/x)$$ studied in 8.3.1.1 for the primes) exists and is unique for every infinite $$S$$ by the same argument, since $$zG_S(z)$$ is increasing from 0 to $$\infty$$.

**References and related sources** (checked on their arXiv, AMS, OEIS, MathWorld or Wikipedia pages on 2026-12-09; no source found that treats the inverse of $$G_S$$ on $$(0,1)$$ or the equation $$zG_S(z)=1$$). The sources below state their results as sums at $$1/b$$ or $$t^{-n}$$; in the notation of this section they are values $$G_S(1/b)$$ or $$G_S(1/t)$$.

Papers:

- A. J. Kempner, *On transcendental numbers*, Trans. Amer. Math. Soc. 17 (1916), 476–482, doi:10.1090/S0002-9947-1916-1501054-4. The first proof that $$\sum 2^{-2^n}$$ is transcendental.
- B. Adamczewski, *The many faces of the Kempner number*, arXiv:1303.1685 (2013); survey of five proofs, also cited as J. Integer Sequences 16 (2013), article 13.2.15.
- K. Mahler, transcendence of $$\sum\alpha^{k^n}$$ for algebraic $$0\lt \vert \alpha\vert \lt 1$$ (as described in RIMS Kôkyûroku 1806; the original paper was not checked).
- G. H. Hardy and E. M. Wright, *An Introduction to the Theory of Numbers*; the source cited by Wikipedia for the irrationality of the prime constant (not checked directly). Whether the prime constant is transcendental: no source found.
- P. Erdős, *On arithmetical properties of Lambert series*, J. Indian Math. Soc. (N.S.) 12 (1948), 63–66; irrationality of $$\sum d(n)/t^n$$ for integer $$\vert t\vert \gt 1$$ (the Erdős–Borwein constant for $$t=2$$).
- K. Pratt, *The irrationality of a prime factor series under a prime tuples conjecture*, arXiv:2409.15185 (2024); $$\sum\omega(n)/2^n$$, which equals $$\sum_p 1/(2^p-1)$$ (OEIS A262153). Conditional on a prime $$k$$-tuples conjecture.
- H. Wang, *Sparse polynomial-weighted expansions*, arXiv:2606.24972 (June 2026, v4, preprint without journal reference); rationality of $$\sum_{n\in S}p(n)b^{-n}$$ forces positive lower density on $$S$$.

Websites:

- MathWorld, *Prime Constant* (https://mathworld.wolfram.com/PrimeConstant.html): gives the constant as $$\sum 1/2^{p_k}=0.4146825098511116602481\ldots=P(1/2)$$ and cites OEIS A010051, A051006 and a Numberphile video, *The Prime Constant*, Oct. 6, 2024. MathWorld, *Erdős–Borwein Constant*, covers the sum $$\sum 1/(2^n-1)$$ and its irrationality results.
- OEIS: A051006 (prime constant, also cites a Michael Penn video, *What is the prime constant and is it irrational?*, 2022), A010051 (characteristic function of the primes), A262153 ($$\sum_p 1/(2^p-1)$$), and A120219 and A120220 (the negative fixed point $$-0.8267323144\ldots$$ and the positive fixed point $$0.55785865376795666\ldots$$ of $$P(z)=z$$, that is $$\sum_p z^p=z$$). This is the plain fixed-point equation of the generating function, related to but different from the equation $$zP(z)=1$$ of 8.3.1.1.
- Wikipedia, *Prime constant* and *Kempner number*.
- An informal PhysicsForums thread, *Series of exponential prime reciprocals*, computes $$\sum_p e^{-p}\approx0.19279118970439518=P(1/e)$$, which agrees with the table in 8.3.1 to 16 digits.

**Confidence.** The closed forms and the general facts are standard and exact; the digits of Kempner's number were summed by hand through $$2^{-32}$$ and agree with the known value.

**Date.** 2026-12-09.

**Subsections.** 8.3.1 the primes, 8.3.2 the Fibonacci numbers, 8.3.3 the factorials, 8.3.4 the triangular numbers. Each set is treated with the same items: the values $$G_S(z)$$, the solution of $$zG_S(z)=1$$ and the inverse values $$G_S^{-1}(y)$$.

### 8.3.1 The prime generating function at $$z=1/b$$

**Definition.** $$P(1/2)=\tfrac1{2^2}+\tfrac1{2^3}+\tfrac1{2^5}+\tfrac1{2^7}+\tfrac1{2^{11}}+\cdots$$ and $$P(1/10)=\tfrac1{10^2}+\tfrac1{10^3}+\tfrac1{10^5}+\cdots$$. The definition extends to every real $$z\in(0,1)$$ by $$P(z)=\sum_p z^p$$.

Sixty digits of $$P(1/2)$$: 0.414682509851111660248109622154307708365774238137916977868245.

**Table of values** (25 significant digits, truncated; primes below 40000 summed at 70-digit precision, neglected tail below $$z^{40000}$$):

| $$z$$ | $$P(z)$$ |
|-----|--------|
| $$1/\sqrt2$$ | 1.156421078088227923460633 |
| $$1/\varphi$$, $$\varphi=(1+\sqrt5)/2$$ | 0.7499939906128035112440881 |
| $$1/2$$ | 0.4146825098511116602481096 |
| $$1/e$$ | 0.1927911897043951450421501 |
| $$1/3$$ | 0.1527269027257224715281754 |
| $$1/\pi$$ | 0.1371753226889183445020682 |
| $$1/4$$ | 0.07916285103785014967177111 |
| $$1/5$$ | 0.04833282130056323269166347 |
| $$1/6$$ | 0.03253958330852554404926005 |
| $$1/7$$ | 0.02338432896035373990985982 |
| $$1/8$$ | 0.01760911953351796538527849 |
| $$1/9$$ | 0.01373456532005491924314717 |
| $$1/10$$ | 0.01101010001010001010001000 |

**Background.** In base $$b$$ the digit in place $$n$$ is 1 when $$n$$ is prime and 0 otherwise. That digit sequence is OEIS A010051, the coefficient sequence of $$P$$ (pointed out by the user on 2026-11-11). So the digits of $$P(1/10)$$ are exactly A010051 and need no new sequence of their own. $$P(1/2)$$ is the known prime constant, OEIS A051006; its binary expansion is also A010051. The expansion is not eventually periodic, so $$P(1/b)$$ is irrational for every integer $$b\ge2$$ (the coefficient sequence of a rational function would be eventually periodic).

**How obtained.** Direct summation over the primes below 2000 with Decimal at 60 digits (the tail is below $$2^{-2000}$$). The table above was computed later with mpmath over the primes below 40000.

**Confidence.** Exact definition; digits numerical, matching A051006 as recalled (and checked against the oeisdata entry on 2026-12-09). The table values are numerical and were not looked up in the OEIS.

**Date.** 2026-11-11; table 2026-12-09.

#### 8.3.1.1 The reciprocal fixed point and the inverse function $$P^{-1}$$

**Setting.** On $$(0,1)$$ the function $$P(z)=\sum_p z^p$$ is strictly increasing and continuous, with $$P(z)\to0$$ as $$z\to0^+$$ (indeed $$P(z)\sim z^2$$) and $$P(z)\to\infty$$ as $$z\to1^-$$ (since $$\sum 1/p$$ diverges, so there are infinitely many terms). So $$P$$ is a bijection from $$(0,1)$$ onto $$(0,\infty)$$, and the inverse $$P^{-1}:(0,\infty)\to(0,1)$$ is defined for every $$y\gt 0$$. It is strictly increasing, with $$P^{-1}(y)\to1$$ as $$y\to\infty$$ and $$P^{-1}(y)\sim\sqrt y$$ as $$y\to0^+$$.

**Fixed point.** The equation $$zP(z)=1$$, that is $$P(z)=1/z$$. The function $$zP(z)$$ is increasing, so there is a unique solution:

$$z^*=0.7386489950969010697935785\ldots,\qquad P(z^*)=1/z^*=1.353823002045529220263318\ldots$$

Equivalently $$P^{-1}(1/z^*)=z^*$$. This is a different equation from the plain fixed point $$P(z)=z$$ of the generating function, whose solutions are the constants of OEIS A120219 and A120220 (see the related sources in 8.3.2).

**Plain fixed point.** $$P(z)=z$$ has exactly one solution in $$(0,1)$$, since $$P(z)/z$$ is increasing from 0 to $$\infty$$: $$z=0.5578586537679566635772596\ldots$$ (OEIS A120220).

**Values of $$P^{-1}(y)$$** (25 significant digits, truncated), the unique $$z\in(0,1)$$ with $$\sum_p z^p=y$$.

| $$y$$ | $$P^{-1}(y)$$ |
|-----|-------------|
| 1 | 0.6774017761306604279763063 |
| $$\sqrt2$$ | 0.7472067057825188800214022 |
| $$\varphi$$ | 0.7729840172567032657965951 |
| 2 | 0.8111730840925220012535158 |
| $$e$$ | 0.8598574443348593624081982 |
| 3 | 0.8736067184518358702422700 |
| $$\pi$$ | 0.8797040352471153033333907 |
| 4 | 0.9081521742494457310843358 |
| 5 | 0.9293669646165895478749290 |
| 6 | 0.9433920283300476065011307 |
| 7 | 0.9532009619361636881339957 |
| 8 | 0.9603732489532869631725859 |
| 9 | 0.9658080722580752654462040 |
| 10 | 0.9700471327280856414564276 |

The rows for $$y=1$$ and $$y=2$$ solve $$P(z)=1$$ and $$P(z)=2$$. Since $$P^{-1}$$ is increasing and $$P(z^*)=1/z^*=1.3538\ldots$$, only the row $$y=1$$ lies below $$z^*$$; every row with $$y\gt 1.3538\ldots$$ (that is, all the others, starting with $$y=\sqrt2$$) lies above it.

**Code.** Mathematica (single line, not run in Mathematica from this session; the Python below was run; 4203 is the number of primes below 40000; `inv` and `fix` use 250 steps of bisection on $$(0,1)$$, which is monotone and so safe):

```
P[z_]:=Total[z^Prime[Range[4203]]]; inv[y_]:=Module[{lo=0`80,hi=1`80,mid},Do[mid=(lo+hi)/2; If[P[mid]>y,hi=mid,lo=mid],{250}]; (lo+hi)/2]; fix:=Module[{lo=0`80,hi=1`80,mid},Do[mid=(lo+hi)/2; If[mid P[mid]>1,hi=mid,lo=mid],{250}]; (lo+hi)/2]; {fix,1/fix,Table[inv[y],{y,{1,2,Sqrt[2],GoldenRatio,E,3,Pi,4,5,6,7,8,9,10}}]}
```

Python:

```python
import math
from mpmath import mp, mpf, findroot, nstr, e, pi, sqrt, log, exp
from sympy import primerange
mp.dps = 70
P = list(primerange(2, 400000))
def g(z):
    z = mpf(z); lz = log(z); n = int(float(150 / -lz)) + 10
    return sum(exp(p * lz) for p in P if p <= n)
def g_float(z):
    lz = math.log(z); n = int(40 / -lz) + 10
    return sum(math.exp(p * lz) for p in P if p <= n)
def inv(y):
    lo, hi = 1e-9, 1 - 1e-9
    for _ in range(80):
        m = (lo + hi) / 2
        lo, hi = (lo, m) if g_float(m) > float(y) else (m, hi)
    z0 = mpf((lo + hi) / 2)
    return findroot(lambda z: g(z) - y, (z0, z0 * (1 + mpf(10) ** -8)), solver='secant', tol=mpf(10) ** -50, maxsteps=80)
lo, hi = mpf('0.05'), mpf('0.99')
for _ in range(200):
    m = (lo + hi) / 2
    lo, hi = (lo, m) if g(m) * m > 1 else (m, hi)
print('fixed z', nstr((lo + hi) / 2, 30), 'x', nstr(2 / (lo + hi), 30))
for y in [mpf(1), mpf(2), sqrt(2), (1 + sqrt(5)) / 2, e, mpf(3), pi] + [mpf(k) for k in range(4, 11)]:
    z = inv(y)
    print(nstr(y, 8), nstr(z, 30), nstr(1 / z, 30))
```

**Confidence.** Numerical: the residual $$\vert P(z)-y\vert $$ at each root is below $$10^{-69}$$ with the tail neglected far below that; uniqueness follows from monotonicity. The values were not looked up in the OEIS, so whether any of these constants has an entry is unknown.

**Date.** 2026-12-09.

### 8.3.2 The Fibonacci numbers

**Definition.** Take the Fibonacci sequence $$F_1=F_2=1$$, $$F_{k+1}=F_k+F_{k-1}$$, that is $$1,1,2,3,5,8,13,21,\dots$$, with the value 1 counted twice (once for $$F_1$$, once for $$F_2$$). Write $$G_F=G_{(F_k)}$$, so

$$G_F(z)=\sum_{k\ge1}z^{F_k}=2z+z^2+z^3+z^5+z^8+z^{13}+\cdots.$$

**Convention.** Counting the value 1 twice follows OEIS: A084119 is defined as $$\sum_{k\gt 0}2^{-F(k)}$$, so the sum includes both $$F(1)=1$$ and $$F(2)=1$$. Counting 1 only once would give $$G_F(z)-z$$, for example $$G_F(1/2)-\tfrac12=0.9102787972\ldots$$.

**OEIS.** At $$z=1/2$$ this is the Fibonacci binary number of OEIS A084119, $$\sum_{k\gt 0}2^{-F(k)}$$, so $$G_F(1/2)=1.4102787972078658917940430\ldots$$ exactly. Related constants on OEIS pages:

- A124091, the Fibonacci binary constant $$\sum_{i\ge0}2^{-F(i)}$$ (from $$F(0)=0$$ on), equals $$G_F(1/2)+1=2.4102787972\ldots$$.
- A010056, the characteristic function of the Fibonacci numbers (offset 0, $$a(0)=1$$), read as a binary number $$\sum_{k\ge0}a(k)/2^k$$, gives $$1.9102787972\ldots=G_F(1/2)+\tfrac12$$.

The Fibonacci binary number is transcendental (A084119 comment, with reference to Bailey, Borwein, Crandall and Pomerance, *On the binary expansions of algebraic numbers*, J. Théor. Nombres Bordeaux 16 (2004), 487–518), so $$G_F(1/2)$$ is transcendental. For other bases no source was checked.

**Digits.** For an integer base $$b\ge3$$ the digit of $$G_F(1/b)$$ in place $$n$$ is the coefficient of $$z^n$$ in $$G_F$$, namely $$a(n)+[n=1]$$, where $$a$$ is A010056: it is 2 in place 1 and the characteristic function of the Fibonacci numbers elsewhere, so the digits are 2, 1, 1, 0, 1, 0, 0, 1, 0, 0, 0, 0, 1, ... (the digit 1 in places 2, 3, 5, 8, 13). For $$b=2$$ the digit 2 in place 1 carries and $$G_F(1/2)=1.0110100100001\ldots_2$$.

**Setting.** The sequence is infinite, so by 8.3 $$G_F$$ is a strictly increasing bijection from $$(0,1)$$ onto $$(0,\infty)$$ and $$G_F^{-1}$$ exists on all of $$(0,\infty)$$. Because the Fibonacci numbers grow exponentially, only about $$\log_\varphi\!\big(1/(1-z)\big)$$ terms are not yet negligible near $$z=1$$, so $$G_F(z)$$ grows only logarithmically in $$1/(1-z)$$ as $$z\to1^-$$. Heuristically this makes $$1-G_F^{-1}(y)$$ shrink geometrically in $$y$$. This is visible in the table below: the ratios $$(1-G_F^{-1}(y))/(1-G_F^{-1}(y+1))$$ for $$y=4,\dots,9$$ are 1.6170, 1.6173, 1.6175, 1.6177, 1.6178, 1.6179, approaching $$\varphi\approx1.6180$$ from below. This is a numerical observation, not proved.

**Values $$G_F(z)$$** (25 significant digits, truncated):

| $$z$$ | $$G_F(z)$$ |
|-----|----------|
| $$1/\sqrt2$$ | 2.518790360347975493216790 |
| $$1/\varphi$$ | 1.967518459747886047220993 |
| $$1/2$$ | 1.410278797207865891794043 |
| $$1/e$$ | 0.9279569046620139947537961 |
| $$1/3$$ | 0.8190830842636127596948290 |
| $$1/\pi$$ | 0.7735659889050111585833747 |
| $$1/4$$ | 0.5791168361904510675264876 |
| $$1/5$$ | 0.4483225608192020971520017 |
| $$1/6$$ | 0.3658699370145324286092042 |
| $$1/7$$ | 0.3090975733697484143142645 |
| $$1/8$$ | 0.2676087021845887649025910 |
| $$1/9$$ | 0.2359566016658257219685058 |
| $$1/10$$ | 0.2110100100001000000010000 |

**Reciprocal fixed point.** The unique $$z_F^*$$ with $$z_F^*\,G_F(z_F^*)=1$$:

$$z_F^*=0.5740921806145681463572828\ldots,\qquad G_F(z_F^*)=1/z_F^*=1.741880544217647595834427\ldots$$

**Plain fixed point.** $$G_F(z)=z$$ has no solution in $$(0,1)$$, since $$G_F(z)-z$$ is a sum of positive terms.

For comparison, the value for the primes is $$z^*=0.7386\ldots$$ (8.3.1.1).

**Values $$G_F^{-1}(y)$$** (25 significant digits, truncated), the unique $$z\in(0,1)$$ with $$\sum_{k\ge1}z^{F_k}=y$$.

| $$y$$ | $$G_F^{-1}(y)$$ |
|-----|---------------|
| 1 | 0.3897080988389548972338269 |
| $$\sqrt2$$ | 0.5009522151222566994218721 |
| $$\varphi$$ | 0.5478263097126549049976647 |
| 2 | 0.6239700747283154535125301 |
| $$e$$ | 0.7339092816670350894643834 |
| 3 | 0.7676208345663748285987359 |
| $$\pi$$ | 0.7829119128193299358016933 |
| 4 | 0.8562947431722794309453598 |
| 5 | 0.9111298269363411275270125 |
| 6 | 0.9450487655382322229709153 |
| 7 | 0.9660269116970205832737588 |
| 8 | 0.9789988398775056842700328 |
| 9 | 0.9870187271633591655902409 |
| 10 | 0.9919764117488255639585000 |

The rows for $$y=1$$ and $$y=2$$ solve $$G_F(z)=1$$ and $$G_F(z)=2$$. Since $$G_F^{-1}$$ is increasing and $$G_F(z_F^*)=1/z_F^*=1.7418\ldots$$, the rows for $$y=1$$, $$y=\sqrt2$$ and $$y=\varphi$$ lie below $$z_F^*$$, and the rows for $$y=2$$ and all larger $$y$$ lie above it.

**Code.** Mathematica (single line, not run in Mathematica from this session; the Python below was run; `Fibonacci[Range[1,300]]` gives $$1,1,2,3,5,\dots$$ with 1 twice and 300 terms are far more than enough; bisection on $$(0,1)$$ as in 8.3.1.1):

```
G[z_]:=Total[z^Fibonacci[Range[1,300]]]; inv[y_]:=Module[{lo=0`90,hi=1`90,mid},Do[mid=(lo+hi)/2; If[G[mid]>y,hi=mid,lo=mid],{300}]; (lo+hi)/2]; fix:=Module[{lo=0`90,hi=1`90,mid},Do[mid=(lo+hi)/2; If[mid G[mid]>1,hi=mid,lo=mid],{300}]; (lo+hi)/2]; {fix,1/fix,G/@(1/{2,3,4,5,6,7,8,9,10,E,Pi,Sqrt[2],GoldenRatio}),inv/@{1,2,Sqrt[2],GoldenRatio,E,3,Pi,4,5,6,7,8,9,10}}
```

Python:

```python
from mpmath import mp, mpf, e, pi, sqrt, nstr, log, exp
mp.dps = 90
F = [1, 1, 2]
while len(F) < 400:
    F.append(F[-1] + F[-2])
def G(z):
    z = mpf(z); lz = log(z); s = mpf(0)
    for f in F:
        t = exp(f * lz)
        s += t
        if t < mpf(10) ** -85: break
    return s
def bis(g, lo, hi, it=330):
    lo, hi = mpf(lo), mpf(hi)
    for _ in range(it):
        m = (lo + hi) / 2
        lo, hi = (lo, m) if g(m) > 0 else (m, hi)
    return (lo + hi) / 2
phi = (1 + sqrt(5)) / 2
for n, x in [(2, 2), (3, 3), (4, 4), (5, 5), (6, 6), (7, 7), (8, 8), (9, 9), (10, 10), ('e', e), ('pi', pi), ('sqrt2', sqrt(2)), ('phi', phi)]:
    print('G(1/%s)' % n, nstr(G(1 / mpf(x)), 30))
zf = bis(lambda z: z * G(z) - 1, '0.0000001', '0.9999999')
print('fixed z', nstr(zf, 30), 'x', nstr(1 / zf, 30))
for n, y in [('1', 1), ('2', 2), ('sqrt2', sqrt(2)), ('phi', phi), ('e', e), ('3', 3), ('pi', pi)] + [(str(k), k) for k in range(4, 11)]:
    z = bis(lambda t, y=y: G(t) - y, '0.0000001', '0.9999999999')
    print(n, nstr(z, 30), nstr(1 / z, 30))
```

**References.** OEIS A084119 (Fibonacci binary number), A124091 (Fibonacci binary constant), A010056 (characteristic function of the Fibonacci numbers), checked on their OEIS pages on 2026-12-09. Note: in the fetched view of A084119 and A124091 the listed data digits did not match the stated values (they began 5, 1, 6, 1, 2, 3, 3), so the identification rests on the names, the comments and the example line of A124091 ($$2.41027879720786589179404302\ldots$$), not on the data field.

**Confidence.** Numerical at 70 to 90-digit working precision with the tail neglected below $$10^{-85}$$; the residual $$\vert G_F(z)-y\vert $$ at each root is below $$10^{-69}$$; uniqueness by monotonicity. $$G_F(1/2)=1.41027879720786589179404302\ldots$$ agrees with the example line of A124091 minus 1 to 25 digits. The other values were not looked up in the OEIS.

**Date.** 2026-12-09.

### 8.3.3 The factorial numbers

**Definition.** Take the set $$S=\{k!:k\ge1\}=\{1,2,6,24,120,\dots\}$$ (OEIS A000142 from $$k=1$$, so the value 1 is counted once). Then

$$G_S(z)=\sum_{k\ge1}z^{k!}=z+z^2+z^6+z^{24}+z^{120}+\cdots.$$

**Values and OEIS entries.** In base $$b$$ the digit of $$G_S(1/b)$$ in place $$n$$ is 1 when $$n$$ is a factorial and 0 otherwise, for every base $$b\ge2$$. The digit string is therefore the characteristic function A012245 (offset 1), read as a base-$$b$$ number: $$0.1100010\ldots_b$$. The values (25 significant digits, truncated) and the entries found:

| $$z$$ | $$G_S(z)$$ | OEIS |
|---|---|---|
| $$1/\sqrt2$$ | 1.332350921811547525268206 | not searched |
| $$1/\varphi$$ | 1.055737734876519664080969 | not searched |
| $$1/2$$ | 0.7656250596046447753906250 | A092874 (the "binary" Liouville number, this exact value); A076187 is the variant $$\sum_{k\ge0}2^{-k!}=G_S(1/2)+\tfrac12=1.2656250596\ldots$$ |
| $$1/e$$ | 0.5056934766224727173553594 | not searched |
| $$1/3$$ | 0.4458161865604680038295105 | none found |
| $$1/\pi$$ | 0.4206712313005948805489516 | not searched |
| $$1/4$$ | 0.3127441406250035527136788 | none found |
| $$1/5$$ | 0.2400640000000000167772160 | none found |
| $$1/6$$ | 0.1944658779149519892371056 | none found |
| $$1/7$$ | 0.1632738059822012936838740 | none found |
| $$1/8$$ | 0.1406288146972656250002117 | none found |
| $$1/9$$ | 0.1234586717998799490442149 | none found |
| $$1/10$$ | 0.1100010000000000000000010 | A012245 (Liouville's number, $$\sum_{k\ge1}10^{-k!}$$); A058304 (its continued fraction) |

The searches covered the leading digits of $$G_S(1/b)$$ and of the variant $$\sum_{k\ge0}b^{-k!}=G_S(1/b)+1/b$$ (1 counted twice) in the OEIS data, using a local copy of the oeisdata repository, on 2026-12-12. No entry was found for $$b=3,\dots,9$$ or for the variants at $$b\ge3$$. The denominators $$b^{k!}$$ are listed for some bases: A050923 ($$2^{k!}$$), A100731 ($$3^{k!}$$), A101407 ($$4^{k!}$$), A220078 ($$5^{k!}$$), A220079 ($$7^{k!}$$).

**Reciprocal fixed point.** The unique $$z^*$$ with $$z^*G_S(z^*)=1$$:

$$z^*=0.7219464731346936242441774\ldots,\qquad G_S(z^*)=1/z^*=1.385144241591758426665315\ldots$$

**Plain fixed point.** $$G_S(z)=z$$ has no solution in $$(0,1)$$, since $$G_S(z)-z$$ is a sum of positive terms.

No OEIS entry was found for either number.

**Values $$G_S^{-1}(y)$$** (25 significant digits, truncated), the unique $$z\in(0,1)$$ with $$\sum_{k\ge1}z^{k!}=y$$.

| $$y$$ | $$G_S^{-1}(y)$$ |
|-----|---------------|
| 1 | 0.5974953925664336238747139 |
| $$\sqrt2$$ | 0.7298534604324043525253300 |
| $$\varphi$$ | 0.7804257153708170122180239 |
| 2 | 0.8550042746039144424652853 |
| $$e$$ | 0.9382849481023419323215639 |
| 3 | 0.9573256541768495688263852 |
| $$\pi$$ | 0.9649337263109159120668274 |
| 4 | 0.9900408544384582116344365 |
| 5 | 0.9981361562120904806479156 |
| 6 | 0.9997102073998816022825825 |
| 7 | 0.9999613406610309976275761 |
| 8 | 0.9999954720765409077061795 |
| 9 | 0.9999995266971969317556998 |
| 10 | 0.9999999552972751917501290 |

The row $$y=1$$ is OEIS A079459, the constant $$C$$ with $$\sum_{k\ge1}C^{k!}=1$$. The related A363290 is the number $$x=1/z$$ with $$\sum_{k\ge0}z^{k!}=1$$ (1 counted twice), which is a different equation. Since $$z^*=0.7219\ldots$$, the rows $$y=1$$, $$y=\sqrt2$$ and $$y=\varphi$$ lie below $$z^*$$ and all others lie above it. The factorials grow so fast that $$G_S$$ increases extremely slowly near $$z=1$$: $$G_S^{-1}(10)=1-4.47\ldots\times10^{-8}$$.

**Code.** Mathematica (single line, not run in Mathematica from this session; the Python below was run; 60 factorials are far more than enough; bisection on $$(0,1)$$ as in 8.3.1.1):

```
G[z_]:=Total[z^Factorial[Range[1,60]]]; inv[y_]:=Module[{lo=0`90,hi=1`90,mid},Do[mid=(lo+hi)/2; If[G[mid]>y,hi=mid,lo=mid],{340}]; (lo+hi)/2]; fix:=Module[{lo=0`90,hi=1`90,mid},Do[mid=(lo+hi)/2; If[mid G[mid]>1,hi=mid,lo=mid],{340}]; (lo+hi)/2]; {fix,1/fix,G/@(N[1/{2,3,4,5,6,7,8,9,10,E,Pi,Sqrt[2],GoldenRatio},90]),inv/@{1,2,Sqrt[2],GoldenRatio,E,3,Pi,4,5,6,7,8,9,10}}
```

Python:

```python
from mpmath import mp, mpf, e, pi, sqrt, nstr, log, exp
mp.dps = 100
S = []; f = 1
for n in range(1, 80):
    f *= n; S.append(f)
def G(z):
    z = mpf(z); lz = log(z); s = mpf(0)
    for f in S:
        t = exp(f * lz)
        s += t
        if t < mpf(10) ** -88: break
    return s
def bis(g, lo, hi, it=340):
    lo, hi = mpf(lo), mpf(hi)
    for _ in range(it):
        m = (lo + hi) / 2
        lo, hi = (lo, m) if g(m) > 0 else (m, hi)
    return (lo + hi) / 2
phi = (1 + sqrt(5)) / 2
for n, x in [(2, 2), (3, 3), (4, 4), (5, 5), (6, 6), (7, 7), (8, 8), (9, 9), (10, 10), ('e', e), ('pi', pi), ('sqrt2', sqrt(2)), ('phi', phi)]:
    print('G(1/%s)' % n, nstr(G(1 / mpf(x)), 30))
zf = bis(lambda z: z * G(z) - 1, '1e-9', '0.9999999999999')
print('fixed z', nstr(zf, 30), 'x', nstr(1 / zf, 30))
for n, y in [('1', 1), ('2', 2), ('sqrt2', sqrt(2)), ('phi', phi), ('e', e), ('3', 3), ('pi', pi)] + [(str(k), k) for k in range(4, 11)]:
    print(n, nstr(bis(lambda t, y=y: G(t) - y, '1e-9', '0.99999999999999'), 30))
```

**References.** OEIS A092874, A076187, A012245, A058304, A079459, A363290, A000142, checked in the oeisdata repository on 2026-12-12.

**Confidence.** Numerical at 100-digit working precision with the tail neglected below $$10^{-88}$$ and bisection brackets of width below $$10^{-100}$$; uniqueness by monotonicity. $$G_S(1/2)$$, $$G_S(1/10)$$ and $$G_S^{-1}(1)$$ agree with A092874, A012245 and A079459 to 25 digits. The other values were not found in the OEIS.

**Date.** 2026-12-12.

### 8.3.4 The triangular numbers

**Definition.** Take the set $$S=\{T_k=k(k+1)/2:k\ge1\}=\{1,3,6,10,15,\dots\}$$ (OEIS A000217 from $$k=1$$). Then

$$G_S(z)=\sum_{k\ge1}z^{k(k+1)/2}=z+z^3+z^6+z^{10}+z^{15}+\cdots.$$

This is a theta function: with $$\psi(q)=\sum_{k\ge0}q^{k(k+1)/2}$$ (Ramanujan's $$\psi$$, A010054) one has $$G_S=\psi-1$$.

**Values and OEIS entries.** In base $$b$$ the digit of $$G_S(1/b)$$ in place $$n$$ is 1 when $$n$$ is triangular and 0 otherwise, for every base $$b\ge2$$. The digit string is therefore the characteristic function A010054 from place 1 (equivalently A023531, offset 0), read as a base-$$b$$ number: $$0.101001\ldots_b$$. The values (25 significant digits, truncated) and the entries found:

| $$z$$ | $$G_S(z)$$ | OEIS |
|---|---|---|
| $$1/\sqrt2$$ | 1.223190001301363975684283 | not searched |
| $$1/\varphi$$ | 0.9187361063101656252650164 | not searched |
| $$1/2$$ | 0.6416325606551538662938427 | A190405 (this exact value); A299998 is the variant $$\sum_{k\ge0}2^{-k(k+1)/2}=1+G_S(1/2)=1.6416325606\ldots$$ |
| $$1/e$$ | 0.4201909683070033244580295 | not searched |
| $$1/3$$ | 0.3717591173580238155812956 | none found |
| $$1/\pi$$ | 0.3516122952999130117336068 | not searched |
| $$1/4$$ | 0.2658700952308663684189213 | A319016 is the variant $$\sum_{k\ge0}4^{-k(k+1)/2}=1+G_S(1/4)=1.2658700952\ldots$$ (the same sum written as $$\sum_{k\ge0}1/2^{k(k+1)}$$); no entry for $$G_S(1/4)$$ itself |
| $$1/5$$ | 0.2080641024327700971788436 | none found |
| $$1/6$$ | 0.1713177463071023968741972 | none found |
| $$1/7$$ | 0.1457810981522827138883241 | none found |
| $$1/8$$ | 0.1269569406286166214333291 | none found |
| $$1/9$$ | 0.1124847351868191792795836 | none found |
| $$1/10$$ | 0.1010010001000010000010000 | digits are A023531 read from place 1 (offset 0), and A010054 from place 1; no separate decimal-expansion entry found |

The searches covered the leading digits of $$G_S(1/b)$$ and of the variant $$1+G_S(1/b)=\sum_{k\ge0}b^{-k(k+1)/2}$$ in the OEIS data, using a local copy of the oeisdata repository, on 2026-12-12. No entry was found for $$b=3,5,6,7,8,9$$.

**Reciprocal fixed point.** The unique $$z^*$$ with $$z^*G_S(z^*)=1$$:

$$z^*=0.7369796007912243382224116\ldots,\qquad G_S(z^*)=1/z^*=1.356889660075252933278105\ldots$$

**Plain fixed point.** $$G_S(z)=z$$ has no solution in $$(0,1)$$, since $$G_S(z)-z$$ is a sum of positive terms.

No OEIS entry was found for either number.

**Values $$G_S^{-1}(y)$$** (25 significant digits, truncated), the unique $$z\in(0,1)$$ with $$\sum_{k\ge1}z^{k(k+1)/2}=y$$.

| $$y$$ | $$G_S^{-1}(y)$$ |
|-----|---------------|
| 1 | 0.6452227032360209791342516 |
| $$\sqrt2$$ | 0.7484483590623572664394665 |
| $$\varphi$$ | 0.7838289144841444834915551 |
| 2 | 0.8330271225884514408720942 |
| $$e$$ | 0.8895969141831844240385799 |
| 3 | 0.9042249439933254511063259 |
| $$\pi$$ | 0.9105118478599997825707928 |
| 4 | 0.9381525234772326643847350 |
| 5 | 0.9568418680848226332727457 |
| 6 | 0.9681995028427980822006604 |
| 7 | 0.9756067515953744059532139 |
| 8 | 0.9807013945092200463274321 |
| 9 | 0.9843536813867699578173537 |
| 10 | 0.9870603210896499915152333 |

The row $$y=1$$ is OEIS A106332, the constant $$x$$ with $$1=\sum_{n\ge1}x^{n(n+1)/2}$$. Since $$z^*=0.7369\ldots$$, the rows $$y=1$$, $$y=\sqrt2$$ and $$y=\varphi$$ lie below $$z^*$$ and all others lie above it.

**Code.** Mathematica (single line, not run in Mathematica from this session; the Python below was run; `Binomial[Range[2,3000],2]` gives $$1,3,6,10,\dots$$ and 3000 terms are far more than enough; bisection on $$(0,1)$$ as in 8.3.1.1):

```
G[z_]:=Total[z^Binomial[Range[2,3000],2]]; inv[y_]:=Module[{lo=0`90,hi=1`90,mid},Do[mid=(lo+hi)/2; If[G[mid]>y,hi=mid,lo=mid],{340}]; (lo+hi)/2]; fix:=Module[{lo=0`90,hi=1`90,mid},Do[mid=(lo+hi)/2; If[mid G[mid]>1,hi=mid,lo=mid],{340}]; (lo+hi)/2]; {fix,1/fix,G/@(N[1/{2,3,4,5,6,7,8,9,10,E,Pi,Sqrt[2],GoldenRatio},90]),inv/@{1,2,Sqrt[2],GoldenRatio,E,3,Pi,4,5,6,7,8,9,10}}
```

Python:

```python
from mpmath import mp, mpf, e, pi, sqrt, nstr, log, exp
mp.dps = 100
S = [n * (n + 1) // 2 for n in range(1, 5000)]
def G(z):
    z = mpf(z); lz = log(z); s = mpf(0)
    for f in S:
        t = exp(f * lz)
        s += t
        if t < mpf(10) ** -88: break
    return s
def bis(g, lo, hi, it=340):
    lo, hi = mpf(lo), mpf(hi)
    for _ in range(it):
        m = (lo + hi) / 2
        lo, hi = (lo, m) if g(m) > 0 else (m, hi)
    return (lo + hi) / 2
phi = (1 + sqrt(5)) / 2
for n, x in [(2, 2), (3, 3), (4, 4), (5, 5), (6, 6), (7, 7), (8, 8), (9, 9), (10, 10), ('e', e), ('pi', pi), ('sqrt2', sqrt(2)), ('phi', phi)]:
    print('G(1/%s)' % n, nstr(G(1 / mpf(x)), 30))
zf = bis(lambda z: z * G(z) - 1, '1e-9', '0.9999999999999')
print('fixed z', nstr(zf, 30), 'x', nstr(1 / zf, 30))
for n, y in [('1', 1), ('2', 2), ('sqrt2', sqrt(2)), ('phi', phi), ('e', e), ('3', 3), ('pi', pi)] + [(str(k), k) for k in range(4, 11)]:
    print(n, nstr(bis(lambda t, y=y: G(t) - y, '1e-9', '0.99999999999999'), 30))
```

**References.** OEIS A190405, A299998, A319016, A010054, A023531, A106332, A000217, checked in the oeisdata repository on 2026-12-12.

**Confidence.** Numerical at 100-digit working precision with the tail neglected below $$10^{-88}$$ and bisection brackets of width below $$10^{-100}$$; uniqueness by monotonicity. $$G_S(1/2)$$, $$1+G_S(1/4)$$ and $$G_S^{-1}(1)$$ agree with A190405, A319016 and A106332 to 25 digits. The other values were not found in the OEIS.

**Date.** 2026-12-12.
