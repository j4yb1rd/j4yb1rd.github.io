## 2. The critical tetration base $$a=e^{1/e}$$ and its bottleneck constants

All constants in this section come from the saddle-node bottleneck of the power tower $$x^{x^{x^{\cdots}}}$$ at the critical base $$a=e^{1/e}$$ (source doc `power-tower-bottleneck`). They are numbered 2.1 to 2.5.

### 2.1 The critical tetration base $$a=e^{1/e}$$

**Value.** $$a=e^{1/e}\approx1.4446678610$$, the right endpoint of convergence of the infinite power tower $$x^{x^{x^{\cdots}}}$$.

**Background.** At $$x=a$$ the tower converges to $$e$$, because $$y=e$$ solves $$a^y=y$$. The fixed point is neutral: for $$f(y)=a^y$$,
$$f'(e)=a^e\ln a=e\cdot\tfrac1e=1.$$
So the curve $$y=a^y$$ is tangent to the diagonal at $$(e,e)$$, a parabolic (saddle-node type) fixed point. Consequences: at $$\delta=0$$ the tower converges only algebraically, $$a^{\wedge\wedge}k\approx e-\tfrac{2e}{k}$$, not geometrically; and for any base slightly above $$a$$ the tower diverges, but only after a long plateau near $$e$$.

**Status.** Exact.

### 2.2 Saddle-node normal-form constants $$A$$, $$B$$, $$AB$$

**Setup.** Perturbed base $$c_1(n)=a+e^{-n}$$, finite tower $$y_0=1$$, $$y_{k+1}=c_1(n)^{y_k}$$. Write $$z_k=y_k-e$$ and $$\delta=e^{-n}$$. Expanding $$y_{k+1}=c_1^{\,y_k}$$ to second order near $$(y,\delta)=(e,0)$$:

$$z_{k+1}-z_k\approx A z_k^2+B\delta.$$

**Values.**
- $$A=\tfrac12 f''(e)=\tfrac12 a^e(\ln a)^2=\dfrac{1}{2e}$$.
- $$B=\partial_c\,(c^y)\big\vert _{c=a,\,y=e}=e\,a^{e-1}=\dfrac{e^2}{a}$$.
- $$AB=\dfrac{e}{2a}=\tfrac12 e^{1-1/e}\approx0.940798$$.

**Use.** The continuum solution is $$z(k)=\sqrt{B\delta/A}\,\tan(\omega(k-k_0))$$ with $$\omega=\sqrt{AB\delta}$$. This is odd about the crossing point $$k_0$$ where the tower value equals $$e$$.

**Status.** Exact (a calculus computation).

### 2.3 Bottleneck length constants: $$K^*(n)$$

**Definition.** $$K^*(n)$$ is the number of tower iterations before $$c_1(n)^{\wedge\wedge}k$$ leaves the neighborhood of $$e$$ and blows up (measured as the first crossing of $$y=50$$).

**Derivation.** The full crossing time of the tan profile, from deep negative $$z$$ to large positive $$z$$, is $$\pi/\omega$$. With $$\delta=e^{-n}$$:

$$K^*(n)\sim\frac{\pi}{\sqrt{AB}}\,e^{n/2}=\pi\sqrt2\,e^{(1/e-1)/2}\cdot e^{n/2}\approx3.2389\,e^{n/2}.$$

Check: $$\pi/\sqrt{0.940798}=3.2389$$.

**Status.** Asymptotic law, confirmed numerically (see 2.4 and 2.5).

### 2.4 $$a_n$$ constant $$C_1=1.619465$$

**Definition.** $$a_n=a^{(1)}(n)=\min\{k: c_1(n)^{\wedge\wedge}k\gt e\}$$.

**Derivation.** This is exactly the crossing point $$k_0$$ of the tan profile, the temporal midpoint of the bottleneck, so $$a_n\sim\tfrac12K^*(n)$$:

$$a_n\sim\frac{\pi}{2\sqrt{AB}}\,e^{n/2}=\frac{\pi}{\sqrt2}\,e^{(1/e-1)/2}\,e^{n/2}\approx1.6195\,e^{n/2}.$$

**Numerical confirmation.** $$a_n/K^*(n)\to0.5000$$ (0.4969 at $$n=10$$, 0.4999 at $$n=18$$); consecutive ratios $$a_{n+1}/a_n\to\sqrt e\approx1.6487$$.

