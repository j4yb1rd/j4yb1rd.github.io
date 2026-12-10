# Constants, section 6: repeated application of the 24 functions (6.1 to 6.7)

Section 5 is in `constants-section-5` and `constants-section-5-part-2`. Section 6.8 (the complete list of the 576 nests, with limits and attracting, neutral and repelling real solutions in one column) is in `compositions-and-iterations-table-2` to `-table-5`; the C-label definitions are the plain-text file `compositions-and-iterations-table-1`. Section numbers match `constants/index`.

## 6. Repeated application of the 24 functions: $$f(f(f(\cdots)))$$ and $$f(g(f(g(\cdots))))$$

**Definition.** Take the same 24 functions as in Section 5a. For one function $$f$$, the infinite nest $$f(f(f(\cdots)))$$ is read as the limit of the partial compositions $$P_n = f^{\circ n}(x_0)$$. For an ordered pair $$(f,g)$$ with $$f\ne g$$, the infinite nest $$f(g(f(g(\cdots))))$$ is read as the limit of the partial compositions with outermost function $$f$$,

$$P_1 = f(x_0),\quad P_2 = f(g(x_0)),\quad P_3 = f(g(f(x_0))),\quad P_4 = f(g(f(g(x_0)))),\ \ldots$$

Write $$h = f\circ g$$. Then $$P_{2k}=h^{k}(x_0)$$ and $$P_{2k+1}=h^{k}(f(x_0))$$, so the even-indexed and the odd-indexed subsequences are both orbits of $$h$$, and the subsequence limits are the points of the attracting cycles of $$h$$ (or divergence directions). The ordered pair $$(g,f)$$ is the other nest, with outermost function $$g$$; its limits are the images $$g(L)$$ of the limits $$L$$ of $$(f,g)$$. All $$24$$ single functions and all $$24\cdot23=552$$ ordered pairs are covered, $$576$$ entries in total, in the order of the 24 functions listed in Section 5a (entry $$24(a-1)+b$$ is $$f_a\circ f_b$$, with $$f_a=f_b$$ meaning the single iteration).

**Conventions.**

- Radians, principal branches as implemented in mpmath, with $$\operatorname{arccot}x=\arctan(1/x)$$, $$\operatorname{arcsec}x=\arccos(1/x)$$, $$\operatorname{arccsc}x=\arcsin(1/x)$$ and likewise for the hyperbolic ones. Iteration runs in the complex plane, so $$\arcsin 2$$, $$\operatorname{arcosh}0.5$$ and similar are used with their principal complex values.
- On a branch cut the sign of the imaginary part follows mpmath, and the conjugate value is the other branch. Complex limits are therefore given as a pair $$x\pm iy$$ when both signs occur.
- For a complex limit point: real part, imaginary part and absolute value are all printed. When two limit points are complex conjugates they are merged into one item with $$\pm$$ on the imaginary part.
- A **neutral** limit means a fixed point with multiplier exactly $$1$$, where convergence is only algebraic (like $$1/\sqrt n$$); the limit is still exact. An **attracting** limit has multiplier of modulus below $$1$$ (given). Divergence directions are $$+\infty$$, $$-\infty$$, $$\pm i\infty$$.
- "Starting point" is reported for real starts $$x_0$$ and for 60 sampled complex starts with $$\vert z\vert \lt 4$$.

### 6.1 What was done

