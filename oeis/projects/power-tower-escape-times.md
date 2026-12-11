## Escape times of the power tower near $$e^{1/e}$$

The infinite power tower $$x^{x^{x^{\cdots}}}$$ converges for $$x\le e^{1/e}$$ and diverges above it. Perturb the base slightly above $$e^{1/e}$$ by an amount of size $$e^{-n}$$ and build the finite tower $$y_0=1$$, $$y_{k+1}=c^{\,y_k}$$. The tower stalls near $$e$$ for a long time before it escapes. Define the escape time

$$a^{(i)}(n)=\min\{k:\ y_k\gt e\}\quad\text{for the base }c=c_i(n).$$

### The seven bases

$$
\begin{aligned}
c_1(n)&=e^{1/e}+e^{-n}, & c_2(n)&=e^{\,1/e+e^{-n}}, & c_3(n)&=e^{\,1/e+e^{-n}}+e^{-n},\\
c_4(n)&=(e+e^{-n})^{1/e}, & c_5(n)&=(e+e^{-n})^{1/e}+e^{-n}, & c_6(n)&=(e+e^{-n})^{\,1/e+e^{-n}},\\
c_7(n)&=(e+e^{-n})^{\,1/e+e^{-n}}+e^{-n}.
\end{aligned}
$$

### Table

Computed with mpmath at 80 digits for $$n=0,\dots,18$$.

| $$n$$ | $$a^{(1)}(n)$$ | $$a^{(2)}(n)$$ | $$a^{(3)}(n)$$ | $$a^{(4)}(n)$$ | $$a^{(5)}(n)$$ | $$a^{(6)}(n)$$ | $$a^{(7)}(n)$$ |
|---|---|---|---|---|---|---|---|
| 0 | 2 | 1 | 1 | 3 | 2 | 1 | 1 |
| 1 | 2 | 2 | 2 | 5 | 2 | 2 | 2 |
| 2 | 4 | 3 | 2 | 9 | 3 | 3 | 2 |
| 3 | 6 | 5 | 4 | 15 | 6 | 5 | 4 |
| 4 | 11 | 9 | 7 | 26 | 10 | 8 | 6 |
| 5 | 18 | 15 | 11 | 43 | 17 | 14 | 11 |
| 6 | 31 | 26 | 19 | 72 | 28 | 24 | 19 |
| 7 | 52 | 43 | 33 | 119 | 47 | 40 | 31 |
| 8 | 86 | 72 | 55 | 198 | 79 | 67 | 53 |
| 9 | 144 | 119 | 91 | 327 | 131 | 112 | 88 |
| 10 | 238 | 198 | 152 | 541 | 218 | 185 | 146 |
| 11 | 394 | 327 | 251 | 893 | 360 | 307 | 242 |
| 12 | 651 | 541 | 415 | 1475 | 595 | 508 | 400 |
| 13 | 1074 | 893 | 686 | 2433 | 982 | 838 | 660 |
| 14 | 1773 | 1475 | 1133 | 4013 | 1621 | 1384 | 1090 |
| 15 | 2925 | 2433 | 1870 | 6619 | 2675 | 2283 | 1799 |
| 16 | 4824 | 4013 | 3084 | 10914 | 4412 | 3766 | 2968 |
| 17 | 7956 | 6619 | 5087 | 17997 | 7276 | 6211 | 4895 |
| 18 | 13119 | 10914 | 8389 | 29674 | 11998 | 10243 | 8073 |

### Observations

- $$a^{(4)}(n)=a^{(2)}(n+2)$$ for every $$n=0,\dots,16$$ in the table (and for $$n$$ up to 29 in an earlier run); verified, not proved.
- Each column grows by a factor close to $$\sqrt e\approx1.6487$$ per step in $$n$$.

### Code

Mathematica (single line, not run in Mathematica from this session; the Python below was run):

```
esc[c_]:=Module[{y=1,k=0},While[y<=E,y=c^y;k++];k];bases[n_]:=With[{d=Exp[-n]},{Exp[1/E]+d,Exp[1/E+d],Exp[1/E+d]+d,(E+d)^(1/E),(E+d)^(1/E)+d,(E+d)^(1/E+d),(E+d)^(1/E+d)+d}];Table[esc[N[#,80]]&/@bases[n],{n,0,18}]
```

Python:

```python
from mpmath import mp, mpf, e, exp, power
mp.dps = 80
a = exp(1/e)
def bases(n):
    d = exp(-n)
    return [a+d, exp(1/e+d), exp(1/e+d)+d, power(e+d,1/e), power(e+d,1/e)+d, power(e+d,1/e+d), power(e+d,1/e+d)+d]
def esc(c):
    y, k = mpf(1), 0
    while y <= e:
        y = power(c, y); k += 1
    return k
for n in range(19):
    print(n, *[esc(c) for c in bases(n)])
```
