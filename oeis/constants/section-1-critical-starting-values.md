## 1. Critical starting values of recursions

For a recursion $$f(x,0)=x$$, $$f(x,n)=F_n(f(x,n-1))$$, the starting value $$x$$ often has a sharp threshold: below it the orbit collapses to a small limit, above it the orbit escapes to infinity. The constants here are those thresholds, found by bisection.

### 1.1 $$x^*$$: the $$(1+1/n)$$ tower recursion

**Definition.** $$f(x,0)=x$$, $$f(x,n)=(1+1/n)^{f(x,n-1)}$$. Then $$f(x,n)\to 1$$ for $$x\lt x^*$$, and $$f(x,n)\to\infty$$ for $$x\ge x^*$$.

**Value.**

$$x^* = 2.424115971558602711993885\ldots$$

No closed form found.

**How obtained.** Bisection on $$x$$ with mpmath, classifying an orbit as escaping (exceeds $$10^{20}$$ or $$10^{30}$$) or collapsing (drops below 2 after $$n\gt 3$$). Runs at 80 and 200 digits of working precision agree to at least 60 digits (the value above is truncated to 25). Required precision is a bit more than $$d$$ digits to get $$d$$ digits of $$x^*$$, since the boundary orbit is repelling.

**Structure.**
- The step-$$n$$ map $$y\mapsto(1+1/n)^y$$ has a repelling fixed point $$u_n=-W_{-1}(-\ln(1+1/n))/\ln(1+1/n)$$, roughly $$n(\ln n+\ln\ln n)$$, for $$n\ge 3$$.
- $$x^*$$ is the separatrix: the orbit rides just above $$u_n$$ forever. $$f_n=u_{n+1}+g_n$$ with $$g_n\to1$$ slowly; heuristic $$g\approx(L+1)/(L-1)$$, $$L=\ln n+\ln\ln n$$. Checked: $$g=1.69$$ ($$n=10$$), $$1.41$$ ($$n=76$$), $$1.37$$ ($$n=120$$).
- $$x^*$$ itself diverges ($$f_n\sim n\ln n$$). An earlier double-precision run suggesting collapse at $$x^*$$ was rounding error.
- Sensitivity: an offset $$d$$ from $$x^*$$ grows by about $$10^{0.55}$$ per step. Offsets $$10^{-3},10^{-6},10^{-12},10^{-25}$$ above $$x^*$$ escape at $$n=10,15,24,42$$; below $$x^*$$ they peak at $$n=6,11,20,38$$ (heights 23, 47, 97, 209) then collapse to 1.
- Critical orbit samples: $$f_1=5.367$$, $$f_{10}=44.997$$, $$f_{40}=226.18$$, $$f_{120}=815.71$$.

**Confidence.** Digits: numerical, cross-checked at two precisions. Classification (above or below $$u_n$$) and the $$g$$ asymptotic: heuristic, not proved.

**Date.** 2026-10-17.

### 1.2 $$x_2^*$$: the squaring recursion $$f(x,n)=f(x,n-1)^2-1/n$$

**Definition.** $$f(x,0)=x$$, $$f(x,n)=f(x,n-1)^2-\dfrac1n$$. There is a threshold $$x_2^*$$ with $$f(x,n)\to0$$ for $$\vert x\vert \lt x_2^*$$ and $$f(x,n)\to\infty$$ for $$\vert x\vert \gt x_2^*$$. Since $$f(x,1)=x^2-1$$, the sign of $$x$$ does not matter, so the threshold is symmetric ($$\pm x_2^*$$).

**Value.**

$$x_2^* = 1.521890386864231504980418\ldots$$

Eighty digits: 1.52189038686423150498041873569925619374336338285771610624311900028803213. About 65 decimals are reliable (two runs agree that far; the digits beyond are not trusted). No closed form found.

**How obtained.** Bisection on $$x$$ with mpmath at 300 and 500 digits of working precision, classifying an orbit as escaping (exceeds $$10^{30}$$) or collapsing (goes negative and tends to $$-1/n$$). The two runs agree through the first 65 decimals.

