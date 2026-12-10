## 9. Mediant-square maps and root recurrences

Derived 2026-12-02. Decimal constants are truncated (not rounded). OEIS numbers marked "recalled" were not checked against the oeisdata repo in this session. A076949 was checked against the oeisdata repo on 2026-12-09.

### 9.1 The map $$f(a/b)=(a^2+1)/(b^2+1)$$ and the doubling constant of $$A003095$$

**Definition.** Square a fraction, then take the mediant with $$1/1$$ and reduce to lowest terms. In terms of numerator and denominator,

$$f\!\left(\frac ab\right)=\frac{a^2+1}{b^2+1}\ \text{(reduced)}.$$

**Orbits.** From $$1/2$$ the orbit is already in lowest terms at every step:

$$\tfrac12\to\tfrac25\to\tfrac5{26}\to\tfrac{26}{677}\to\tfrac{677}{458330}\to\tfrac{458330}{210066388901}\to\cdots$$

Each term is $$A_k/A_{k+1}$$ with $$A_{k+1}=A_k^2+1$$, which is the recurrence behind $$0,1,2,5,26,677,458330,210066388901,\dots$$ (OEIS A003095, recalled). Reduction never acts here because $$\gcd(A,A^2+1)=1$$. Starting from $$1/1$$ the unreduced chain is $$1/1\to2/2\to5/5\to26/26\to\cdots$$, which reduces to $$1/1$$ at every step.

**Dichotomy (exact).** For a reduced fraction $$a/b$$ with $$a\lt b$$, $$f(a/b)\lt a/b$$ exactly when $$ab\gt 1$$, because the inequality simplifies to $$(b-a)(1-ab)\lt 0$$. The same computation for $$a\gt b$$ shows the value strictly increases. Hence $$1/1$$ is the only fixed point, no other starting fraction ever reaches $$1$$ (that would need $$a^2=b^2$$), and there are no cycles. Every other positive rational has an orbit that tends to $$0$$ (start below 1) or to $$\infty$$ (start above 1), doubly exponentially.

**Checked starts.** All reduced fractions in $$(0,3)$$ with denominator 1, 2 or 3, plus $$0/1$$ and $$3/1$$:

| Fate | Starts |
|------|--------|
| fixed | $$1/1$$ |
| $$\to0$$ | $$0/1,\ 1/2,\ 1/3,\ 2/3$$ (the last two merge into the $$1/2$$ orbit via $$1/5\to\ldots$$ and $$5/10=1/2$$) |
| $$\to\infty$$ | $$2/1,\ 3/1,\ 3/2,\ 5/2,\ 4/3,\ 5/3,\ 7/3,\ 8/3$$ |

Merging happens through reduction, for example $$2/3\to5/10=1/2$$ and $$3/2\to10/5=2/1$$. The orbit of $$1/3$$ is $$1/5,1/13,1/85,1/3613,\dots$$, i.e. $$1/m$$ with $$m\to(m^2+1)/2$$.

**Symmetry.** $$f(1/x)=1/f(x)$$. Flipping the fraction (taking the reciprocal) after every step therefore gives the same orbit with every other term reciprocated, and nothing new: $$x_n=f^n(x_0)^{(-1)^n}$$.

**Doubling constant.** Writing $$a(0)=0$$, $$a(n+1)=a(n)^2+1$$ (A003095), the limit

$$c=\lim_{n\to\infty}a(n)^{1/2^n}=1.225902443528748538627947\ldots$$

satisfies $$a(n)\approx c^{2^n}$$ (for example $$c^4=2.2587$$, $$c^8=5.102$$, $$c^{16}=26.03$$). The digits above agree to 40 places at $$n=11,12,13$$. This is OEIS A076949, the decimal expansion of the constant $$c$$ with $$\lim A003095(n)/c^{2^n}=1$$ (the Aho–Sloane constant); the oeisdata entry begins 1.2259024435287485386279474959..., matching the digits above. A076949 is also $$\sqrt{\text{A077496}}$$.

**Code.** Mathematica (single line, not run in Mathematica from this session; the Python below was run):

```
Block[{x=0},Do[x=x^2+1,{n,1,13}];N[Exp[Log[x]/2^13],40]]
```

Python:

```python
from decimal import Decimal, getcontext
getcontext().prec = 400
x = 0
for n in range(1, 14):
    x = x*x + 1
print(str((Decimal(x).ln() / 2**13).exp())[:42])
```

