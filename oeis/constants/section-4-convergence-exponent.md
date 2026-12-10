## 4. Convergence exponent $$S(n)$$ for $$T(a)$$

**Statement.** Let $$\tau_n(a)$$ be the tower truncated at height $$n$$ (tail replaced by 1). Then

$$\vert T(a)-\tau_n(a)\vert =\Theta\!\big(a^{S(n)}\big),\qquad S(n)=\sum_{k=j_0}^{n+1}k\approx\frac{(n+1)(n+2)}{2}.$$

**Derivation sketch.** The tail beyond level $$n$$ deviates from 1 by $$O(a^{n+1})$$. Each outer level damps the error by $$y_k\ln(1+a^k)\approx a^k$$, so the total suppression is $$a^{\sum k}$$. Convergence is doubly exponential in the height, unlike the algebraic convergence at $$a=e^{1/e}$$.

**Confirmation.** Measured digits of agreement over predicted $$\tfrac{(n+1)(n+2)}2\log_{10}(1/a)$$ tends to 1 (ratio 1.29 to 1.05 over $$n=5..40$$ for $$a=1/2$$). For $$a=1/2$$, $$n=88$$ levels give 1000 digits.

**Level count used in code.** $$n(\text{prec})\approx\Big\lceil\sqrt{2(\text{prec}+25)/\log_{10}(1/a)}\Big\rceil+6$$.

**Status.** Derived, numerically confirmed; breaks down as $$a\to1^-$$ (use double $$n$$) and at $$a=1$$.