**Structure.**
- For $$\vert x\vert \lt 1$$ the orbit is trivially bounded: $$f(x,1)\in[-1,0)$$, so $$\vert f\vert \le1$$ afterwards.
- For $$\vert x\vert \lt x_2^*$$ the orbit settles onto $$f(x,n)\approx-1/n$$ (for example $$-0.0024938$$ at $$n=400$$ for every start tested).
- The boundary orbit tracks the repelling curve $$f_n\approx1+1/n$$ (solving $$f_n=1+a/n$$ in the recursion gives $$a=2a-1$$, so $$a=1$$): $$n(f_n-1)=0.79,\,0.94,\,0.97,\,0.985$$ at $$n=10,\,50,\,100,\,200$$. Unlike 1.1, the critical orbit does not diverge; it approaches 1.
- Sensitivity: offsets $$10^{-3},10^{-6},10^{-12},10^{-25},10^{-40}$$ above $$x_2^*$$ escape at $$n=14,23,42,85,134$$; the same offsets below collapse at $$n=9,19,38,80,130$$.
- Orbit samples at the critical value: $$f_1=1.31615$$, $$f_2=1.23225$$, $$f_5=1.13284$$, $$f_{10}=1.07883$$, $$f_{50}=1.01890$$, $$f_{100}=1.00971$$, $$f_{200}=1.00493$$.

**Code.** Mathematica (single line, not run in Mathematica from this session; the Python below was run):

```
esc[x_, nmax_] := Module[{f = x, n = 1}, While[n <= nmax && f < 10^30 && f > -1/2, f = f^2 - 1/n; n++]; f >= 10^30]; x2 = Block[{lo = 1`300, hi = 2`300, mid}, Do[mid = (lo + hi)/2; If[esc[mid, 1500], hi = mid, lo = mid], {230}]; lo]; N[x2, 60]
```

Python:

```python
from mpmath import mp, mpf, nstr
mp.dps = 300

def escapes(x, N=1500):
    f = mpf(x)
    for n in range(1, N + 1):
        f = f * f - mpf(1) / n
        if f > 1e30:
            return True
        if f < -1:
            return False
    return False

lo, hi = mpf(1), mpf(2)
for _ in range(230):
    mid = (lo + hi) / 2
    if escapes(mid):
        hi = mid
    else:
        lo = mid
print(nstr(lo, 60))
```

**Confidence.** Digits: numerical, cross-checked at two precisions. The classification (escape versus collapse) and the $$1+1/n$$ shape of the critical orbit are numerical, not proved.

**Date.** 2026-11-19.

#### 1.2.1 The family $$f(x,n)=f(x,n-1)^{\alpha}-1/n$$

**Definition.** Replace the square in 1.2 by a power $$\alpha\gt 1$$:

$$f(x,0)=x,\qquad f(x,n)=f(x,n-1)^{\alpha}-\frac1n,\qquad x\gt 0.$$

There is a threshold $$x^*(\alpha)$$: above it the orbit escapes to infinity, below it the orbit drops under 1 (for non-integer $$\alpha$$ it may later turn negative and stop being real). The case $$\alpha=2$$ is 1.2, so $$x^*(2)=x_2^*$$. For $$0\lt \alpha\le1$$ there is no escape threshold; at $$\alpha=1$$, $$f(x,n)=x-H_n$$ with $$H_n$$ the harmonic numbers.

**Values** (truncated to 25 significant digits; $$\varphi=(1+\sqrt5)/2$$):