1. Defined the nested expression as the limit of partial compositions with outermost $$f$$ (above), so that the even and odd subsequences are orbits of $$h=f\circ g$$ in the two phases.
2. Wrote one implementation of all 24 functions in numpy (complex128) with explicit branch fixes so that the sign of the zero imaginary part on the real-axis cuts agrees with mpmath, and a second implementation in mpmath for reruns.
3. Ran $$5000$$ iterations of $$h$$ from a grid of about $$127$$ real starts for every one of the 576 maps: $$\pm1000,\pm100,\pm50,\pm20,\pm10$$, the integers and simple fractions from $$-6$$ to $$6$$, $$\pm0.01$$, $$0$$, $$\pm1$$, $$\pm e$$, $$\pm\sqrt2$$, 61 equally spaced points in $$[-6,6]$$ and 40 random points in $$[-10,10]$$.
4. Recorded, for each start, the tail of the orbit and its status (finite, diverged, hit a pole).
5. Reran every start whose numpy orbit left the safe range (modulus above $$10^{100}$$ or below $$10^{-100}$$) in mpmath at 40 digits with log-magnitude tracking and clipping at $$10^{400}$$, because overflow in double precision produced false poles for `sinh`, `cosh`, `csch` and related maps.
6. Classified each orbit as: converging to an attracting fixed point; converging to a neutral fixed point; converging to an attracting cycle of period $$p$$ (found by Newton iteration on $$h^{p}(x)-x$$ with a multiplier check); diverging to $$\pm\infty$$ or $$\pm i\infty$$; alternating between $$0$$ and $$\infty$$; bounded and aperiodic; undefined (exact pole hit); or **not determined** (trigonometric functions of values above $$10^{35}$$ cannot be evaluated, so the later orbit is unknowable).
7. Used a multiplier test and a monotone-approach test to throw out spurious attractors in chaotic maps (`tan`, `cot`, `sec` families), which otherwise showed fake cycles.
8. Polished every attractor to 140 digits (Newton with a numerical derivative; for neutral and multiple roots a Newton step on $$F/F'$$ at about three times the target precision), then kept the first 25 digits, truncated. 492 of 500 attractors polished. Of the other 8, seven are limits at exactly $$0$$ and need no polishing, and the eighth (`csc∘cos`) turned out not to be a cycle at all (step 11).
9. Detected the sixteen identity maps (for example `sinh∘asinh`, `sin∘asin`), the idempotent maps and the maps with $$h^{q}=\mathrm{id}$$ for $$q=2,3,4$$ (for example `acos∘cos`), where each real start settles into its own cycle at once. These are reported as start-dependent with a worked example from $$x_0=1$$ (or $$2$$) rather than a single limit, because there is a continuum of limits.
10. Sampled 60 complex starts with $$\vert z\vert \lt 4$$ per map and counted how many land on a limit already found for real starts, how many on a new attracting limit, how many diverge, and how many are aperiodic or unresolved.
11. Fixed errors found during review: the first pass reported a spurious 5-cycle for `csc∘cos` (it is a bounded aperiodic orbit with two bands, one in $$[2.74,3.28]$$ and one in $$[-1.26,-1.19]$$); a grid start of $$-0.01$$ for `sinh` was misfiled as $$+\infty$$ (slow escape, now $$-\infty$$); and the 8 unpolishable limits at $$0$$ were reclassified as exact (below).

12. Added the real solutions of $$x=h(x)$$ for every nest (step list in 6.5), as the **primary contents** of each loop.

No OEIS A-numbers are assigned here, and no OEIS lookup of these constants was done in this pass.

### 6.2 Outcomes of the 576 maps

| Outcome | Count |
|---------|-------|
| Converges to one value, independent of the start | 155 |
| Oscillates: a cycle of period $$p\gt 1$$ (93 of period 2, one of period 4), independent of the start | 94 |
| Bounded aperiodic orbit, no limit | 53 |
| Diverges, independent of the start | 11 |
| Not determined (chaotic with huge excursions) | 4 |
| Start-dependent: several limits, depending on $$x_0$$ | 163 |
| Start-dependent because $$h$$ is an identity, idempotent or of finite order (a continuum of limits, each exact) | 96 |
| Total | 576 |

Of the 155 single-limit maps, 59 have limit exactly $$0$$. Every one of those is either neutral at $$0$$ (`sin`, `asin`, `atan`, `tanh`, `asinh`, `atanh` and compositions of them) or superattracting at $$0$$ (for example `sech∘cot`).

### 6.3 The 24 single functions

| Function | Outcome |
|----------|---------|
| `sin`, `asin`, `atan`, `tanh`, `asinh`, `atanh` | converges to $$0$$ (neutral, multiplier $$1$$, slow) |
| `cos` | converges to the Dottie number $$0.7390851332151606416553\ldots$$ |
| `sech` | converges to the solution of $$\operatorname{sech}x=x$$, $$0.7650099545507321226553\ldots$$ |
| `acos` | period 2, the complex-conjugate pair $$0.96226600633\ldots\pm1.11097438808\ldots i$$ |
| `acsc` | period 2, the pair $$\pm0.93202002935\ldots i$$ |
| `acoth` | period 2, the pair $$\pm0.86033358901\ldots i$$ |
| `asech` | period 2, the pair $$0.60420615251\ldots\pm1.33026013948\ldots i$$ |
| `acosh` | converges to the complex fixed point $$0.97605451833\ldots+0.87095146576\ldots i$$ |
| `csc` | start-dependent, $$\pm1.11415714087\ldots$$ by the sign of $$x_0$$ |
| `acot` | start-dependent, $$\pm0.86033358901\ldots$$ |
| `coth` | start-dependent, $$\pm1.19967864025\ldots$$ |
| `acsch` | start-dependent, $$\pm0.93202002935\ldots$$ |
| `asec` | start-dependent, a complex-conjugate pair of fixed points $$0.89811301398\ldots\pm0.62613521601\ldots i$$ |
| `sinh` | diverges to $$+\infty$$ for $$x_0\gt 0$$ and to $$-\infty$$ for $$x_0\lt 0$$ (start-dependent; $$x_0=0$$ stays at $$0$$) |
| `cosh` | diverges to $$+\infty$$ |
| `csch` | no limit: absolute value alternates between astronomically small and large values, subsequence limits $$0$$ and $$\pm\infty$$ with the sign of $$x_0$$ |
| `tan`, `cot`, `sec` | bounded aperiodic orbit, no limit |

Two numbers occur twice among the singles: $$0.8603335890\ldots$$ is the real limit of `acot` and the modulus of the imaginary limits of `acoth`, and $$0.9320200293\ldots$$ is the real limit of `acsch` and the modulus of the imaginary limits of `acsc`.

### 6.4 Structure found

- **Neutral zeros.** $$0$$ is a neutral fixed point of $$\sin$$, $$\arcsin$$, $$\arctan$$, $$\tanh$$, $$\operatorname{arsinh}$$ and $$\operatorname{artanh}$$, each with multiplier $$1$$, so each of these converges like $$1/\sqrt n$$ (for example $$\sin^{n}x_0\sim\sqrt{3/n}$$).
- **Superattracting zeros.** Compositions such as `sech∘cot`, `csch∘cot`, `sech∘csc`, `sech∘csch` and `csch∘coth` send the orbit to $$0$$ faster than exponentially. $$h$$ itself is undefined at $$0$$ (because the inner function has a pole), so $$0$$ is a limit and not a fixed point.
- **Sign-symmetric attractors.** `csc`, `acot`, `coth` and `acsch` are odd functions with a pair of attracting fixed points $$\pm L$$; the sign of $$x_0$$ decides which one. `acoth` and `acsc` instead give a 2-cycle $$\{iy,-iy\}$$ for every real start.
- **Alternation between $$0$$ and $$\infty$$.** For `csch`, $$\vert x_n\vert $$ alternates between astronomically small and astronomically large values, so the two subsequence limits are $$0$$ and $$\pm\infty$$.
- **Bounded chaos.** `tan`, `cot`, `sec`, `csc∘cos` and 49 further maps have bounded orbits with no cycle and no limit.
- **Identity-like maps.** Sixteen maps are the identity on their domain (`sin∘asin`, `sinh∘asinh`, ...), so the nest with outermost $$f$$ has even-indexed terms $$x_0$$ and odd-indexed terms $$f(x_0)$$: every point is a limit.
- **Other finite-order maps.** Some maps have $$h^{q}=\mathrm{id}$$ on the set the orbit enters after at most 4 steps, with $$q=2,3$$ or $$4$$ (for example `acsc∘cos` with $$q=3$$); each starting point then gives its own exact cycle of length $$q$$.
- **Divergence is rare.** Only eleven maps diverge for every real start: `cosh`, `sinh∘cosh`, `cosh∘sinh`, `cot∘sech`, `csc∘sech`, `coth∘sech`, `csch∘sech`, and four slow ones found by analysis, `cosh∘asinh` ($$x_k=\sqrt{x_0^2+k}$$), `sinh∘acosh` (to $$+i\infty$$, like $$i\sqrt k$$), and `asinh∘cosh`, `acsch∘sech` (like $$\tfrac12\ln k$$).
- **Not determined.** `tan∘csch`, `cot∘sinh`, `sec∘sinh` and `sec∘cosh` apply a trigonometric function to numbers above $$10^{35}$$ at some step, so the orbit cannot be continued at any finite precision we used.

### 6.5 Real solutions of $$x=f(g(x))$$

Every entry of the list ends with the real solutions of $$x=f(g(x))$$, that is the real fixed points of $$h=f\circ g$$ (for a single function, of $$x=f(x)$$). These are the principal contents of the loop: if the nest has a real limit $$L$$ for real starts, then $$L$$ is a real solution, and an attracting real solution is exactly a limit that real starts can reach. Repelling and neutral solutions are not reached by the iteration (except the neutral ones that attract from one side, such as $$0$$ for `sin`), but they are still solutions of the equation.

**Method.**

1. Evaluated $$h(x)-x$$ on the grid $$x=-200,-199.799,\ldots,200$$ (400001 points) in complex arithmetic with principal branches, and kept the points where $$h(x)$$ is real (imaginary part below $$10^{-11}$$ relative), so that a solution may pass through complex intermediate values such as $$\arcsin 2$$.
2. Took every sign change of $$\operatorname{Re}h(x)-x$$ between neighboring real points (discarding sign changes across a pole) and every grid point where it is exactly zero as a candidate.
3. Polished each candidate with Newton's method at 140 digits (the $$F/F'$$ variant at triple precision for multiple roots, with an exact shortcut at $$0$$), then checked $$\vert h(x)-x\vert \lt 10^{-100}$$ with real input. The multiplier $$\vert h'(x)\vert $$ is reported: below $$1$$ attracting, equal to $$1$$ neutral, above $$1$$ repelling.
4. Marked a map as an **identity** when $$\vert h(x)-x\vert \lt 10^{-9}$$ on a run of at least 500 grid points and the identity held to $$10^{-40}$$ at several test points in 60-digit arithmetic. Four maps (`asinh∘cosh`, `acosh∘sinh`, `asech∘csch`, `acsch∘sech`) approach the identity for large $$x$$ but never reach it (for example $$\operatorname{arsinh}\cosh x\gt x$$ for all $$x$$), and are listed as having no solution.
5. Listed at most 12 solutions per map, the ones of smallest absolute value; the entry says how many were found in $$[-200,200]$$ when there are more.

