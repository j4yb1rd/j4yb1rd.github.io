## 3. The perturbed tower $$T(a)=(1+a)^{(1+a^2)^{(1+a^3)^{\cdots}}}$$: Taylor coefficients and convergence exponent

Sections 3 and 4 of the constants write-up were merged into this single section 3 on 2026-12-11, and moved out of `oeis/constants/` into `oeis/projects/` because they are not constants. The text is unchanged apart from the headings: the former section 3 is now 3.1 and the former section 4 is now 3.2. The other section numbers are unchanged, so the constants write-up has no section 4.

### 3.1 Taylor coefficients of $$T(a)$$

**Definition.** For $$0\lt a\lt 1$$ and $$j_0=1$$. (With $$j_0=0$$ the outermost base is $$2$$.)

**Exact formal power series** (nested $$\exp\circ\log$$ composition on truncated rational series, checked by hand through $$a^3$$):

$$T(a)=1+a+a^3+\tfrac12a^4-\tfrac16a^5+\tfrac{19}{12}a^6+\tfrac9{20}a^7+\tfrac{13}{40}a^8+\tfrac{85}{56}a^9+\tfrac{377}{630}a^{10}+\tfrac{22}{15}a^{11}+\tfrac{17489}{10080}a^{12}+\cdots$$

Numerators (orders 1 to 16): 1, 0, 1, 1, -1, 19, 9, 13, 85, 377, 22, 17489, 140023, 757403, 8920433, 20962963. Denominators: 1, 1, 1, 2, 6, 12, 20, 40, 56, 630, 15, 10080, 110880, 554400, 2948400, 7413120.

OEIS search on 2026-09-10 found nothing, so the pair looks like a candidate for its own submission.

**Why $$1,0,1$$.** The coefficients of $$a^1,a^2,a^3$$ are always $$1,0,1$$ (direct expansion of $$\exp(Y_1\ln(1+a))$$ with $$Y_1=1+O(a^2)$$). For $$a=10^{-k}$$ the first three $$k$$-digit blocks of $$T(a)-1$$ are therefore exactly `001, 000, 001` (for $$k=3$$). The coefficient of $$a^4$$ is $$\tfrac12$$, and by $$a^5$$ it is negative, so the digits then look random. This is the same mechanism as Pickover's "schizophrenic numbers". Example for $$a=10^{-3}$$: blocks `001 000 001 000 499 834 917 116 993 185 ...`.

**Status.** Exact rationals.

### 3.2 Convergence exponent $$S(n)$$ for $$T(a)$$

**Statement.** Let $$\tau_n(a)$$ be the tower truncated at height $$n$$ (tail replaced by 1). Then

$$\vert T(a)-\tau_n(a)\vert =\Theta\!\big(a^{S(n)}\big),\qquad S(n)=\sum_{k=j_0}^{n+1}k\approx\frac{(n+1)(n+2)}{2}.$$

**Derivation sketch.** The tail beyond level $$n$$ deviates from 1 by $$O(a^{n+1})$$. Each outer level damps the error by $$y_k\ln(1+a^k)\approx a^k$$, so the total suppression is $$a^{\sum k}$$. Convergence is doubly exponential in the height, unlike the algebraic convergence at $$a=e^{1/e}$$.

**Confirmation.** Measured digits of agreement over predicted $$\tfrac{(n+1)(n+2)}2\log_{10}(1/a)$$ tends to 1 (ratio 1.29 to 1.05 over $$n=5..40$$ for $$a=1/2$$). For $$a=1/2$$, $$n=88$$ levels give 1000 digits.

**Level count used in code.** $$n(\text{prec})\approx\Big\lceil\sqrt{2(\text{prec}+25)/\log_{10}(1/a)}\Big\rceil+6$$.

**Status.** Derived, numerically confirmed; breaks down as $$a\to1^-$$ (use double $$n$$) and at $$a=1$$.
