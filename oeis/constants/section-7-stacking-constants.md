## 7. Stacking constants

Two related nested fractions, each built from the stack $$g(n,k)$$ of depth $$k$$ started at $$n$$: the inverted stack of 7.1 ($$g(n,k)=n+g(n+1,k-1)/g(n+2,k-1)$$, constant $$\mathcal T$$), the original stack of 7.2 ($$g(n,k)=n+g(n+2,k-1)/g(n+1,k-1)$$, constant $$\mathcal S$$, from the uploaded document `Stacking_constant.docx`), and in 7.3 the ratio $$g(1,k)/g(2,k)$$ of the inverted stack. They are not exact reciprocals of each other after subtracting 1 (the two constants satisfy $$(\mathcal S-1)(\mathcal T-1)\approx0.9448$$); only the level-1 values $$\tfrac32$$ and $$\tfrac23$$ are.

### 7.1 The inverted stacking constant $$\mathcal T$$

**Definition.** Same stack as 7.2, but with the ratio inverted: the shallower stack at $$n+1$$ goes on top and the one at $$n+2$$ below. For integers $$n\ge1$$ and depth $$k\ge0$$ let

$$g(n,0)=n,\qquad g(n,k)=n+\frac{g(n+1,\,k-1)}{g(n+2,\,k-1)},$$

and put $$T_k=g(1,k)$$. The inverted stacking constant is $$\mathcal T=\lim_{k\to\infty}T_k$$. The first levels, as given by the user:

$$T_0=1,\qquad T_1=1+\frac23,\qquad T_2=1+\frac{2+\frac34}{3+\frac45}.$$

The innermost fraction at depth $$k$$ is $$(k+1)/(k+2)$$. (In 7.2 the ratio is $$g(n+2,\cdot)/g(n+1,\cdot)$$ with innermost fraction $$(2k+1)/(2k)$$; here it is the reverse order.)

**Value.**

$$\mathcal T = 1.728755218358345774717517\ldots$$

Eighty digits: 1.72875521835834577471751753617126950199920355781534869194812147194796925133650173.

**Exact levels.** $$T_0=1$$, $$T_1=\tfrac53$$, $$T_2=\tfrac{131}{76}$$, $$T_3=\tfrac{235829}{136445}$$, $$T_4=\tfrac{229579261091}{132802213416}$$, $$T_5=\tfrac{156019048499854356604965087}{90249433071310210948276895}$$. Check of $$T_2$$: $$2+\tfrac34=\tfrac{11}{4}$$ and $$3+\tfrac45=\tfrac{19}{5}$$, so $$T_2=1+\tfrac{11/4}{19/5}=1+\tfrac{55}{76}=\tfrac{131}{76}$$.

**Numerators and denominators ($$k=0,\dots,5$$).** Numerators 1, 5, 131, 235829, 229579261091, 156019048499854356604965087. Denominators 1, 3, 76, 136445, 132802213416, 90249433071310210948276895. Digit counts of the numerators for $$k=0,\dots,11$$: 1, 1, 3, 6, 12, 27, 61, 131, 271, 554, 1171, 2432, and of the denominators 1, 1, 2, 6, 12, 26, 61, 131, 270, 554, 1171, 2432, so both sequences roughly double in digit count at each level (doubly exponential growth, observed only).

**How obtained.** Evaluated the recursion with memoisation at 150 digits of working precision, depths up to 100. Depths 60, 80 and 100 agree to at least 100 digits, and the 80 digits above are from depth 100. Exact levels from Fraction arithmetic.

