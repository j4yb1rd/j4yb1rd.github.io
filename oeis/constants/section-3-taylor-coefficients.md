## 3. Taylor coefficients of the tower $$T(a)=(1+a)^{(1+a^2)^{(1+a^3)^{\cdots}}}$$

**Definition.** For $$0\lt a\lt 1$$ and $$j_0=1$$. (With $$j_0=0$$ the outermost base is $$2$$.)

**Exact formal power series** (nested $$\exp\circ\log$$ composition on truncated rational series, checked by hand through $$a^3$$):

$$T(a)=1+a+a^3+\tfrac12a^4-\tfrac16a^5+\tfrac{19}{12}a^6+\tfrac9{20}a^7+\tfrac{13}{40}a^8+\tfrac{85}{56}a^9+\tfrac{377}{630}a^{10}+\tfrac{22}{15}a^{11}+\tfrac{17489}{10080}a^{12}+\cdots$$

Numerators (orders 1 to 16): 1, 0, 1, 1, -1, 19, 9, 13, 85, 377, 22, 17489, 140023, 757403, 8920433, 20962963. Denominators: 1, 1, 1, 2, 6, 12, 20, 40, 56, 630, 15, 10080, 110880, 554400, 2948400, 7413120.

OEIS search on 2026-09-10 found nothing, so the pair looks like a candidate for its own submission.

**Why $$1,0,1$$.** The coefficients of $$a^1,a^2,a^3$$ are always $$1,0,1$$ (direct expansion of $$\exp(Y_1\ln(1+a))$$ with $$Y_1=1+O(a^2)$$). For $$a=10^{-k}$$ the first three $$k$$-digit blocks of $$T(a)-1$$ are therefore exactly `001, 000, 001` (for $$k=3$$). The coefficient of $$a^4$$ is $$\tfrac12$$, and by $$a^5$$ it is negative, so the digits then look random. This is the same mechanism as Pickover's "schizophrenic numbers". Example for $$a=10^{-3}$$: blocks `001 000 001 000 499 834 917 116 993 185 ...`.

**Status.** Exact rationals.
