# Constants, section 5 (continued): 5b f(g(0)) and 5c shared values

Continuation of `constants-section-5` (which holds the introduction and 5a). Definitions and conventions are those of 5a.

## 5b. Compositions $$f(g(0))$$ of the 24 elementary trigonometric and hyperbolic functions

**Definition.** The same 24 functions as in Section 5a. For every ordered pair $$(f,g)$$, including $$f=g$$, write `f∘g` for the number $$f(g(0))$$: $$576$$ compositions, the 192 with $$g\in U$$ (undefined at $$0$$) are described in 5b.6 instead of being tabulated. The 24 base values are the single functions at $$0$$, $$f(0)$$. Conventions as in Section 5a: radians, principal branches, mpmath 1.3.0, with $$\operatorname{arccot}(0)=\pi/2$$ (mpmath's convention at $$0$$); the other conventions are not exercised, because only the points $$0,1,\pi/2,i\pi/2$$ occur as inner values.

**Statement.** Only four distinct values occur as inner values $$g(0)$$: $$0$$ (for 8 functions), $$1$$ (4), $$\pi/2$$ (2) and $$i\pi/2$$ (2); the other 8 functions are undefined at $$0$$. So every composition is one of $$24\times4=96$$ numbers $$f(a)$$ with $$a\in\{0,1,\pi/2,i\pi/2\}$$, and the whole of 5b reduces to these 96 numbers, grouped by value in 5b.4. Of the 576 compositions: 164 have a closed form, 80 are other real numbers, 60 are non-real, and 272 are undefined (192 because the inner function is undefined at $$0$$, 80 because the outer function is a pole or infinite at the inner value). The 96 values contain 31 distinct real numbers (5 with closed forms in $$0,1,\pi/2,\pi/4,\ln(1+\sqrt2)$$) and 22 distinct non-real numbers.

### 5b.1 What was done

1. Computed the 24 base values $$g(0)$$ with mpmath at 140 and at 180 digits; 8 of them (`cot`, `csc`, `asec`, `acsc`, `coth`, `csch`, `asech`, `acsch`) are undefined at $$0$$ (poles, or $$\infty$$).
2. Noted that the 16 defined inner values take only the four values $$0,1,\pi/2,i\pi/2$$, then computed the 96 numbers $$f(a)$$ and, as a check, all 576 values $$f(g(0))$$ directly; all agree and equal the corresponding $$f(a)$$.
3. Compared the 140- and 180-digit runs: the largest disagreement is $$3.5\times10^{-141}$$. Values below $$10^{-110}$$ in absolute value were set to $$0$$ (for example $$\cosh(i\pi/2)=\cos(\pi/2)=0$$ and $$\operatorname{coth}(i\pi/2)=0$$ come out as noise of that size).
4. Reclassified as poles the values where an exact pole is hit but the floating value is huge and precision dependent: $$\tan(\pi/2)$$, $$\sec(\pi/2)$$, $$\tanh(i\pi/2)$$, $$\operatorname{sech}(i\pi/2)$$, flagged by the disagreement between the two precisions.
5. Reclassified $$\operatorname{arctanh}(1)$$ and $$\operatorname{arcoth}(1)$$ (mpmath returns $$+\infty$$) as divergent.
6. Grouped equal values at 60 digits (real) and by (real part, modulus of imaginary part) at 50 digits (non-real), giving the coincidence classes in 5b.5.
7. Kept the first 25 significant digits (truncated), consistent with the rest of this doc.

No OEIS A-numbers are assigned here, and no OEIS lookup of these constants was done.

### 5b.2 Outcome of the 576 compositions

| Outcome | Count |
|---------|-------|
| Closed form (real) | 164 |
| Other real | 80 |
| Non-real | 60 |
| Undefined, inner function undefined at 0 | 192 |
| Undefined, outer function pole or infinite at the inner value | 80 |
| Total | 576 |

Of the 80 outer undefined ones, 72 are poles or undefined values, including the divergent $$\operatorname{arsech}(0)$$ and $$\operatorname{arcsch}(0)$$ (8 outer functions with a pole or undefined at $$0$$, times the 8 inner functions with $$g(0)=0$$ gives 64; plus $$\tan,\sec$$ at $$\pi/2$$ times 2 inner functions gives 4; plus $$\tanh,\operatorname{sech}$$ at $$i\pi/2$$ times 2 gives 4) and 8 are divergent ($$\operatorname{arctanh}$$ and $$\operatorname{arcoth}$$ at the inner value $$1$$, which occurs for 4 inner functions).

### 5b.3 The inner values $$g(0)$$

Sixteen of the 24 functions are defined at $$0$$, and they take only four values. Write S0, S1, S(π/2), S(iπ/2) for the sets of inner functions with $$g(0)=0,1,\pi/2,i\pi/2$$, and $$U$$ for those undefined at $$0$$:

- S0 $$=\{$$`sin`, `tan`, `asin`, `atan`, `sinh`, `tanh`, `asinh`, `atanh`$$\}$$ (8 functions);
- S1 $$=\{$$`cos`, `sec`, `cosh`, `sech`$$\}$$ (4);
- S(π/2) $$=\{$$`acos`, `acot`$$\}$$ (2);
- S(iπ/2) $$=\{$$`acosh`, `acoth`$$\}$$ (2);
- $$U=\{$$`cot`, `csc`, `coth`, `csch` (poles at $$0$$), `asec`, `acsc` (not defined at $$0$$), `asech`, `acsch` (infinite at $$0$$)$$\}$$ (8).

### 5b.4 The values, one row per distinct value

Every composition $$f(g(0))$$ with $$g\notin U$$ equals a number $$f(a)$$ with $$a=g(0)\in\{0,1,\pi/2,i\pi/2\}$$, so the 576 compositions reduce to 96 pairs $$(f,a)$$; the tables below group those pairs by value. Each pair `f(a)` stands for the compositions $$f\circ g$$ for all $$g$$ in the set belonging to $$a$$ (S0, S1, S(π/2), S(iπ/2) in 5b.3), and the last column gives how many compositions that is in total. The pairs with $$a=0$$ are the 24 base values $$f(0)$$; 14 of them are real (in the real table), 2 are non-real ($$\operatorname{arcosh}0$$ and $$\operatorname{arcoth}0$$, in the non-real table) and 8 are undefined (5b.6).

**Real values (31 distinct).** Sorted ascending. Values are the first 25 significant digits (truncated).

| # | Value | Closed form | Pairs $$(f,a)$$ | Compositions |
|---|-------|-------------|---------------|--------------|
| 1 | 0 | 0 | `sin(0)`, `tan(0)`, `asin(0)`, `atan(0)`, `sinh(0)`, `tanh(0)`, `asinh(0)`, `atanh(0)`, `acos(1)`, `asec(1)`, `acosh(1)`, `asech(1)`, `cos(π/2)`, `cot(π/2)`, `cosh(iπ/2)`, `coth(iπ/2)` | 88 |
| 2 | 0.3985368153383866804336225 |  | `sech(π/2)`, `sec(iπ/2)` | 4 |
| 3 | 0.4345372080946957943768913 |  | `csch(π/2)` | 2 |
| 4 | 0.5403023058681397174009366 |  | `cos(1)` | 4 |
| 5 | 0.5669115049410094050828977 |  | `acot(π/2)` | 2 |
| 6 | 0.5999714795178569757923136 |  | `acsch(π/2)` | 2 |
| 7 | 0.6420926159343307030064199 |  | `cot(1)` | 4 |
| 8 | 0.6480542736638853995749773 |  | `sech(1)` | 4 |
| 9 | 0.6901070913745399520043779 |  | `acsc(π/2)` | 2 |
| 10 | 0.7524692671419271591620434 |  | `acoth(π/2)` | 2 |
| 11 | 0.7615941559557648881194582 |  | `tanh(1)` | 4 |
| 12 | 0.7853981633974483096156608 |  | `atan(1)`, `acot(1)` | 8 |
| 13 | 0.8414709848078965066525023 |  | `sin(1)` | 4 |
| 14 | 0.8509181282393215451338427 |  | `csch(1)` | 4 |
| 15 | 0.8806892354203566672269437 |  | `asec(π/2)` | 2 |
| 16 | 0.8813735870195430252326093 |  | `asinh(1)`, `acsch(1)` | 8 |
| 17 | 0.9171523356672743463730929 |  | `tanh(π/2)` | 2 |
| 18 | 1 | 1 | `cos(0)`, `sec(0)`, `cosh(0)`, `sech(0)`, `sin(π/2)`, `csc(π/2)` | 36 |
| 19 | 1.003884821853887214148423 |  | `atan(π/2)` | 2 |
| 20 | 1.023227478547550579317495 |  | `acosh(π/2)` | 2 |
| 21 | 1.090331410727368230030012 |  | `coth(π/2)` | 2 |
| 22 | 1.175201193643801456882381 |  | `sinh(1)` | 4 |
| 23 | 1.188395105778121216261599 |  | `csc(1)` | 4 |
| 24 | 1.233403117511217057073108 |  | `asinh(π/2)` | 2 |
| 25 | 1.313035285499331303636161 |  | `coth(1)` | 4 |
| 26 | 1.543080634815243778477905 |  | `cosh(1)` | 4 |
| 27 | 1.557407724654902230506974 |  | `tan(1)` | 4 |
| 28 | 1.570796326794896619231321 |  | `acos(0)`, `acot(0)`, `asin(1)`, `acsc(1)` | 24 |
| 29 | 1.850815717680925617911753 |  | `sec(1)` | 4 |
| 30 | 2.301298902307294873463040 |  | `sinh(π/2)` | 2 |
| 31 | 2.509178478658056782009995 |  | `cosh(π/2)`, `cos(iπ/2)` | 4 |

**Non-real values (22 distinct).** Sorted by (real part, imaginary part). The imaginary part is shown as $$\pm$$ because the sign is the branch convention; where the pairs in one row have opposite signs the sign of each pair is given in brackets.

| # | Real part | Imaginary part | Absolute value | Closed form | Pairs $$(f,a)$$ | Compositions |
|---|-----------|----------------|----------------|-------------|---------------|--------------|
| 1 | 0 | ±0.4345372080946957943768913 | 0.4345372080946957943768913 |  | `csc(iπ/2)` | 2 |
| 2 | 0 | ±0.5669115049410094050828977 | 0.5669115049410094050828977 |  | `acoth(iπ/2)` | 2 |
| 3 | 0 | ±0.5999714795178569757923136 | 0.5999714795178569757923136 |  | `acsc(iπ/2)` | 2 |
| 4 | 0 | ±0.6901070913745399520043779 | 0.6901070913745399520043779 |  | `acsch(iπ/2)` | 2 |
| 5 | 0 | ±0.7524692671419271591620434 | 0.7524692671419271591620434 |  | `acot(iπ/2)` | 2 |
| 6 | 0 | ±0.8806892354203566672269437 | 0.8806892354203566672269437 |  | `asech(π/2)` | 2 |
| 7 | 0 | ±0.9171523356672743463730929 | 0.9171523356672743463730929 |  | `tan(iπ/2)` | 2 |
| 8 | 0 | ±1 | 1 | ±i | `sinh(iπ/2)` (+), `csch(iπ/2)` (−) | 4 |
| 9 | 0 | ±1.003884821853887214148423 | 1.003884821853887214148423 |  | `atanh(iπ/2)` | 2 |
| 10 | 0 | ±1.023227478547550579317495 | 1.023227478547550579317495 |  | `acos(π/2)` | 2 |
| 11 | 0 | ±1.090331410727368230030012 | 1.090331410727368230030012 |  | `cot(iπ/2)` | 2 |
| 12 | 0 | ±1.233403117511217057073108 | 1.233403117511217057073108 |  | `asin(iπ/2)` | 2 |
| 13 | 0 | ±1.570796326794896619231321 | 1.570796326794896619231321 |  | `acosh(0)`, `acoth(0)` | 16 |
| 14 | 0 | ±2.301298902307294873463040 | 2.301298902307294873463040 |  | `sin(iπ/2)` | 2 |
| 15 | 0.5999714795178569757923136 | ±1.570796326794896619231321 | 1.681477587274711767018781 |  | `asech(iπ/2)` | 2 |
| 16 | 0.7524692671419271591620434 | ±1.570796326794896619231321 | 1.741726470564608659318961 |  | `atanh(π/2)` | 2 |
| 17 | 1.023227478547550579317495 | ±1.570796326794896619231321 | 1.874672124166548153058698 |  | `asinh(iπ/2)` | 2 |
| 18 | 1.233403117511217057073108 | ±1.570796326794896619231321 | 1.997169084118500159816964 |  | `acosh(iπ/2)` | 2 |
| 19 | 1.570796326794896619231321 | ±0.5999714795178569757923136 | 1.681477587274711767018781 |  | `asec(iπ/2)` | 2 |
| 20 | 1.570796326794896619231321 | ±0.7524692671419271591620434 | 1.741726470564608659318961 |  | `atan(iπ/2)` | 2 |
| 21 | 1.570796326794896619231321 | ±1.023227478547550579317495 | 1.874672124166548153058698 |  | `asin(π/2)` | 2 |
| 22 | 1.570796326794896619231321 | ±1.233403117511217057073108 | 1.997169084118500159816964 |  | `acos(iπ/2)` | 2 |

### 5b.5 Structure found

**Few inputs, many coincidences.** The 576 compositions are the 96 values $$f(a)$$, repeated according to how many inner functions $$g$$ have $$g(0)=a$$: $$8$$ times for $$a=0$$, $$4$$ for $$a=1$$, $$2$$ for $$a=\pi/2$$ and $$2$$ for $$a=i\pi/2$$. For example the value $$0$$ occurs as $$\sin(0)$$, $$\tan(0)$$, and so on, and also as $$\arccos(1)$$, $$\cos(\pi/2)$$ and $$\cosh(i\pi/2)$$.

**Coincidence classes.** Values that agree across different $$(f,a)$$:

| Value | Pairs $$(f,a)$$ | Compositions | Which |
|-------|---------------|--------------|-------|
| 0 | 16 | 88 | `sin(0)`, `tan(0)`, `asin(0)`, `atan(0)`, `sinh(0)`, `tanh(0)`, `asinh(0)`, `atanh(0)`, `acos(1)`, `asec(1)`, `acosh(1)`, `asech(1)`, `cos(π/2)`, `cot(π/2)`, `cosh(iπ/2)`, `coth(iπ/2)` |
| 1 | 6 | 36 | `cos(0)`, `sec(0)`, `cosh(0)`, `sech(0)`, `sin(π/2)`, `csc(π/2)` |
| π/2 | 4 | 24 | `acos(0)`, `acot(0)`, `asin(1)`, `acsc(1)` |
| π/4 | 2 | 8 | `atan(1)`, `acot(1)` |
| ln(1+√2) | 2 | 8 | `asinh(1)`, `acsch(1)` |
| sech(π/2) | 2 | 4 | `sech(π/2)`, `sec(iπ/2)` |
| cosh(π/2) | 2 | 4 | `cosh(π/2)`, `cos(iπ/2)` |
| iπ/2 | 2 | 16 | `acosh(0)`, `acoth(0)` |
| −i  vs  i  (equal modulus 1) | 2 | 4 | `sinh(iπ/2)`, `csch(iπ/2)` |

The coincidences come from $$\arccos 1=\operatorname{arcosh}1=\operatorname{arsech}1=\operatorname{arcsec}1=0$$, $$\arcsin 1=\operatorname{arccsc}1=\pi/2$$, $$\arctan 1=\operatorname{arccot}1=\pi/4$$, $$\operatorname{arsinh}1=\operatorname{arcsch}1=\ln(1+\sqrt2)$$, the evenness of $$\cosh,\operatorname{sech}$$ and the rotation identities $$\cos(iy)=\cosh y$$, $$\sec(iy)=\operatorname{sech}y$$, $$\sinh(iy)=i\sin y$$, $$\operatorname{csch}(iy)=-i\csc y$$, $$\cosh(iy)=\cos y$$, $$\operatorname{coth}(iy)=-i\cot y$$ at $$y=\pi/2$$.

**Non-real values come from $$a=\pi/2$$ (4 of them), $$a=i\pi/2$$ (18) and, at $$a=0$$, only $$\operatorname{arcosh}(0)=\operatorname{arcoth}(0)=i\pi/2$$.** At $$a=1$$ every defined value is real. The only non-real values with a closed form are $$\sinh(i\pi/2)=i$$ and $$\operatorname{csch}(i\pi/2)=-i$$ (and $$i\pi/2$$ itself, as above).

**Everything else is new.** The 26 real values without a closed form are $$f(1)$$, $$f(\pi/2)$$ and $$f(i\pi/2)$$ for the functions that do not collapse, for example $$\sin 1=0.84147098480789650665\ldots$$, $$\cos 1=0.54030230586813971740\ldots$$ and $$\cosh(\pi/2)=2.5091784786580567820\ldots$$. The $$f(0)$$ values are all closed forms ($$0$$, $$1$$, $$\pi/2$$) or non-real ($$\operatorname{arcosh}0=\operatorname{arcoth}0=i\pi/2$$). No polynomial-relation search was run on the 26 values in this pass.

### 5b.6 Undefined compositions (272)

- **Inner function undefined at 0 (192).** $$g\in\{\cot,\csc,\operatorname{coth},\operatorname{csch}\}$$ have a pole at $$0$$; $$\operatorname{arcsec}$$ and $$\operatorname{arccsc}$$ are not defined at $$0$$; $$\operatorname{arsech}(0)$$ and $$\operatorname{arcsch}(0)$$ are infinite. Each gives 24 compositions: $$8\times24=192$$.
- **Outer pole at the inner value (72).** $$f\in\{\cot,\csc,\operatorname{coth},\operatorname{csch},\operatorname{arcsec},\operatorname{arccsc},\operatorname{arsech},\operatorname{arcsch}\}$$ at inner value $$0$$ (64, including $$\operatorname{arsech}(0)$$ and $$\operatorname{arcsch}(0)$$ which diverge rather than have poles); $$\tan,\sec$$ at $$\pi/2$$ (4); $$\tanh,\operatorname{sech}$$ at $$i\pi/2$$ (4).
- **Outer divergent (8).** $$\operatorname{arctanh}(1)$$ and $$\operatorname{arcoth}(1)$$, for the four inner functions with $$g(0)=1$$.

### 5b.7 Reproduction

```python
import mpmath as mp
mp.mp.dps = 140
F = dict(sin=mp.sin, cos=mp.cos, tan=mp.tan, cot=mp.cot, sec=mp.sec, csc=mp.csc,
         asin=mp.asin, acos=mp.acos, atan=mp.atan, acot=mp.acot, asec=mp.asec, acsc=mp.acsc,
         sinh=mp.sinh, cosh=mp.cosh, tanh=mp.tanh, coth=mp.coth, sech=mp.sech, csch=mp.csch,
         asinh=mp.asinh, acosh=mp.acosh, atanh=mp.atanh, acoth=mp.acoth, asech=mp.asech, acsch=mp.acsch)
inner = {}
for g in F:
    try: inner[g] = F[g](mp.mpf(0))
    except ZeroDivisionError: inner[g] = None        # undefined at 0
for g in F:
    if inner[g] is None: continue
    for f in F:
        try: v = F[f](inner[g])
        except ZeroDivisionError: continue            # pole
        # then: snap |part| < 1e-110 to 0, compare with a 180-digit run to catch
        # tan(pi/2), sec(pi/2), tanh(i pi/2), sech(i pi/2), and treat inf as divergent
```

**Status.** Numerical (first 25 digits kept; 140- and 180-digit runs agree to $$10^{-140}$$); the closed forms are exact; coincidences were checked to 60 digits.

**Date.** 2026-10-23.

---

## 5c. Real values that occur in both 5a and 5b

**Definition.** A real value is *shared* if it is the value of some composition $$f(g(1))$$ in 5a and also of some composition $$f(g(0))$$ in 5b. Only real values are compared; non-real and undefined compositions are left out.

**Statement.** 5a has 221 distinct real values and 5b has 31. Exactly 17 of them are shared; the other 14 real values of 5b do not occur in 5a (they are the values $$f(1)$$ that do not collapse onto $$0$$, $$1$$ or $$\pi/2$$: $$\sin1$$, $$\cos1$$, $$\tan1$$, $$\cot1$$, $$\sec1$$, $$\csc1$$, $$\sinh1$$, $$\cosh1$$, $$\tanh1$$, $$\coth1$$, $$\operatorname{sech}1$$, $$\operatorname{csch}1$$, $$\pi/4$$ and $$\ln(1+\sqrt2)$$). Three of the shared values are closed forms, $$0$$, $$1$$ and $$\pi/2$$; the other 14 are the values $$f(\pi/2)$$ for the functions $$f$$ whose value at $$\pi/2$$ is real and not $$0$$ or $$1$$.

### 5c.1 What was done

1. Took the 221 distinct real values of 5a and the 31 distinct real values of 5b.
2. Compared them pairwise at 45 significant digits (relative tolerance $$10^{-44}$$), using values recomputed at 100 digits.
3. Found 17 equal pairs. For each, collected the 5a compositions $$f\circ g$$ (from the 5a catalog) and the 5b pairs $$(f,a)$$ with $$a=g(0)$$, together with the number of 5b compositions each pair stands for (the sizes of the sets S0, S1, S(π/2), S(iπ/2) in 5b.3: 8, 4, 2, 2).
4. Checked the cause of each coincidence (below).

### 5c.2 Why the values coincide

- **$$f(\pi/2)$$ appears in both.** In 5a, $$g(1)=\pi/2$$ for $$g=\arcsin$$ and $$\operatorname{arccsc}$$, so $$f\circ\operatorname{asin}$$ and $$f\circ\operatorname{acsc}$$ equal $$f(\pi/2)$$. In 5b, $$g(0)=\pi/2$$ for $$g=\arccos$$ and $$\operatorname{arccot}$$, so $$f\circ\operatorname{acos}$$ and $$f\circ\operatorname{acot}$$ equal the same number. Every shared value other than $$0$$ and $$1$$ arises this way.
- **The closed forms $$0$$ and $$1$$.** Both are attained by many compositions in both sections, through $$\arccos 1=0$$, $$\sin(\pi/2)=1$$ and similar identities (see 5a.6 and 5b.5).
- **Two values appear in 5b under two pairs.** $$\sec(i\pi/2)=\operatorname{sech}(\pi/2)$$ and $$\cos(i\pi/2)=\cosh(\pi/2)$$, by $$\sec(iy)=\operatorname{sech}y$$ and $$\cos(iy)=\cosh y$$.

### 5c.3 Table of shared real values

The 5a column lists the compositions $$f(g(1))$$; a class with more than 8 members is listed in 5a.6. The 5b column lists the pairs $$(f,a)$$ of 5b.4; each pair stands for the compositions $$f\circ g$$ with $$g(0)=a$$, and the total is given in brackets.

| # | Value | Closed form | 5a compositions $$f(g(1))$$ | 5b pairs $$(f,a)$$ for $$f(g(0))$$ |
|---|-------|-------------|---------------------------|--------------------------------|
| 1 | 0 | 0 | 36 compositions (listed in 5a.6) | `acos(1)`, `acosh(1)`, `asec(1)`, `asech(1)`, `asin(0)`, `asinh(0)`, `atan(0)`, `atanh(0)`, `cos(π/2)`, `cosh(iπ/2)`, `cot(π/2)`, `coth(iπ/2)`, `sin(0)`, `sinh(0)`, `tan(0)`, `tanh(0)` (88 compositions) |
| 2 | 0.3985368153383866804336225 |  | `sech∘acsc`, `sech∘asin` | `sec(iπ/2)`, `sech(π/2)` (4 compositions) |
| 3 | 0.4345372080946957943768913 |  | `csch∘acsc`, `csch∘asin` | `csch(π/2)` (2 compositions) |
| 4 | 0.5669115049410094050828977 |  | `acot∘acsc`, `acot∘asin` | `acot(π/2)` (2 compositions) |
| 5 | 0.5999714795178569757923136 |  | `acsch∘acsc`, `acsch∘asin` | `acsch(π/2)` (2 compositions) |
| 6 | 0.6901070913745399520043779 |  | `acsc∘acsc`, `acsc∘asin` | `acsc(π/2)` (2 compositions) |
| 7 | 0.7524692671419271591620434 |  | `acoth∘acsc`, `acoth∘asin` | `acoth(π/2)` (2 compositions) |
| 8 | 0.8806892354203566672269437 |  | `asec∘acsc`, `asec∘asin` | `asec(π/2)` (2 compositions) |
| 9 | 0.9171523356672743463730929 |  | `tanh∘acsc`, `tanh∘asin` | `tanh(π/2)` (2 compositions) |
| 10 | 1 | 1 | 40 compositions (listed in 5a.6) | `cos(0)`, `cosh(0)`, `csc(π/2)`, `sec(0)`, `sech(0)`, `sin(π/2)` (36 compositions) |
| 11 | 1.003884821853887214148423 |  | `atan∘acsc`, `atan∘asin` | `atan(π/2)` (2 compositions) |
| 12 | 1.023227478547550579317495 |  | `acosh∘acsc`, `acosh∘asin` | `acosh(π/2)` (2 compositions) |
| 13 | 1.090331410727368230030012 |  | `coth∘acsc`, `coth∘asin` | `coth(π/2)` (2 compositions) |
| 14 | 1.233403117511217057073108 |  | `asinh∘acsc`, `asinh∘asin` | `asinh(π/2)` (2 compositions) |
| 15 | 1.570796326794896619231321 |  | `acos∘acos`, `acos∘acosh`, `acos∘asec`, `acos∘asech`, `acot∘acos`, `acot∘acosh`, `acot∘asec`, `acot∘asech` | `acos(0)`, `acot(0)`, `acsc(1)`, `asin(1)` (24 compositions) |
| 16 | 2.301298902307294873463040 |  | `sinh∘acsc`, `sinh∘asin` | `sinh(π/2)` (2 compositions) |
| 17 | 2.509178478658056782009995 |  | `cosh∘acsc`, `cosh∘asin` | `cos(iπ/2)`, `cosh(π/2)` (4 compositions) |

### 5c.4 Reproduction

```python
import mpmath as mp
mp.mp.dps = 100
# vals9a: set of the 221 distinct real values f(g(1)); vals9b: the 31 distinct real values f(g(0)).
# (compute them as in 5a.9 and 5b.7, keeping only real, finite results)
shared = [x for x in vals9b if any(abs(x - y) < mp.mpf(10)**-44 * max(1, abs(y)) for y in vals9a)]
print(len(shared))   # 17
```

**Status.** Numerical comparison at 45 digits; the three closed forms are exact. Every coincidence found is explained by the identities above, so none is accidental.

**Date.** 2026-10-24.