**Outcome of the 576 equations.**

| Real solutions of $$x=h(x)$$ | Maps |
|---|---|
| None | 130 |
| Exactly one | 200 |
| Two to twelve | 162 |
| More than twelve (infinitely many expected) | 60 |
| Every point of an interval (identity maps, eg. `sin∘asin`, `asin∘sin`, `acosh∘cosh`) | 24 |

At least one attracting real solution exists for 138 maps. Every nonzero real limit that the iteration reaches is among the listed attracting solutions; the pairs $$\pm L$$ for `csc`, `acot`, `coth` and `acsch` appear as two attracting solutions. A limit at $$0$$ is a solution only when $$h(0)=0$$: for the superattracting cases such as `sech∘cot`, $$h$$ is undefined at $$0$$, so $$0$$ is a limit but not a solution. For the 2-cycle maps (`acos`, `acsc`, `acoth`, `asech`) there is no real solution: the limits are complex.

### 6.6 Caveats

- Real starts are a grid of about 127 points per map; complex starts are 60 samples with $$\vert z\vert \lt 4$$ per map. "Independent of the start" means independent over those samples, not proved.
- Convergence rates for neutral limits are slow; the printed values are the exact fixed points, not partial compositions.
- Maps that diverge slower than the 5000-iteration scan can resolve (the four slow ones above) were first labeled bounded; they were corrected by analysis. Other slow divergers, if any, would still appear as aperiodic.
- Aperiodic means no cycle was detected over $$5000$$ iterations from the grid; it is not a proof of chaos.
- The 4 undetermined maps could not be decided with the tools used.
- Principal-branch complex values on cuts follow mpmath; with other conventions the signs of imaginary parts may swap.
- Exceptional starts (poles and fixed points of the inner functions) are listed per entry, but the list is of the grid starts only.
- The real solutions are found on a grid of spacing $$0.001$$ over $$[-200,200]$$; near poles and near $$0$$ for maps like `sin∘cot` there are solutions closer together than that, which are missed. Solutions with $$\vert x\vert \gt 200$$ were not searched. At most 12 solutions are listed per map.