| $$\alpha$$ | $$x^*(\alpha)$$ |
|---|---|
| $$1.001$$ | 7.485521656530086439089062 |
| $$1.01$$ | 5.199783172578355220115636 |
| $$1.1$$ | 3.037133401305139039779123 |
| $$1.25$$ | 2.307620961752113199712632 |
| $$1.33$$ | 2.115392302758708806536575 |
| $$\sqrt2$$ | 1.970211409891101779499671 |
| $$1.5$$ | 1.858864596749265066298026 |
| $$\varphi$$ | 1.743523812382675815966954 |
| $$2$$ | 1.521890386864231504980418 |
| $$2.5$$ | 1.377262706809826100095028 |
| $$e$$ | 1.336781226290295928053024 |
| $$3$$ | 1.295905919571804297866037 |
| $$\pi$$ | 1.278918463098098789018853 |
| $$4$$ | 1.207029040443942803077156 |
| $$5$$ | 1.159305170285051736657917 |
| $$10$$ | 1.074082835753613268505022 |

**Inverse.** The $$\alpha$$ with $$x^*(\alpha)=y$$ (truncated to 25 significant digits, except $$y=100$$):

| $$y$$ | $$\alpha$$ with $$x^*(\alpha)=y$$ |
|---|---|
| $$\sqrt2$$ | 2.338440454307441223736265 |
| $$\varphi$$ | 1.799455782229540390291957 |
| $$2$$ | 1.394745732272326629787077 |
| $$e$$ | 1.146407989779467503344053 |
| $$3$$ | 1.104425145582544237875633 |
| $$\pi$$ | 1.088646116506489189534470 |
| $$5$$ | 1.012260792473274667817362 |
| $$10$$ | 1.000080752749262643455773 |
| $$100$$ | $$1+6.615717\times10^{-44}$$ |

**Behaviour as $$\alpha\to1^+$$.** Numerically $$x^*(\alpha)=\ln\dfrac1{\alpha-1}+\gamma+K+o(1)$$ with $$K\approx-0.001512$$, where $$\gamma$$ is Euler's constant. Here $$K=\lim_{t\to0^+}(F(t)+\ln t)$$ for the solution of $$F'(t)=F\ln F-1/t$$ with $$F(t)\to1$$ as $$t\to\infty$$. This is a heuristic matching argument, not a proof. The $$y=100$$ entry comes from this formula, not from iterating the recursion.

**How obtained.** Backward iteration $$f_{n-1}=(f_n+1/n)^{1/\alpha}$$ from far out on the critical orbit down to $$f_0=x^*$$, which is a contraction. The inverse values were found by the secant method on $$\ln(\alpha-1)$$.

**Code.** Mathematica (not run in Mathematica from this session):

```
xs[a_,dig_:75]:=Module[{f=1`50,n=Ceiling[dig/Log[a]]+200,b=1/a}, While[n>0, f=(f+1/n)^b; n--]; f]; inv[y_,g_]:=1+Exp[u/.FindRoot[xs[1+Exp[u]]==y,{u,Log[g]},WorkingPrecision->40]]; xs[N[13/10,50]]
```

Python:

```python
from mpmath import mp, mpf, log, exp, findroot, nstr
mp.dps = 40

def x_star(a):
    f, b = mpf(1), 1 / a
    for n in range(int(75 / log(a)) + 200, 0, -1):
        f = (f + mpf(1) / n) ** b
    return f

def alpha_of(y, guess):
    u = findroot(lambda u: x_star(1 + exp(u)) - y, log(guess), tol=mpf(10) ** -30, verify=False)
    return 1 + exp(u)