### 9.2 The second map $$g(a/b)=\big((a+1)/(b+1)\big)^2$$

**Definition.** Take the mediant of $$a/b$$ with $$1/1$$ first, then square (the mediant is reduced before squaring, so the square is already in lowest terms).

**Orbits.** From $$0/1$$, and also from $$1/2$$ and $$1/3$$ (via $$4/9\to5/10=1/2\to1/4$$ and $$1/3\to2/4=1/2$$):

$$\tfrac14\to\tfrac4{25}\to\tfrac{25}{676}\to\tfrac{676}{458329}\to\cdots,\qquad 2\to\tfrac94\to4\to\tfrac{25}4\to\tfrac{676}{25}\to\cdots$$

The values $$1/4$$ and $$4/1$$ are hubs: $$0/1,1/2,1/3$$ all enter the first orbit, and $$3/1,5/2,5/3,7/3$$ enter the second.

**Dichotomy (exact).** For $$a,b\ge1$$, $$g(a/b)\gt a/b$$ exactly when $$(a-b)(ab-1)\gt 0$$. So again $$1/1$$ is the only fixed point and every other starting fraction tends to $$0$$ or $$\infty$$. The single exception to monotonic decrease below 1 is $$a=0$$: $$0/1\to1/4$$ moves up, then decreases to $$0$$.

**Symmetry.** $$g(1/x)=1/g(x)$$, as for $$f$$.

**Confidence.** Orbits computed exactly with rational arithmetic; the dichotomies are proved above.

### 9.3 The root recurrence $$a(n+1)=(a(n)^n+1)^{1/n}$$ and its limit $$L$$

**Definition.** $$a(1)=1$$ and $$a(n+1)=\big(a(n)^n+1\big)^{1/n}$$.

**Terms.** $$1,\ 2,\ \sqrt5=2.23606797749979\ldots,\ 2.3008402656\ldots,\ 2.3210960830\ldots,\ 2.3279461391\ldots,\ 2.3303775034\ldots,\ 2.3312684387\ldots,\ 2.3316022848\ldots$$ The first terms are $$1,2,\sqrt5,(5\sqrt5+1)^{1/3}$$, and so on; apart from the first two they are algebraic irrationals, so this is not an integer sequence.

**Value.**

$$L=\lim_{n\to\infty}a(n)=2.331810148643664256207362\ldots$$

The 30 digits 2.33181014864366425620736282903 were stable between 150 and 400 iterations at 100-digit working precision.

**Background.** Put $$c_n=a(n)^n$$. Then $$c_{n+1}=(c_n+1)^{(n+1)/n}$$ and $$a(n+1)=a(n)\,(1+a(n)^{-n})^{1/n}$$. Since $$a(n)^{-n}$$ decays geometrically (ratio about $$1/L$$), the correction factors tend to 1 faster than geometrically, so $$L$$ exists and the error after $$n$$ steps is about $$L^{-n}/n$$. Hence 100 iterations already give about 35 correct digits.

**Companion recurrence (not convergent).** $$a(n+1)=\big(a(n)^{1/n}+1\big)^n$$ with $$a(1)=1$$ gives $$1,2,3+2\sqrt2\approx5.8284,\ 21.9434,\ 100.2613,\ 535.1961,\ 3253.5139,\ 22116.0116,\dots$$ Writing $$b(n)=a(n)^{1/n}$$, so that $$b(n+1)=(b(n)+1)^{n/(n+1)}$$, the heuristic $$b(n)\ln b(n)\approx n$$ suggests $$a(n)\sim(n/\ln n)^n$$. This growth rate is a heuristic estimate, not proved.

**Code.** Mathematica (single line, not run in Mathematica from this session; the Python below was run):

```
Block[{a=N[1,120]},Do[a=(a^n+1)^(1/n),{n,1,300}];N[a,30]]
```

Python:

```python
from decimal import Decimal, getcontext
getcontext().prec = 100
a = Decimal(1)
for n in range(1, 301):
    a = ((a ** n + 1).ln() / n).exp()
print(str(a)[:42])
```

**Confidence.** Numerical at 100-digit working precision; the convergence argument above is a sketch, not a full proof. No closed form known, and the value was not looked up in the OEIS.

**Date.** 2026-12-02.