### 6.7 Reproduction

```python
import mpmath as mp
mp.mp.dps = 140
F = dict(sin=mp.sin, cos=mp.cos, tan=mp.tan, cot=mp.cot, sec=mp.sec, csc=mp.csc,
         asin=mp.asin, acos=mp.acos, atan=mp.atan, acot=mp.acot, asec=mp.asec, acsc=mp.acsc,
         sinh=mp.sinh, cosh=mp.cosh, tanh=mp.tanh, coth=mp.coth, sech=mp.sech, csch=mp.csch,
         asinh=mp.asinh, acosh=mp.acosh, atanh=mp.atanh, acoth=mp.acoth, asech=mp.asech, acsch=mp.acsch)

def orbit(f, g, x0, n):
    """Partial compositions P_1..P_n with outermost f: f, f(g), f(g(f)), ..."""
    fs = [f, g] if g else [f]
    x, out = mp.mpmathify(x0), []
    seq = []
    for i in range(n):
        seq.append(fs[i % len(fs)])
        y = x
        for fn in reversed(seq):          # innermost is applied first
            y = F[fn](y)
        out.append(y)
    return out

def h_orbit(f, g, x0, k):
    """Orbit of h = f(g(.)) used for the even-indexed subsequence."""
    x, out = mp.mpmathify(x0), []
    for _ in range(k):
        x = F[f](F[g](x)) if g else F[f](x)
        out.append(x)
    return out

def polish_cycle(f, g, x, p):
    """Newton on h^p(x) - x, starting from an approximate cycle point."""
    def H(z):
        for _ in range(p):
            z = F[f](F[g](z)) if g else F[f](z)
        return z
    return mp.findroot(lambda z: H(z) - z, x)

# Example: the Dottie number as the limit of cos(cos(cos(...)))
print(mp.findroot(lambda z: mp.cos(z) - z, 0.74))
```

**Status.** Numerical (140-digit polish, first 25 digits kept) for the polished attractors; closed-form values ($$0$$) exact; classification by orbit tests on the real grid and the complex sample, not a proof.

**Date.** 2026-10-23.