**Structure.**
- Let $$G(n)=\lim_k g(n,k)$$. Then $$G(n)=n+G(n+1)/G(n+2)$$ and $$\mathcal T=G(1)$$. Limit values (truncated): $$G(2)=2.788521390841925846518659$$, $$G(3)=3.826417047309217983957299$$, $$G(4)=4.852648376759504128983303$$.
- All levels $$T_k$$ lie below $$\mathcal T$$ (checked for $$k=0,\dots,9$$), increasing with $$k$$; this differs from 7.2, where the levels alternate around the limit.
- Convergence is faster than geometric. Errors $$\mathcal T-T_k$$: $$6.2\times10^{-2}$$ ($$k=1$$), $$5.1\times10^{-3}$$ ($$k=2$$), $$3.7\times10^{-4}$$ ($$k=3$$), $$2.5\times10^{-5}$$ ($$k=4$$), $$1.4\times10^{-6}$$ ($$k=5$$), $$7.6\times10^{-8}$$ ($$k=6$$), $$3.6\times10^{-9}$$ ($$k=7$$), $$1.6\times10^{-10}$$ ($$k=8$$), $$2.4\times10^{-13}$$ ($$k=10$$), $$2.8\times10^{-16}$$ ($$k=12$$), $$1.7\times10^{-22}$$ ($$k=16$$), $$4.9\times10^{-29}$$ ($$k=20$$). The ratio of consecutive errors falls from 0.08 to about 0.04 over $$k=1,\dots,8$$.

**Closed form and OEIS.** No closed form found; no PSLQ run. The OEIS has not been searched. Search manually at oeis.org/search for the digits `1,7,2,8,7,5,5,2,1,8,3,5,8,3,4,5`, the numerator terms `1, 5, 131, 235829, 229579261091` and the denominator terms `1, 3, 76, 136445, 132802213416`. No A-numbers are assigned.

**Code.** Mathematica (single line, not run in Mathematica from this session; the Python below was run):

```
ClearAll[h]; h[n_, 0] := n; h[n_, k_] := h[n, k] = n + h[n + 1, k - 1]/h[n + 2, k - 1]; {Table[h[1, k], {k, 0, 5}], N[h[1, 60], 40]}
```

Python:

```python
from fractions import Fraction
from functools import lru_cache
from decimal import Decimal, getcontext
getcontext().prec = 150

@lru_cache(None)
def f(n, k):
    return Fraction(n) if k == 0 else n + f(n + 1, k - 1) / f(n + 2, k - 1)

@lru_cache(None)
def d(n, k):
    return Decimal(n) if k == 0 else n + d(n + 1, k - 1) / d(n + 2, k - 1)

print([f(1, k) for k in range(6)])
print(str(d(1, 100))[:82])
```

**Confidence.** Digits: numerical, depth 100 at 150-digit working precision, stable across depths 60 to 100. Definition: read off the user's first terms ($$1$$, $$1+\tfrac23$$, $$1+\tfrac{2+3/4}{3+4/5}$$). The monotone approach and the digit-count growth are observed, not proved.

**Date.** 2026-11-18.

---

### 7.2 The stacking constant $$\mathcal S$$ and its numerators and denominators

**Definition.** For integers $$n\ge1$$ and depth $$k\ge0$$ let

$$g(n,0)=n,\qquad g(n,k)=n+\frac{g(n+2,\,k-1)}{g(n+1,\,k-1)},$$

and put $$S_k=g(1,k)$$. The stacking constant is $$\mathcal S=\lim_{k\to\infty}S_k$$. The first levels, written out as in the source document:

$$S_1=1+\frac32,\qquad S_2=1+\frac{3+\frac54}{2+\frac43},\qquad S_3=1+\frac{3+\frac{5+7/6}{4+6/5}}{2+\frac{4+6/5}{3+5/4}}.$$

Each stack $$g(n,k)$$ is $$n$$ plus the ratio of the stacks started at $$n+2$$ and $$n+1$$, one level shallower. The innermost fraction at depth $$k$$ is $$(2k+1)/(2k)$$.

**Reading of the source.** `Stacking_constant.docx` contains only equations, with no text, so the definition above is read off the pattern. It reproduces all nine displayed values exactly (depths 0 to 8): $$1$$, $$\tfrac52$$, $$\tfrac{91}{40}$$, $$\tfrac{98249}{42744}$$ (depths 0 to 3), then $$2.29623599302$$, $$2.29643241469$$, $$2.29641777135$$ (depths 4 to 6), $$2.2964187363994089444550043$$ (depth 7) and $$2.296418679605527798996344638830957337$$ (depth 8). The document stops at depth 8 and gives no limit.