print(nstr(x_star(mpf("1.33")), 25))
print(nstr(alpha_of(mpf(2), mpf("0.4")), 25))
```

**Confidence.** Numerical. The thresholds agree for two different starting points and depths of the backward iteration. The values were not looked up in the OEIS.

**Date.** 2026-12-21.

### 1.3 $$x_3^*$$: the power-and-divide recursion $$f(x,n)=f(x,n-1)^n/n$$

**Definition.** $$f(x,0)=x$$, $$f(x,n)=\dfrac{f(x,n-1)^n}{n}$$ (from the user). There is a threshold $$x_3^*$$ with $$f(x,n)\to0$$ for $$\vert x\vert \lt x_3^*$$ and $$f(x,n)\to\infty$$ for $$\vert x\vert \gt x_3^*$$. Since $$f(x,1)=x$$ and $$f(x,2)=x^2/2$$, the sign of $$x$$ does not matter, so the threshold is symmetric ($$\pm x_3^*$$).

**Value.**

$$x_3^* = 1.829024679563571864389572\ldots$$

First 100 digits: 1.829024679563571864389572357364885849100767633372114116730644124619701825310128603497497255946807475. Two bisection runs agree to about 210 digits; the 100 digits shown are well inside that. No closed form found.

**How obtained.** Bisection on $$x$$ with mpmath at 250 and 400 digits of working precision, classifying an orbit as escaping (exceeds $$10^{30}$$) or collapsing (drops below $$10^{-30}$$ after $$n\gt 3$$). A grid of $$x=0,0.01,\dots,5$$ and of the negatives $$-x$$ was classified at 60 digits, and every point agrees with the threshold (all $$\vert x\vert $$ below it collapse, all above it escape).

**Structure.**
- For $$\vert x\vert \lt x_3^*$$ the orbit collapses to 0 superexponentially; for $$\vert x\vert \gt x_3^*$$ it escapes doubly exponentially. For $$\vert x\vert \le1$$ collapse is immediate, since $$f(x,2)=x^2/2\lt \tfrac12$$ and each later step divides by $$n$$.
- The boundary orbit tracks the repelling curve $$f_{n-1}=(n\,f_n)^{1/n}\approx1+\dfrac{\ln n}{n}$$ (heuristic, from inverting the step). It tends to 1, so unlike 1.1 the critical orbit does not diverge. Check: $$n(f_n-1)/\ln n=1.17,\,1.10,\,1.045,\,1.026$$ at $$n=10,\,20,\,50,\,100$$, decreasing toward 1.
- Sensitivity: offsets $$10^{-3},10^{-6},10^{-12},10^{-25},10^{-40}$$ above $$x_3^*$$ escape at $$n=9,12,17,27,37$$; the same offsets below collapse at the same $$n$$.
- Orbit samples at the critical value: $$f_1=1.82902$$, $$f_2=1.67267$$, $$f_5=1.42185$$, $$f_{10}=1.26925$$, $$f_{50}=1.08179$$, $$f_{100}=1.04723$$. Beyond about $$n=150$$ the computed orbit leaves the critical curve through loss of precision (the boundary is repelling), so no samples are quoted there.

**Code.** Mathematica (single line, not run in Mathematica from this session; the Python below was run):

```
esc[x_, nmax_] := Catch[Module[{f = x}, Do[f = f^n/n; If[f > 10^30, Throw[True]]; If[n > 3 && f < 10^-30, Throw[False]], {n, nmax}]; False]]; x3 = Block[{lo = N[9/5, 300], hi = N[2, 300], mid}, Do[mid = (lo + hi)/2; If[esc[mid, 1500], hi = mid, lo = mid], {800}]; lo]; N[x3, 60]
```

Python:

```python
from mpmath import mp, mpf, nstr
mp.dps = 300

def escapes(x, N=1500):
    f = mpf(x)
    for n in range(1, N + 1):
        f = f**n / n
        if f > mpf(10)**30:
            return True
        if f < mpf(10)**-30 and n > 3:
            return False
    return False

lo, hi = mpf(18) / 10, mpf(2)
for _ in range(800):
    mid = (lo + hi) / 2
    if escapes(mid):
        hi = mid
    else:
        lo = mid
