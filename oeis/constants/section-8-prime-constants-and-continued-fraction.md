## 8. An alternating prime sum and a self-referential continued fraction

Derived 2026-11-11. The OEIS numbers below were given by the user or confirmed by web search as noted. Decimal constants are truncated (not rounded). On 2026-12-09 the former 8.2 (the prime constant in base $$b$$) and the former 8.4 (sums over a set) were moved to their own file, `section-8-3-prime-constant-and-sums-over-a-set`, as section 8.3, and the continued fraction, formerly 8.3, became 8.2 here.

### 8.1 Alternating sum of prime reciprocals (OEIS A078437)

**Definition.** $$\Sigma_{\pm}=\tfrac12-\tfrac13+\tfrac15-\tfrac17+\tfrac1{11}-\cdots=\sum_{k\ge1}(-1)^{k+1}/p_k$$.

**Value.** $$\Sigma_{\pm}=0.26960635197167\ldots$$, the decimal expansion in OEIS A078437 (offset 0, 14 listed terms 2, 6, 9, 6, 0, 6, 3, 5, 1, 9, 7, 1, 6, 7). Identified by the user on 2026-11-11 and confirmed by web search.

**Our computation.** Summed over all primes up to $$10^8$$ (5,761,455 terms) in floating point and averaged consecutive partial sums, giving 0.2696063520. This agrees with A078437 to 10 digits (0.26960635197), consistent with the expected error of the averaging.

**Background.** The series converges (terms decrease to 0, signs alternate) but only conditionally, since $$\sum 1/p$$ diverges. Partial sums oscillate around the limit; averaging neighbouring partial sums (and averaging again, as in the A078437 comment by Jon E. Schoenfield) converges much faster. Related: A242301 to A242304 (powers $$x=2,\dots,5$$).

**Confidence.** Known OEIS constant; no closed form known.

**Date.** 2026-11-11.

### 8.2 A self-referential continued fraction (OEIS A402040, A402041, A402042)

**Definition.**

$$\mathcal C=1+\cfrac{1}{1+\cfrac{2}{1+\cfrac{4}{3+\cfrac{20}{13+\cfrac{340}{229+\cdots}}}}}$$

The convergents are $$p_n/q_n$$: 1/1, 2/1, 4/3, 20/13, 340/229, 84660/56861, ... The partial numerators 1, 2, 4, 20, 340, ... are the earlier convergent numerators $$p_{n-1}$$ and the partial denominators 1, 1, 3, 13, 229, ... are the earlier convergent denominators $$q_{n-1}$$ (from a user-supplied image).

**Recurrence.** $$p_n=p_{n-1}(q_{n-1}+p_{n-2})$$, $$q_n=q_{n-1}^2+p_{n-1}q_{n-2}$$, with $$p_{-1}=p_0=1$$, $$q_{-1}=0$$, $$q_0=1$$. Checked against all six convergents in the source image.

**Value.**

$$\mathcal C=1.488869067977066594121068\ldots$$

First 100 digits: 1.488869067977066594121068571592505436354535296007033211228401411165520471904918942344324345976380266.

The same 100 digits without the decimal point (offset 1): 1488869067977066594121068571592505436354535296007033211228401411165520471904918942344324345976380266.

**OEIS numbers (given by the user).** A402040 is the decimal expansion, A402041 the numerators (1, 2, 4, 20, 340, 84660, 4842636660, 15751378504924735860, ...) and A402042 the denominators (1, 1, 3, 13, 229, 56861, 3252560461, 10579424909623656781, ...), both with offset 0. The numerator and denominator are coprime for every convergent checked ($$n\le9$$).

**Growth.** Both sequences grow doubly exponentially. In the computation through $$n=14$$, $$\log_{10}q(n)/2^n$$ settles at 0.14862860984754..., so $$q(n)\approx B^{2^n}$$ with $$B\approx1.408$$, and $$p(n)\approx1.4889\,q(n)$$. Hence $$a(n)=O(2^{2^n})$$; the digit counts 1, 1, 1, 2, 3, 5, 10, 20, 39, 77, 153, 305 ($$n=0,\dots,11$$) roughly double at each step. The constant $$B$$ and the bound are numerical, not proved. For this reason only a few terms were listed in each sequence entry.

**Convergence.** Quadratic: the number of correct digits roughly doubles each step, and the value is stable to 40 digits by $$n=9$$.

**Code.** Mathematica (single line, not run in Mathematica from this session; the Python below was run):

```
Block[{P={1,1},Q={0,1},pn,qn},Do[pn=Q[[-1]]*P[[-1]]+P[[-1]]*P[[-2]]; qn=Q[[-1]]^2+P[[-1]]*Q[[-2]]; AppendTo[P, pn]; AppendTo[Q, qn],{14}]; RealDigits[N[P[[-1]]/Q[[-1]], 100]][[1]]]
```

Python:

```python
from decimal import Decimal, getcontext
getcontext().prec = 120
p0, p1, q0, q1 = 1, 1, 0, 1
for _ in range(14):
    p0, p1, q0, q1 = p1, q1*p1 + p1*p0, q1, q1*q1 + p1*q0
print(str(Decimal(p1)/Decimal(q1))[:101])
```

Earlier variants of the same code, kept from the first write-up of this entry: Mathematica (juxtaposition for multiplication, one line)

```
Block[{P={1,1},Q={0,1},pn,qn},Do[pn=Q[[-1]]P[[-1]]+P[[-1]]P[[-2]];qn=Q[[-1]]^2+P[[-1]]Q[[-2]];AppendTo[P,pn];AppendTo[Q,qn],{14}];RealDigits[N[P[[-1]]/Q[[-1]],100]][[1]]]
```

and Python printing the first 100 digits without the decimal point:

```python
from decimal import Decimal, getcontext
getcontext().prec = 120
p0, p1, q0, q1 = 1, 1, 0, 1
for _ in range(14):
    p0, p1, q0, q1 = p1, q1*p1 + p1*p0, q1, q1*q1 + p1*q0
print(str(Decimal(p1)/Decimal(q1)).replace('.', '')[:100])
```

**Earlier OEIS note.** Before the numbers were assigned: draft saved as `oeis-draft-self-referential-cf.txt` (no A-numbers). Companion sequences: numerators 1, 2, 4, 20, 340, 84660; denominators 1, 1, 3, 13, 229, 56861.

**Confidence.** Digits numerical at 120-digit working precision; recurrence verified against the source image. No closed form known.

**Date.** 2026-11-11.