**Value.**

$$\mathcal S = 2.296418682479249148856745\ldots$$

Sixty digits: 2.2964186824792491488567452850529901321274673546037170475861.

**Exact levels.** $$S_0=1$$, $$S_1=\tfrac52$$, $$S_2=\tfrac{91}{40}$$, $$S_3=\tfrac{98249}{42744}$$, $$S_4=\tfrac{134164682343}{58428089600}$$. The denominators grow quickly (11 digits at depth 4), so deep levels are computed in floating point.

**How obtained.** Evaluated the recursion with memoisation in mpmath at 150 digits of working precision, depths up to 60. The number of distinct pairs $$(n,k)$$ is small, so this is instant. Depth 50 and depth 60 agree to about 82 digits, and the 60 digits above are from depth 60.

**Structure.**
- Let $$G(n)=\lim_k g(n,k)$$. Then $$G(n)=n+G(n+2)/G(n+1)$$ and $$\mathcal S=G(1)$$. Checked: the residual of this relation for $$n=1,2,3$$ is below $$10^{-100}$$ at depth 60.
- Limit values (truncated): $$G(2)=3.231670966466307270981748$$, $$G(3)=4.189598616552691829717208$$, $$G(4)=5.160206977155357833201694$$.
- Heuristic from the recursion: $$G(n)=n+1+1/n+O(1/n^2)$$. Consistent with $$n\,(G(n)-n-1)=0.30,0.46,0.57,0.64,0.69,0.73$$ for $$n=1,\dots,6$$, which rises slowly toward 1.
- Convergence is faster than geometric. Errors $$\vert S_k-\mathcal S\vert $$: $$2.9\times10^{-9}$$ ($$k=8$$), $$1.0\times10^{-20}$$ ($$k=16$$), $$8.6\times10^{-34}$$ ($$k=24$$), $$6.0\times10^{-48}$$ ($$k=32$$). Depth 20 has error about $$4\times10^{-27}$$, enough for the 25 digits kept here.
- Successive corrections $$S_{k+1}-S_k$$ alternate in sign with decreasing size for $$k=0,\dots,23$$, so even levels up to 24 lie below $$\mathcal S$$ and odd levels above it. The ratio $$(S_{k+1}-S_k)/(S_k-S_{k-1})$$ is $$-0.0746$$ at $$k=5$$, $$-0.0441$$ at $$k=10$$ and $$-0.0208$$ at $$k=23$$, roughly $$-1/(2k)$$ (observed only).
- Bracket from the document alone: $$S_8\lt \mathcal S\lt S_7$$, that is $$2.29641867960\lt \mathcal S\lt 2.29641873640$$.

**Closed form and OEIS.** No closed form found: PSLQ at 40 digits against $$\{1,e,\pi\}$$ and $$\{1,e,1/e\}$$ (coefficients up to 1000) found no relation, which is weak evidence only. A web search on the leading digits found nothing. The OEIS has not been searched directly (its search page cannot be fetched); search manually at oeis.org/search with the terms `2,2,9,6,4,1,8,6,8,2,4,7,9,2,4,9`.

**Code.** Mathematica (single line, not run in Mathematica from this session; the Python below was run):

```
ClearAll[g, h]; g[n_, 0] := N[n, 80]; g[n_, k_] := g[n, k] = n + g[n + 2, k - 1]/g[n + 1, k - 1]; h[n_, 0] := n; h[n_, k_] := h[n, k] = n + h[n + 2, k - 1]/h[n + 1, k - 1]; {N[g[1, 40], 40], Table[h[1, k], {k, 0, 4}]}
```

Python:

```python
from functools import lru_cache
from mpmath import mp, mpf, nstr
mp.dps = 120

@lru_cache(None)
def g(n, k):
    return mpf(n) if k == 0 else n + g(n + 2, k - 1) / g(n + 1, k - 1)

print(nstr(g(1, 80), 60))
```