**Values.** $$a_n$$ for $$n=0,\dots,18$$: 2, 2, 4, 6, 11, 18, 31, 52, 86, 144, 238, 394, 651, 1074, 1773, 2925, 4824, 7956, 13119.

**Status.** Asymptotic law, matches numerics.

### 2.5 The seven perturbation constants $$\kappa_i$$ and $$C_i$$

**Family.** All seven bases perturb the same critical value $$a=e^{1/e}$$, differing only in where the $$e^{-n}$$ perturbation is injected:

$$
\begin{aligned}
c_1(n)&=e^{1/e}+e^{-n}, & c_2(n)&=e^{\,1/e+e^{-n}}, & c_3(n)&=e^{\,1/e+e^{-n}}+e^{-n},\\
c_4(n)&=(e+e^{-n})^{1/e}, & c_5(n)&=(e+e^{-n})^{1/e}+e^{-n}, & c_6(n)&=(e+e^{-n})^{\,1/e+e^{-n}},\\
c_7(n)&=(e+e^{-n})^{\,1/e+e^{-n}}+e^{-n}.
\end{aligned}
$$

**Key fact.** Each $$c_i(n)=a+\kappa_i e^{-n}+O(e^{-2n})$$. Only the linear term drives the bottleneck, so $$\delta\to\kappa_i e^{-n}$$ and

$$a^{(i)}(n)\sim C_i\,e^{n/2},\qquad C_i=\frac{\pi}{2\sqrt{AB\,\kappa_i}}=\frac{1.619465}{\sqrt{\kappa_i}}.$$

**Closed forms.** $$\kappa_i$$ is the linear-response coefficient: the derivative of $$c_i$$ with respect to the perturbation at 0. For $$f(u,v)=u^v$$ at $$(e,1/e)$$ the two partials are $$\partial_v f=a$$ and $$\partial_u f=a/e^2$$. Then

$$\kappa_1=1,\ \ \kappa_2=a,\ \ \kappa_3=a+1,\ \ \kappa_4=\frac{a}{e^2},\ \ \kappa_5=\frac{a}{e^2}+1,\ \ \kappa_6=a\Big(1+\frac1{e^2}\Big),\ \ \kappa_7=a\Big(1+\frac1{e^2}\Big)+1.$$

($$\kappa_6=\kappa_2+\kappa_4$$ by the chain rule.)

| i | $$\kappa_i$$ | predicted $$C_i$$ | fitted $$C_i$$ (from $$n=16,18$$) |
|---|-----------|-----------------|--------------|
| 1 | 1.000000 | 1.619465 | 1.619445 |
| 2 | 1.444668 | 1.347372 | 1.347292 |
| 3 | 2.444668 | 1.035766 | 1.035703 |
| 4 | 0.195515 | 3.662538 | 3.662542 |
| 5 | 1.195515 | 1.481134 | 1.481026 |
| 6 | 1.640182 | 1.264520 | 1.264514 |
| 7 | 2.640182 | 0.996678 | 0.996656 |

Agreement to 4 to 5 significant figures.

**Exact offset relation.** Since $$C_j/C_i=e^{s/2}$$ needs $$s=\ln(\kappa_i/\kappa_j)$$ to be an integer, only one pair qualifies: $$\kappa_2/\kappa_4=e^2$$ exactly, because $$\partial_v f/\partial_u f=e^2$$ at $$(e,1/e)$$. This gives

$$a^{(4)}(n)=a^{(2)}(n+2)\quad\text{for every }n=0,\dots,29\text{ checked (verified, not proved for all }n).$$

This is stronger than the asymptotics alone force: at $$n=0$$ the bases visibly differ ($$c_4(0)=1.62113$$ vs $$c_2(2)=1.65403$$).

**Near miss, not real.** $$\kappa_7/\kappa_1=2.640182$$ has $$\ln=0.9708$$, close to 1, but $$a^{(7)}(n+1)=a^{(1)}(n)$$ breaks at $$n=5$$.

**Consequences.** Increasing $$n$$ by 2 multiplies any $$a^{(i)}(n)$$ by $$e$$; consecutive terms grow by $$\sqrt e$$.

**Status.** Closed forms exact; asymptotic law confirmed numerically; the $$(2,4)$$ offset verified to $$n=29$$.
