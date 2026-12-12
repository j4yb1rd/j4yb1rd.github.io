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

- $$a^{(4)}(n)=a^{(2)}(n+2)$$ for every $$n=0,\dots,38$$ checked; see the search section below.
- Each column grows by a factor close to $$\sqrt e\approx1.6487$$ per step in $$n$$.

### Search for the offset relation between $$c_2$$ and $$c_4$$

Empirically, $$a^{(4)}(n)=a^{(2)}(n+2)$$. It holds for every $$n=0,\dots,38$$. There are no exceptions, and the search stopped at $$n=38$$, where $$a^{(4)}(38)=a^{(2)}(40)=653698167$$. Other matching pairs: $$a^{(4)}(36)=a^{(2)}(38)=240482112$$ and $$a^{(4)}(37)=a^{(2)}(39)=396487978$$. Checking $$n=39$$ would take about $$10^9$$ iterations per side, so the search was not pushed further. No proof is claimed.

The check for $$n\ge19$$ was run in C with 128-bit floating point (about 34 digits), using $$\log c_2(n)=1/e+e^{-n}$$ and $$\log c_4(n)=\tfrac1e+\tfrac1e\log(1+e^{-n-1})$$. For $$n\le18$$ it was run in mpmath at 80 digits, as in the table above. The C code reproduces the table values it was tested on ($$a^{(4)}(12)=a^{(2)}(14)=1475$$).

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

C (for $$n\ge19$$, compile with `gcc -O3 esc.c -o esc -lquadmath -lm`; run as `./esc 2 m` or `./esc 4 n`):

```c
#include <quadmath.h>
#include <stdio.h>
#include <stdlib.h>
int main(int argc,char**argv){
  int kind=atoi(argv[1]), n=atoi(argv[2]);
  __float128 E=expq(1.0Q), inv=1.0Q/E, L;
  if(kind==2) L=inv+expq(-(__float128)n);
  else L=inv+inv*log1pq(expq(-(__float128)(n+1)));
  __float128 y=1.0Q; long long k=0;
  while(y<=E){ y=expq(L*y); k++; }
  printf("%d %d %lld\n",kind,n,k); return 0; }
```