**Confidence.** Digits: numerical, depth 60 at 150-digit working precision, relation residual below $$10^{-100}$$. Definition: inferred from the document's pattern and checked against all nine of its values. The convergence rate and the $$G(n)$$ asymptotic are observed or heuristic, not proved.

**Date.** 2026-11-06.

**Numerators and denominators: definition.** Write $$S_k=g(1,k)=p_k/q_k$$ in lowest terms. The sequences are $$p_k$$ (numerators) and $$q_k$$ (denominators) for $$k\ge0$$.

**Terms** ($$k=0,\dots,6$$):

Numerators $$p_k$$: 1, 5, 91, 98249, 134164682343, 38667023838674819527253, 4575753394379767295226621874548364426224927428251739

Denominators $$q_k$$: 1, 2, 40, 42744, 58428089600, 16837867115695862626496, 1992561393428312478234910231569044180942622329971200

**Checks.** $$p_3/q_3=98249/42744$$ matches the document, whose displayed step $$1+\tfrac{55505}{42744}$$ gives $$42744+55505=98249$$. The values $$p_k/q_k$$ equal the decimals of $$\mathcal S$$ above for $$k\le8$$.

**Growth.** The denominators have 1, 1, 2, 5, 11, 23, 52, 113, 247, 526, 1095, 2221 digits for $$k=0,\dots,11$$, so the digit count roughly doubles with each level (consecutive ratios 2.0 to 2.3 from $$k=4$$ on). The numerators have the same digit count for $$k\le8$$ (checked). Both sequences therefore grow doubly exponentially, and $$p_k/q_k\to\mathcal S$$ is a rational approximation of very high height. Beyond $$k=6$$ the terms are too long to list; the code below generates them.

**OEIS.** Not searched (the search page cannot be fetched). Search manually at oeis.org/search for the numerator terms `1, 5, 91, 98249, 134164682343` and the denominator terms `1, 2, 40, 42744, 58428089600`. Starting at $$k=1$$ would drop the leading $$1$$ from each list; keep offset 0 so that $$k$$ matches the depth.

**Code (numerators and denominators).** Mathematica (single line, not run in Mathematica from this session; the Python below was run):

```
ClearAll[h]; h[n_, 0] := n; h[n_, k_] := h[n, k] = n + h[n + 2, k - 1]/h[n + 1, k - 1]; {Table[Numerator[h[1, k]], {k, 0, 6}], Table[Denominator[h[1, k]], {k, 0, 6}]}
```

Python:

```python
from fractions import Fraction
from functools import lru_cache

@lru_cache(None)
def h(n, k):
    return Fraction(n) if k == 0 else n + h(n + 2, k - 1) / h(n + 1, k - 1)

print([h(1, k).numerator for k in range(7)])
print([h(1, k).denominator for k in range(7)])
```

**Status (numerators and denominators).** Exact integers (rational arithmetic); the growth rate is observed to $$k=11$$, not proved.

---

### 7.3 The ratio $$g(1,k)/g(2,k)$$ of the inverted stack

**Definition.** With $$g(n,k)$$ as in 7.1 ($$g(n,0)=n$$, $$g(n,k)=n+g(n+1,k-1)/g(n+2,k-1)$$) put $$R_k=g(1,k)/g(2,k)$$. The first levels, as given by the user:

$$R_0=\frac12,\qquad R_1=\frac{1+\frac23}{2+\frac34},\qquad R_2=\frac{g(1,2)}{g(2,2)}=\frac{131/76}{404/145}.$$

The limit is $$\mathcal R=\lim_{k\to\infty}R_k=G(1)/G(2)$$, where $$G(n)=\lim_k g(n,k)$$ is the limit of 7.1, so $$\mathcal R=\mathcal T/G(2)$$ with $$G(2)=2.788521390841925846518659\ldots$$.

**Value.**

$$\mathcal R = 0.6199540817710530130162370\ldots$$

Eighty digits: 0.61995408177105301301623701024431720351554289616444318980950853061091172710742576.