print(nstr(lo, 60))
```

**Confidence.** Digits: numerical, cross-checked at two precisions. The classification (escape versus collapse) is checked on a grid, and the $$1+\ln n/n$$ shape of the critical orbit is a heuristic confirmed numerically, not proved.

**Date.** 2026-11-19.

#### 1.3.1 The family $$f(x,n)=f(x,n-1)^{n^\alpha}/n^\alpha$$

**Definition.** Replace the exponent $$n$$ and the denominator $$n$$ of 1.3 by the same power $$n^\alpha$$:

$$f(x,0)=x,\qquad f(x,n)=\frac{f(x,n-1)^{\,n^\alpha}}{n^\alpha}.$$

The case $$\alpha=1$$ is 1.3, so $$x^*(1)=x_3^*$$. For $$\alpha\gt 0$$ there is a threshold $$x^*(\alpha)$$ with $$f(x,n)\to0$$ for $$0\lt x\lt x^*(\alpha)$$ and $$f(x,n)\to\infty$$ for $$x\gt x^*(\alpha)$$. For integer $$\alpha\ge1$$ the threshold is symmetric ($$\pm x^*(\alpha)$$), since $$f(x,2)=x^{2^\alpha}/2^\alpha$$ has an even exponent. For non-integer $$\alpha$$ the powers of a negative $$x$$ are not real, so only $$x\gt 0$$ is considered.

**Exact relation at the threshold.** From $$f(x,2)=x^{2^\alpha}/2^\alpha$$:

$$x^*(\alpha)=\big(2^\alpha f_2\big)^{1/2^\alpha},\qquad \ln x^*(\alpha)=\frac{\alpha\ln2+\ln f_2}{2^\alpha},$$

where $$f_2$$ is the second term of the critical orbit. This is what makes the large-$$\alpha$$ limit below easy.

**Values** (truncated to 25 significant digits; each from bisection at 60 and 120 digits of working precision, agreeing to about $$10^{-57}$$):

| $$\alpha$$ | $$x^*(\alpha)$$ |
|---------|---------------|
| 1/4 | 2.298682267672064165131065 |
| 1/2 | 2.094329946125404505905751 |
| 3/4 | 1.946456320453865219291546 |
| 1 | 1.829024679563571864389572 |
| 3/2 | 1.647721863034577061099248 |
| 2 | 1.510818761302449143124759 |
| 3 | 1.317179028946357877813691 |
| 5 | 1.115175208248116377494357 |
| 10 | 1.006792159924620882007975 |

On a grid $$\alpha=0.25,0.30,\dots,10$$ (step 0.05), checked at 30 digits, $$x^*(\alpha)$$ is strictly decreasing. No closed form found for any of these.

**Large $$\alpha$$.** $$x^*(\alpha)\to1$$, and $$\ln x^*(\alpha)\sim\alpha\ln2/2^\alpha$$ (since $$f_2\to1$$ in the relation above). Check of the ratio $$2^\alpha\ln x^*/(\alpha\ln2)$$: $$1.0000268$$ ($$\alpha=10$$), $$1.00000011$$ ($$\alpha=15$$), $$1.0000000004$$ ($$\alpha=20$$), $$1.0000000000$$ ($$\alpha=30$$, to 10 digits). Values: $$x^*(15)=1.000317347977789918725339$$, $$x^*(20)=1.000013220820672077500987$$.

**Small $$\alpha$$.** $$x^*(\alpha)\to e$$ as $$\alpha\to0^+$$ (observed, not proved):

| $$\alpha$$ | 0.2 | 0.1 | 0.05 | 0.01 | 0.001 |
|----------|-----|-----|------|------|-------|
| $$x^*(\alpha)$$ | 2.3520560512 | 2.4838047275 | 2.5727542169 | 2.6744623887 | 2.7115212598 |

Heuristic reason: the step map $$y\mapsto y^{c}/c$$ with $$c=n^\alpha$$ has the repelling fixed point $$y=c^{1/(c-1)}$$, which tends to $$e$$ as $$c\to1$$. The gap $$e-x^*(\alpha)$$ is close to $$\alpha\ln(1/\alpha)$$: the ratio is 0.95 ($$\alpha=0.01$$), 0.96 ($$0.005$$), 0.97 ($$0.002$$), 0.98 ($$0.001$$) (observed only). These small-$$\alpha$$ values need up to $$3\times10^6$$ steps per orbit and were bisected to only about 15 digits.

**No threshold for $$\alpha\le0$$.** For $$\alpha=0$$ the recursion is $$f(x,n)=f(x,n-1)$$, so $$f(x,n)=x$$ for all $$n$$ (degenerate; the dividing line is $$x=1$$). For $$\alpha\lt 0$$ every start tested escapes polynomially: $$f(x,n)/n^{\vert \alpha\vert }$$ at $$n=200$$ equals 1.0270 for $$\alpha=-1$$ and 1.2231 for $$\alpha=-1/2$$, identical for $$x=0.01,1,5$$.

**Critical orbit.** As in 1.3, the orbit tracks the repelling curve $$f_{n-1}=(n^\alpha f_n)^{1/n^\alpha}\approx1+\dfrac{\alpha\ln n}{n^\alpha}$$ (heuristic, from inverting the step) and tends to 1, so it does not diverge. Check of $$(f_n-1)\,n^\alpha/(\alpha\ln n)$$:
- $$\alpha=1/2$$: 4.13, 2.95, 2.30, 1.84, 1.57, 1.36, 1.26 at $$n=2,3,5,10,20,50,100$$ (decreasing toward 1).
- $$\alpha=2$$: 0.87, 0.82, 0.83, 0.88, 0.93 at $$n=2,3,5,10,20$$ (increasing toward 1 from below).

Samples: $$\alpha=1/2$$: $$f_1=2.09433$$, $$f_{10}=1.66884$$, $$f_{50}=1.37682$$, $$f_{100}=1.29032$$; $$\alpha=2$$: $$f_1=1.51082$$, $$f_2=1.30254$$, $$f_5=1.10715$$, $$f_{10}=1.04073$$, $$f_{20}=1.01393$$. For $$\alpha=2$$ the computed orbit leaves the critical curve before $$n=50$$ through loss of precision (repelling boundary), so no later samples are quoted.

**Sensitivity.** Offsets $$10^{-3},10^{-6},10^{-12},10^{-25},10^{-40}$$ from $$x^*(\alpha)$$ escape (above) or collapse (below) at the same $$n$$: $$14,19,28,44,62$$ for $$\alpha=1/2$$ and $$6,8,11,17,22$$ for $$\alpha=2$$.

**Code.** Mathematica (single line, not run in Mathematica from this session; the Python below was run):

```
escA[x_, a_, nmax_] := Catch[Module[{f = x, e}, Do[e = N[n^a, 150]; f = f^e/e; If[f > 10^30, Throw[True]]; If[n > 3 && f < 10^-30, Throw[False]], {n, nmax}]; Null]]; xs[a_] := Block[{lo = N[1, 120], hi = N[3, 120], mid}, Do[mid = (lo + hi)/2; If[escA[mid, a, 3000] === True, hi = mid, lo = mid], {380}]; lo]; N[xs[2], 30]
```

Python:

```python
from mpmath import mp, mpf, nstr
mp.dps = 120

def escapes(x, a, N=3000):
    f = mpf(x)
    for n in range(1, N + 1):
        e = mpf(n)**a
        f = f**e / e
        if f > mpf(10)**30:
            return True
        if f < mpf(10)**-30 and n > 3:
            return False
    return None

def x_star(a, bits=380):
    lo, hi = mpf(1), mpf(3)
    for _ in range(bits):
        mid = (lo + hi) / 2
        if escapes(mid, a):
            hi = mid
        else:
            lo = mid
    return lo

for a in ["0.5", "1", "2", "10"]:
    print(a, nstr(x_star(mpf(a)), 30))
```

**Confidence.** Digits: numerical, cross-checked at two precisions. The monotonicity in $$\alpha$$ is checked on a grid; the large-$$\alpha$$ asymptotic follows from the exact relation above and matches numerically. The limit $$e$$ as $$\alpha\to0^+$$, the gap estimate, the critical-orbit shape and the behaviour for $$\alpha\lt 0$$ are numerical or heuristic, not proved.

**Date.** 2026-11-21.