**Exact levels.** $$R_0=\tfrac12$$, $$R_1=\tfrac{20}{33}$$, $$R_2=\tfrac{18995}{30704}$$, $$R_3=\tfrac{108370028712}{174832572745}$$, $$R_4=\tfrac{640236016370958688680725}{1032727108661299455883056}$$. Check of $$R_1$$: $$(1+\tfrac23)/(2+\tfrac34)=\tfrac53/\tfrac{11}4=\tfrac{20}{33}$$. Decimals: $$R_0=0.5$$, $$R_1=0.60606\ldots$$, $$R_2=0.618649\ldots$$, $$R_3=0.619850\ldots$$, $$R_4=0.619946\ldots$$.

**Numerators and denominators ($$k=0,\dots,4$$).** Numerators 1, 20, 18995, 108370028712, 640236016370958688680725. Denominators 2, 33, 30704, 174832572745, 1032727108661299455883056. Digit counts for $$k=0,\dots,9$$: numerators 1, 2, 5, 12, 24, 56, 125, 266, 544, 1127 and denominators 1, 2, 5, 12, 25, 56, 125, 266, 544, 1128, so both roughly double in digit count at each level (observed only).

**How obtained.** Evaluated the recursion for $$g$$ with memoisation at 150 digits of working precision, depths up to 100, and divided $$g(1,k)$$ by $$g(2,k)$$. Depths 80 and 100 agree to at least 100 digits, and the 80 digits above are from depth 100. Exact levels from Fraction arithmetic.

**Structure.**
- All levels $$R_k$$ lie below $$\mathcal R$$ (checked for $$k=0,\dots,9$$) and increase with $$k$$, as for $$T_k$$ in 7.1.
- Convergence is faster than geometric. Errors $$\mathcal R-R_k$$: $$1.4\times10^{-2}$$ ($$k=1$$), $$1.3\times10^{-3}$$ ($$k=2$$), $$1.0\times10^{-4}$$ ($$k=3$$), $$7.1\times10^{-6}$$ ($$k=4$$), $$4.3\times10^{-7}$$ ($$k=5$$), $$2.3\times10^{-8}$$ ($$k=6$$), $$1.1\times10^{-9}$$ ($$k=7$$), $$5.1\times10^{-11}$$ ($$k=8$$), $$7.9\times10^{-14}$$ ($$k=10$$), $$9.1\times10^{-17}$$ ($$k=12$$), $$5.8\times10^{-23}$$ ($$k=16$$), $$1.7\times10^{-29}$$ ($$k=20$$).

**Closed form and OEIS.** No closed form found; no PSLQ run. The OEIS has not been searched. Search manually at oeis.org/search for the digits `6,1,9,9,5,4,0,8,1,7,7,1,0,5,3,0`, the numerator terms `1, 20, 18995, 108370028712` and the denominator terms `2, 33, 30704, 174832572745`. No A-numbers are assigned.

**Code.** Mathematica (single line, not run in Mathematica from this session; the Python below was run):

```
ClearAll[h]; h[n_, 0] := n; h[n_, k_] := h[n, k] = n + h[n + 1, k - 1]/h[n + 2, k - 1]; {Table[h[1, k]/h[2, k], {k, 0, 4}], N[h[1, 60]/h[2, 60], 40]}
```

Python:

```python
from fractions import Fraction
from functools import lru_cache
from decimal import Decimal, getcontext
getcontext().prec = 150

@lru_cache(None)
def f(n, k):
    return Fraction(n) if k == 0 else n + f(n + 1, k - 1) / f(n + 2, k - 1)

@lru_cache(None)
def d(n, k):
    return Decimal(n) if k == 0 else n + d(n + 1, k - 1) / d(n + 2, k - 1)

print([f(1, k) / f(2, k) for k in range(5)])
print(str(d(1, 100) / d(2, 100))[:82])
```

**Confidence.** Digits: numerical, depth 100 at 150-digit working precision, stable across depths 80 to 100. Definition: read off the user's first terms ($$\tfrac12$$ and $$\tfrac{1+2/3}{2+3/4}$$). The monotone approach and the digit-count growth are observed, not proved.

**Date.** 2026-11-18.
