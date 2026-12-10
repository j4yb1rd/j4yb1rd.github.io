# Constants, section 5: compositions f(g(1)) and f(g(0)) of the 24 functions

Section 5b and 5c are in `constants-section-5-part-2`. Section 6 (repeated application) is in `constants-section-6` (6.1 to 6.7) and `compositions-and-iterations-table-1` to `-table-5` (6.8); see the index `compositions-and-iterations`.

Companion to `constants/index`, where the summary rows for entries 5a, 5b, 5c and 6 stay. Section 5a lists the values $$f(g(1))$$ of all 576 two-function compositions, and Section 5b the values $$f(g(0))$$ (with the 24 base values $$f(0)$$); Section 6 lists the limits of the infinite nests $$f(f(f(\cdots)))$$ and $$f(g(f(g(\cdots))))$$ and the real solutions of $$x=f(g(x))$$. Section numbers match the numbering in `constants/index`. Section 5c compares the real values of 5a and 5b. All decimal numbers are truncated to their first 25 significant digits to save space; the originals were computed at 110 to 140 digits and can be recomputed with the code in 5a.9, 5b.7 and 6.7.

## 5a. Compositions $$f(g(1))$$ of the 24 elementary trigonometric and hyperbolic functions

**Definition.** Take the 24 functions

- trigonometric: `sin`, `cos`, `tan`, `cot`, `sec`, `csc`;
- inverse trigonometric: `asin`, `acos`, `atan`, `acot`, `asec`, `acsc`;
- hyperbolic: `sinh`, `cosh`, `tanh`, `coth`, `sech`, `csch`;
- inverse hyperbolic: `asinh`, `acosh`, `atanh`, `acoth`, `asech`, `acsch`.

For every ordered pair $$(f,g)$$, including $$f=g$$, write `f∘g` for the number $$f(g(1))$$. That gives $$24\times24=576$$ compositions. Conventions: radians, principal branches, real inner value $$g(1)$$. The reading of "two compositions" is a composition of two functions evaluated at the point 1.

**Statement.** Of the 576 compositions, 412 are real and finite, 80 are non-real (principal value), 36 sit exactly on a pole, and 48 are undefined because the inner function diverges at 1. The 412 real compositions take exactly 221 distinct values. Eleven of these values reduce to named constants ($$0,1,\sqrt2,\pi$$ and the Gudermannian function); for the other 210 no such reduction was found, and none satisfies a polynomial relation of degree at most 4 with coefficients at most 60 (checked numerically).

### 5a.1 What was done

1. Read this doc (entries 1 to 4) to place the new entry; no overlap with earlier entries.
2. Fixed the conventions above and the list of 24 functions, then computed all 576 values $$f(g(1))$$ with mpmath 1.3.0 at 80 and at 120 digits of working precision, catching exceptions as poles.
3. Compared the two precisions. Four values disagreed: `tan∘asin`, `sec∘asin`, `tan∘acsc`, `sec∘acsc`. These are $$\tan(\pi/2)$$ and $$\sec(\pi/2)$$, where mpmath returns a huge precision-dependent number because $$\pi/2$$ is rounded. Reclassified as poles.
4. Found that mpmath returns $$+\infty$$ for `atanh(1)` and `acoth(1)` and then evaluates $$f(+\infty)$$ anyway. All 48 compositions with inner function `atanh` or `acoth` were reclassified as undefined.
5. Found four values of size about $$5\times10^{-81}$$ (`cos∘asin`, `cot∘asin`, `cos∘acsc`, `cot∘acsc`). These are rounding noise on an exact 0, so every value below $$10^{-60}$$ in absolute value was set to 0.
6. Separated non-real results (imaginary part above $$10^{-75}$$): 80 compositions, 36 distinct values. Real and imaginary parts are recorded; the sign of the imaginary part depends on the branch-cut convention, so it is shown as $$\pm$$.
7. Cross-checked every one of the 412 real compositions symbolically with sympy 1.14.0 (automatic evaluation plus `simplify`): the symbolic form evaluated at 60 digits agrees with the mpmath value to $$10^{-50}$$ in 412 of 412 cases.
8. Grouped equal values at 50 digits: 221 distinct values. Smallest gap between two distinct values: $$1.2\times10^{-6}$$.
9. Ran an integer-relation test (`mp.findpoly`, degree at most 4, coefficients at most 60, tolerance $$10^{-40}$$) on the 210 values outside the eleven named ones. No relation found.
10. Recognized the six-fold coincidence classes as the Gudermannian function $$\mathrm{gd}(x)=2\arctan\tanh(x/2)$$ and its inverse $$\mathrm{gd}^{-1}(y)=\operatorname{arsinh}\tan y$$, and confirmed each class value against these formulas at 50 digits.
11. Counted reciprocal symmetry: for 99 of the 221 distinct values, the reciprocal is also in the set.
12. Wrote the catalog (5a.5), the large classes (5a.6), the non-real values (5a.7), and the undefined cases (5a.8) below.
13. Recomputed every value at 110-digit accuracy: ran all compositions at 140 and at 180 digits of working precision (mpmath); the two runs agree to within $$10^{-137}$$, and their printed digits are identical. Re-ran the sympy cross-check on all 412 real compositions at 135 digits: all 412 agree with the mpmath values to $$10^{-120}$$. Classification (real, non-real, pole, diverges) is unchanged. Everywhere in 5a.3, 5a.5 and 5a.7 the numbers were printed as the first 105 significant digits of the 110-digit value, truncated rather than rounded; they have since been cut to the first 25 significant digits to save space (see the note at the top). Exact integers (0 and 1) are printed as such.

No OEIS A-numbers are assigned here. An OEIS lookup of these constants was not done in this pass.

### 5a.2 Outcome of the 576 compositions

| Outcome | Count |
|---------|-------|
| Real and finite | 412 |
| Non-real (principal value) | 80 |
| Exactly on a pole | 36 |
| Inner function diverges at 1 (`atanh`, `acoth`) | 48 |
| Total | 576 |

Distinct values: 221 real (including $$0$$ and $$1$$) and 36 non-real. Multiplicities of the real values: 144 values occur once, 66 occur twice, six occur 6 times, three occur 8 times, one occurs 36 times (the value $$0$$), one occurs 40 times (the value $$1$$).

### 5a.3 Inner values $$g(1)$$

| $$g$$ | $$g(1)$$ | Closed form |
|-----|--------|-------------|
| `sin` | 0.8414709848078965066525023 |  |
| `cos` | 0.5403023058681397174009366 |  |
| `tan` | 1.557407724654902230506974 |  |
| `cot` | 0.6420926159343307030064199 |  |
| `sec` | 1.850815717680925617911753 |  |
| `csc` | 1.188395105778121216261599 |  |
| `asin` | 1.570796326794896619231321 | $$\pi/2$$ |
| `acos` | 0 | $$0$$ |
| `atan` | 0.7853981633974483096156608 | $$\pi/4$$ |
| `acot` | 0.7853981633974483096156608 | $$\pi/4$$ |
| `asec` | 0 | $$0$$ |
| `acsc` | 1.570796326794896619231321 | $$\pi/2$$ |
| `sinh` | 1.175201193643801456882381 |  |
| `cosh` | 1.543080634815243778477905 |  |
| `tanh` | 0.7615941559557648881194582 |  |
| `coth` | 1.313035285499331303636161 |  |
| `sech` | 0.6480542736638853995749773 |  |
| `csch` | 0.8509181282393215451338427 |  |
| `asinh` | 0.8813735870195430252326093 | $$\ln(1+\sqrt2)$$ |
| `acosh` | 0 | $$0$$ |
| `atanh` | diverges | $$+\infty$$ |
| `acoth` | diverges | $$+\infty$$ |
| `asech` | 0 | $$0$$ |
| `acsch` | 0.8813735870195430252326093 | $$\ln(1+\sqrt2)$$ |

Ten of the 24 inner values have closed forms ($$0$$, $$\pi/4$$, $$\pi/2$$, $$\ln(1+\sqrt2)=\operatorname{arsinh}1$$). The 12 forward functions give transcendental inner values. `atanh` and `acoth` diverge at 1.

### 5a.4 Structure found

**Eleven values that reduce to named constants (closed forms in 5a.5).** Every value here is of course an explicit expression such as $$\sin(\cos1)$$; "closed form" is used only when it simplifies to one of these constants.

$$0\ (36\times),\quad 1\ (40\times),\quad \frac{\pi}{2}\ (8\times),\quad \frac{\sqrt2}{2}\ (8\times),\quad \sqrt2\ (8\times),\quad \frac{\pi}{2}-1\ (6\times),$$

and five Gudermannian values, each attained 6 times:

$$\mathrm{gd}(1)=0.86576948\ldots,\qquad \frac{\pi}{2}-\mathrm{gd}(1)=0.70502684\ldots,\qquad \mathrm{gd}^{-1}(1)=1.22619117\ldots,$$
$$\mathrm{gd}^{-1}\!\Big(\frac{\pi}{2}-1\Big)=0.60458244\ldots,\qquad \mathrm{gd}^{-1}\!\Big(\frac{\pi}{2}-\mathrm{gd}(1)\Big)=0.77193683\ldots$$

For example $$\mathrm{gd}(1)=\arctan\sinh1=\arcsin\tanh1=\arccos\operatorname{sech}1$$, and $$\mathrm{gd}^{-1}(1)=\operatorname{arsinh}\tan1=\operatorname{artanh}\sin1=\operatorname{arcosh}\sec1$$.

**Why values coincide.** Two mechanisms account for the pairs and sixes. First, several inverse functions take the same value at 1: `acos`, `asec`, `acosh`, `asech` all give 0; `asin`, `acsc` give $$\pi/2$$; `atan`, `acot` give $$\pi/4$$; `asinh`, `acsch` give $$\ln(1+\sqrt2)$$. Second, reciprocal identities such as $$\operatorname{arccot}x=\arctan(1/x)$$ pair `f∘g` with `f'∘g'` whenever $$g'(1)=1/g(1)$$. The six-fold classes are the Gudermannian identities.

**Everything else has no closed form found.** Besides the eleven values above, none of the other 210 values satisfies a polynomial relation of degree at most 4 with coefficients at most 60. Typical members: $$\sin(\cos1)=0.5143952585\ldots$$ and $$\cos(\sin1)=0.6663667453\ldots$$ (forward inner function), and $$f(\pi/2)$$, $$f(\pi/4)$$, $$f(\ln(1+\sqrt2))$$ for $$f$$ a forward or inverse function (for instance $$\sinh(\pi/2)=2.3012989023\ldots$$, $$\cosh(\pi/2)=2.5091784786\ldots$$).

### 5a.5 Catalog of the 221 distinct real values

Sorted ascending. Values are the first 25 significant digits (truncated). The composition `f∘g` means $$f(g(1))$$.

| # | Value | Closed form | Compositions |
|---|-------|-------------|--------------|
| 1 | -3.618281645816067216387878 |  | `sec∘sec` |
| 2 | -3.477349862819303387264361 |  | `tan∘sec` |
| 3 | -0.2875753201287712608438318 |  | `cot∘sec` |
| 4 | -0.2763742842286286442990124 |  | `cos∘sec` |
| 5 | 0 | 0 | 36 compositions, listed in 5a.6 |
| 6 | 0.01338820214867580072156071 |  | `cos∘tan` |
| 7 | 0.01338940218716655428699586 |  | `cot∘tan` |
| 8 | 0.02771214377020789271615154 |  | `cos∘cosh` |
| 9 | 0.02772279085234213855583742 |  | `cot∘cosh` |
| 10 | 0.2549162020825684264765639 |  | `cos∘coth` |
| 11 | 0.2636255606694188539068521 |  | `cot∘coth` |
| 12 | 0.3066488329579956198819178 |  | `sech∘sec` |
| 13 | 0.3221701121621589379788737 |  | `csch∘sec` |
| 14 | 0.3731493269728801378080147 |  | `cos∘csc` |
| 15 | 0.3853574264832713020117839 |  | `cos∘sinh` |
| 16 | 0.3985368153383866804336225 |  | `sech∘acsc`, `sech∘asin` |
| 17 | 0.4021996887884858626366047 |  | `cot∘csc` |
| 18 | 0.4034549823729661818431136 |  | `sech∘tan` |
| 19 | 0.4087719171055480543234119 |  | `sech∘cosh` |
| 20 | 0.4176105822070252140755791 |  | `cot∘sinh` |
| 21 | 0.4345372080946957943768913 |  | `csch∘acsc`, `csch∘asin` |
| 22 | 0.4409346499673490943757786 |  | `csch∘tan` |
| 23 | 0.4479021856801251477917432 |  | `csch∘cosh` |
| 24 | 0.4920344106948840543215728 |  | `acos∘acsch`, `acos∘asinh` |
| 25 | 0.4932167668855038532408660 |  | `tanh∘cos` |
| 26 | 0.4953672892186733313988768 |  | `acot∘sec`, `atan∘cos` |
| 27 | 0.5017004617415825879669262 |  | `sech∘coth` |
| 28 | 0.5131809593292611734042484 |  | `asech∘acsch`, `asech∘asinh` |
| 29 | 0.5143952585235491696126158 |  | `sin∘cos` |
| 30 | 0.5169658075432558084593866 |  | `acsch∘sec`, `asinh∘cos` |
| 31 | 0.5530656768945257139491087 |  | `acos∘csch`, `asec∘sinh` |
| 32 | 0.5576436335935673535784932 |  | `sech∘csc` |
| 33 | 0.5637691463531948357606952 |  | `sech∘sinh` |
| 34 | 0.5663227065480905623148966 |  | `tanh∘cot` |
| 35 | 0.5669115049410094050828977 |  | `acot∘acsc`, `acot∘asin` |
| 36 | 0.5669767943827974919735239 |  | `sinh∘cos` |
| 37 | 0.5703586589307978686014882 |  | `tanh∘sech` |
| 38 | 0.5707963267948966192313216 | $$\pi/2-1$$ | `acos∘sin`, `acot∘tan`, `acsc∘sec`, `asec∘csc`, `asin∘cos`, `atan∘cot` |
| 39 | 0.5750061825784118530558118 |  | `acot∘cosh`, `atan∘sech` |
| 40 | 0.5799727666675130096357018 |  | `csch∘coth` |
| 41 | 0.5836293809324179490147617 |  | `acosh∘sinh`, `asech∘csch` |
| 42 | 0.5988726109298608324855907 |  | `sin∘cot` |
| 43 | 0.5998406268185327864202480 |  | `tan∘cos` |
| 44 | 0.5999714795178569757923136 |  | `acsch∘acsc`, `acsch∘asin` |
| 45 | 0.6036362999283936727024281 |  | `sin∘sech` |
| 46 | 0.6045824459415915543554179 | $$\mathrm{gd}^{-1}(\pi/2-1)$$ | `acosh∘csc`, `acoth∘sec`, `acsch∘tan`, `asech∘sin`, `asinh∘cot`, `atanh∘cos` |
| 47 | 0.6095922067989477799011630 |  | `acsch∘cosh`, `asinh∘sech` |
| 48 | 0.6360918665423810258156291 |  | `cos∘acsch`, `cos∘asinh` |
| 49 | 0.6420149920119998161459792 |  | `tanh∘tanh` |
| 50 | 0.6508801680230075499380781 |  | `acot∘coth`, `atan∘tanh` |
| 51 | 0.6557942026326724356531211 |  | `tanh∘acot`, `tanh∘atan` |
| 52 | 0.6592930960567823450654032 |  | `cos∘csch` |
| 53 | 0.6657737500283538635905177 |  | `atan∘acot`, `atan∘atan` |
| 54 | 0.6663667453928805263378045 |  | `cos∘sin` |
| 55 | 0.6674572160283837718723857 |  | `acos∘acot`, `acos∘atan` |
| 56 | 0.6717946720750018458109218 |  | `csch∘csc` |
| 57 | 0.6825850856381147813595928 |  | `csch∘sinh` |
| 58 | 0.6865874069985795301672902 |  | `tanh∘sin` |
| 59 | 0.6871317417335282003151231 |  | `sinh∘cot` |
| 60 | 0.6900760708753189303534079 |  | `sin∘tanh` |
| 61 | 0.6901070913745399520043779 |  | `acsc∘acsc`, `acsc∘asin` |
| 62 | 0.6915488168551882264721950 |  | `tanh∘csch` |
| 63 | 0.6943774052939795529910198 |  | `sinh∘sech` |
| 64 | 0.6972247958331287101827845 |  | `acsc∘tan`, `asin∘cot` |
| 65 | 0.6995216443485196521414377 |  | `acot∘csc`, `atan∘sin` |
| 66 | 0.7023967071298748277842210 |  | `acsch∘coth`, `asinh∘tanh` |
| 67 | 0.7050268435552379949417198 | $$\pi/2-\mathrm{gd}(1)$$ | `acos∘tanh`, `acot∘sinh`, `acsc∘cosh`, `asec∘coth`, `asin∘sech`, `atan∘csch` |
| 68 | 0.7071067811865475244008443 | $$\sqrt2/2$$ | `cos∘acot`, `cos∘atan`, `sech∘acsch`, `sech∘asinh`, `sin∘acot`, `sin∘atan`, `tanh∘acsch`, `tanh∘asinh` |
| 69 | 0.7212254887267797948217153 |  | `asinh∘acot`, `asinh∘atan` |
| 70 | 0.7223297265834968613628756 |  | `sech∘csch` |
| 71 | 0.7224284372420832287036964 |  | `atan∘acsch`, `atan∘asinh` |
| 72 | 0.7233675245311800016931930 |  | `asech∘acot`, `asech∘atan` |
| 73 | 0.7237368419565787203093388 |  | `cos∘tanh` |
| 74 | 0.7270472698187972044551431 |  | `sech∘sin` |
| 75 | 0.7456241416655578888931510 |  | `sin∘sin` |
| 76 | 0.7478015508290538549573123 |  | `tan∘cot` |
| 77 | 0.7518860375694327041478908 |  | `sin∘csch` |
| 78 | 0.7524692671419271591620434 |  | `acoth∘acsc`, `acoth∘asin` |
| 79 | 0.7549397087141312673916684 |  | `sech∘acot`, `sech∘atan` |
| 80 | 0.7571387473625279664761271 |  | `tan∘sech` |
| 81 | 0.7617262217813367604515938 |  | `acoth∘tan`, `atanh∘cot` |
| 82 | 0.7647251540112070963553975 |  | `acsch∘csc`, `asinh∘sin` |
| 83 | 0.7666920829327976126117212 |  | `sech∘tanh` |
| 84 | 0.7716133340725973523109418 |  | `sin∘acsch`, `sin∘asinh` |
| 85 | 0.7719368329053047250706391 | $$\mathrm{gd}^{-1}(\pi/2-\mathrm{gd}(1))$$ | `acosh∘coth`, `acoth∘cosh`, `acsch∘sinh`, `asech∘tanh`, `asinh∘csch`, `atanh∘sech` |
| 86 | 0.7949577687638786816123046 |  | `asinh∘acsch`, `asinh∘asinh` |
| 87 | 0.7972598180071276845209150 |  | `cos∘sech` |
| 88 | 0.8008443018952257811965703 |  | `cos∘cot` |
| 89 | 0.8213957634311622067242779 |  | `sech∘sech` |
| 90 | 0.8241835912271278062132287 |  | `sech∘cot` |
| 91 | 0.8243660891460621524312579 |  | `cot∘acsch`, `cot∘asinh` |
| 92 | 0.8259324122591327278915824 |  | `tanh∘sinh` |
| 93 | 0.8300804647216817857596514 |  | `tanh∘csc` |
| 94 | 0.8373830985134536201082404 |  | `sinh∘tanh` |
| 95 | 0.8483678895528133905276252 |  | `acot∘acsch`, `acot∘asinh` |
| 96 | 0.8575532158463934157441062 |  | `cos∘cos` |
| 97 | 0.8650414132793197236597942 |  | `tanh∘coth` |
| 98 | 0.8657694832396586242896018 | $$\mathrm{gd}(1)$$ | `acos∘sech`, `acot∘csch`, `acsc∘coth`, `asec∘cosh`, `asin∘tanh`, `atan∘sinh` |
| 99 | 0.8686709614860096098969241 |  | `sinh∘acot`, `sinh∘atan` |
| 100 | 0.8699064437415155448584488 |  | `sech∘cos` |
| 101 | 0.8712746824463769670898839 |  | `acot∘sin`, `atan∘csc` |
| 102 | 0.8735715309617679090485371 |  | `acos∘cot`, `asec∘tan` |
| 103 | 0.8768524259182032090804243 |  | `cot∘csch` |
| 104 | 0.8806892354203566672269437 |  | `asec∘acsc`, `asec∘asin` |
| 105 | 0.8937032858195363260520846 |  | `cot∘sin` |
| 106 | 0.9033391107665128473589359 |  | `asin∘acot`, `asin∘atan` |
| 107 | 0.9050225767665427556408039 |  | `acot∘acot`, `acot∘atan` |
| 108 | 0.9126365759632116289325137 |  | `tanh∘cosh` |
| 109 | 0.9149994957367077956441459 |  | `tanh∘tan` |
| 110 | 0.9171523356672743463730929 |  | `tanh∘acsc`, `tanh∘asin` |
| 111 | 0.9199161587718890692932435 |  | `acot∘tanh`, `atan∘coth` |
| 112 | 0.9227673888116062772592721 |  | `sin∘sinh` |
| 113 | 0.9277712971307565665252043 |  | `sin∘csc` |
| 114 | 0.9443504370351304246449658 |  | `sinh∘sin` |
| 115 | 0.9518227215429873836724669 |  | `tanh∘sec` |
| 116 | 0.9534903170187385597968712 |  | `tan∘tanh` |
| 117 | 0.9573866219324831406201675 |  | `sinh∘csch` |
| 118 | 0.9610500793492049799236967 |  | `sin∘sec` |
| 119 | 0.9669631481684289795704656 |  | `sin∘coth` |
| 120 | 0.9734174968392293123450981 |  | `acsch∘acsch`, `acsch∘asinh` |
| 121 | 0.9957901442164847661755098 |  | `acot∘sech`, `atan∘cosh` |
| 122 | 0.9996159447946292777668954 |  | `sin∘cosh` |
| 123 | 0.9999103740052036247164310 |  | `sin∘tan` |
| 124 | 1 | 1 | 40 compositions, listed in 5a.6 |
| 125 | 1.000089634028335332444229 |  | `csc∘tan` |
| 126 | 1.000384202760440787318073 |  | `csc∘cosh` |
| 127 | 1.003884821853887214148423 |  | `atan∘acsc`, `atan∘asin` |
| 128 | 1.008522608662277555120008 |  | `acsch∘sin`, `asinh∘csc` |
| 129 | 1.012094845540689318231611 |  | `acosh∘tan`, `asech∘cot` |
| 130 | 1.017730649900370905282212 |  | `acsc∘sinh`, `asin∘csch` |
| 131 | 1.023227478547550579317495 |  | `acosh∘acsc`, `acosh∘asin` |
| 132 | 1.034165574866164959079069 |  | `csc∘coth` |
| 133 | 1.040528502611612880514083 |  | `csc∘sec` |
| 134 | 1.044510103955183574530411 |  | `csch∘csch` |
| 135 | 1.048778348506655473673618 |  | `cot∘tanh` |
| 136 | 1.050615810451459972910263 |  | `coth∘sec` |
| 137 | 1.058928932292959141119884 |  | `csch∘sin` |
| 138 | 1.059306170823243157230052 |  | `atanh∘acot`, `atanh∘atan` |
| 139 | 1.062028775243083076923217 |  | `acsch∘acot`, `acsch∘atan` |
| 140 | 1.075429037576223287832444 |  | `acot∘cos`, `atan∘sec` |
| 141 | 1.077851840310881911383464 |  | `csc∘csc` |
| 142 | 1.078761916100012564909748 |  | `asin∘acsch`, `asin∘asinh` |
| 143 | 1.083696728043086122669624 |  | `csc∘sinh` |
| 144 | 1.086373853009990847467681 |  | `acsch∘tanh`, `asinh∘coth` |
| 145 | 1.090331410727368230030012 |  | `coth∘acsc`, `coth∘asin` |
| 146 | 1.092896777166914637943894 |  | `coth∘tan` |
| 147 | 1.095726411079441538620993 |  | `coth∘cosh` |
| 148 | 1.118939603184952317291333 |  | `tan∘sin` |
| 149 | 1.140442759171067809679139 |  | `tan∘csch` |
| 150 | 1.149548905166106026006662 |  | `cosh∘cos` |
| 151 | 1.151183870920848677908236 |  | `csch∘acot`, `csch∘atan` |
| 152 | 1.156014018113954139573155 |  | `coth∘coth` |
| 153 | 1.166108390151640369666962 |  | `sec∘cos` |
| 154 | 1.194196541314517268583944 |  | `csch∘tanh` |
| 155 | 1.204702486686384849191050 |  | `coth∘csc` |
| 156 | 1.210752823302755090443310 |  | `coth∘sinh` |
| 157 | 1.213053294120664423457267 |  | `tan∘acsch`, `tan∘asinh` |
| 158 | 1.213321898960763050254143 |  | `cosh∘cot` |
| 159 | 1.217439929106483488900343 |  | `cosh∘sech` |
| 160 | 1.218424912585876654280045 |  | `acsch∘sech`, `asinh∘cosh` |
| 161 | 1.226191170883517070813060 | $$\mathrm{gd}^{-1}(1)$$ | `acosh∘sec`, `acoth∘csc`, `acsch∘cot`, `asech∘cos`, `asinh∘tan`, `atanh∘sin` |
| 162 | 1.233403117511217057073108 |  | `asinh∘acsc`, `asinh∘asin` |
| 163 | 1.248682169097620299733337 |  | `sec∘cot` |
| 164 | 1.254296249997462899897773 |  | `sec∘sech` |
| 165 | 1.259470725277459706700655 |  | `acoth∘sinh`, `atanh∘csch` |
| 166 | 1.295985898431758898481576 |  | `csc∘acsch`, `csc∘asinh` |
| 167 | 1.304304586235896193643796 |  | `cosh∘tanh` |
| 168 | 1.320761886092176021254171 |  | `cot∘sech` |
| 169 | 1.324609089252005846662845 |  | `cosh∘acot`, `cosh∘atan` |
| 170 | 1.329988788237945277639582 |  | `csc∘csch` |
| 171 | 1.337253177519283154900819 |  | `cot∘cot` |
| 172 | 1.341158291584045585216342 |  | `csc∘sin` |
| 173 | 1.374856049867863225455720 |  | `acsch∘cos`, `asinh∘sec` |
| 174 | 1.375426387680722749311624 |  | `cosh∘sin` |
| 175 | 1.381717693542532066406597 |  | `sec∘tanh` |
| 176 | 1.381889126128004643668585 |  | `atanh∘acsch`, `atanh∘asinh` |
| 177 | 1.384409312253890976457360 |  | `cosh∘csch` |
| 178 | 1.414213562373095048801688 | $$\sqrt2$$ | `cosh∘acsch`, `cosh∘asinh`, `coth∘acsch`, `coth∘asinh`, `csc∘acot`, `csc∘atan`, `sec∘acot`, `sec∘atan` |
| 179 | 1.440139025803451327667233 |  | `csch∘sech` |
| 180 | 1.446029514658835861462108 |  | `coth∘csch` |
| 181 | 1.449115600735961880847949 |  | `csc∘tanh` |
| 182 | 1.455324997033542762875181 |  | `csch∘cot` |
| 183 | 1.456478796154309431125232 |  | `coth∘sin` |
| 184 | 1.465018824818227361228423 |  | `sinh∘sinh` |
| 185 | 1.488550060856028935361722 |  | `sinh∘csc` |
| 186 | 1.500675126593260542138831 |  | `sec∘sin` |
| 187 | 1.516776083324667329823984 |  | `sec∘csch` |
| 188 | 1.524868618822064024406903 |  | `coth∘acot`, `coth∘atan` |
| 189 | 1.557596025703569760348912 |  | `coth∘tanh` |
| 190 | 1.570796326794896619231321 | $$\pi/2$$ | `acos∘acos`, `acos∘acosh`, `acos∘asec`, `acos∘asech`, `acot∘acos`, `acot∘acosh`, `acot∘asec`, `acot∘asech` |
| 191 | 1.572099963226573957259906 |  | `sec∘acsch`, `sec∘asinh` |
| 192 | 1.656626680864992632682807 |  | `csc∘sech` |
| 193 | 1.667109487571480738402810 |  | `cot∘cos` |
| 194 | 1.669804198337463585195508 |  | `csc∘cot` |
| 195 | 1.724218890045367163731766 |  | `sinh∘coth` |
| 196 | 1.753282753477633980279246 |  | `coth∘sech` |
| 197 | 1.763740614972761153424890 |  | `csch∘cos` |
| 198 | 1.765777689005804957976927 |  | `coth∘cot` |
| 199 | 1.773775678340353146272150 |  | `cosh∘sinh` |
| 200 | 1.793259959870427555552194 |  | `cosh∘csc` |
| 201 | 1.944030360758505512745551 |  | `csc∘cos` |
| 202 | 1.993221207189326977281725 |  | `cosh∘coth` |
| 203 | 2.027506092938932133205792 |  | `coth∘cos` |
| 204 | 2.232630319679132562981140 |  | `sinh∘cosh` |
| 205 | 2.267909768656306116610810 |  | `sinh∘tan` |
| 206 | 2.301298902307294873463040 |  | `sinh∘acsc`, `sinh∘asin` |
| 207 | 2.394575335507811745408293 |  | `tan∘sinh` |
| 208 | 2.446352007449162182595748 |  | `cosh∘cosh` |
| 209 | 2.478591277069839913494028 |  | `cosh∘tan` |
| 210 | 2.486327135190533026998505 |  | `tan∘csc` |
| 211 | 2.509178478658056782009995 |  | `cosh∘acsc`, `cosh∘asin` |
| 212 | 2.594993456142490773586284 |  | `sec∘sinh` |
| 213 | 2.679892278279998905843715 |  | `sec∘csc` |
| 214 | 3.103950249415646365158473 |  | `sinh∘sec` |
| 215 | 3.261059206890830628120518 |  | `cosh∘sec` |
| 216 | 3.793258883777130660054085 |  | `tan∘coth` |
| 217 | 3.922857754157563542970965 |  | `sec∘coth` |
| 218 | 36.07140440247255167622365 |  | `tan∘cosh` |
| 219 | 36.08526313561695759900762 |  | `sec∘cosh` |
| 220 | 74.68593339876502266830800 |  | `tan∘tan` |
| 221 | 74.69262779983553832411142 |  | `sec∘tan` |

### 5a.6 The two largest coincidence classes

The value $$0$$ is attained by these 36 compositions:

`asinh∘acos`, `asinh∘acosh`, `asinh∘asec`, `asinh∘asech`, `asin∘acos`, `asin∘acosh`, `asin∘asec`, `asin∘asech`, `atanh∘acos`, `atanh∘acosh`, `atanh∘asec`, `atanh∘asech`, `atan∘acos`, `atan∘acosh`, `atan∘asec`, `atan∘asech`, `cos∘acsc`, `cos∘asin`, `cot∘acsc`, `cot∘asin`, `sinh∘acos`, `sinh∘acosh`, `sinh∘asec`, `sinh∘asech`, `sin∘acos`, `sin∘acosh`, `sin∘asec`, `sin∘asech`, `tanh∘acos`, `tanh∘acosh`, `tanh∘asec`, `tanh∘asech`, `tan∘acos`, `tan∘acosh`, `tan∘asec`, `tan∘asech`

The value $$1$$ is attained by these 40 compositions:

`acosh∘cosh`, `acos∘cos`, `acoth∘coth`, `acot∘cot`, `acsch∘csch`, `acsc∘csc`, `asech∘sech`, `asec∘sec`, `asinh∘sinh`, `asin∘sin`, `atanh∘tanh`, `atan∘tan`, `cosh∘acos`, `cosh∘acosh`, `cosh∘asec`, `cosh∘asech`, `cos∘acos`, `cos∘acosh`, `cos∘asec`, `cos∘asech`, `cot∘acot`, `cot∘atan`, `csch∘acsch`, `csch∘asinh`, `csc∘acsc`, `csc∘asin`, `sech∘acos`, `sech∘acosh`, `sech∘asec`, `sech∘asech`, `sec∘acos`, `sec∘acosh`, `sec∘asec`, `sec∘asech`, `sinh∘acsch`, `sinh∘asinh`, `sin∘acsc`, `sin∘asin`, `tan∘acot`, `tan∘atan`

### 5a.7 Non-real compositions (36 distinct values)

Principal value $$x\pm iy$$ with $$y\gt 0$$ shown; the sign of the imaginary part depends on the branch-cut convention. These arise where an inverse function is applied outside its real domain (for example `acos∘cosh` $$=\pm i$$, since $$\arccos x=\pm i\operatorname{arcosh}x$$ for $$x\gt 1$$, and `atanh` of a number above 1, where the real part is $$\operatorname{arcoth}x$$ and the imaginary part is $$\pi/2$$ in absolute value).

| # | Real part | Imaginary part | Absolute value | Compositions |
|---|-----------|----------------|----------------|--------------|
| 1 | 0 | ±0.4920344106948840543215728 | 0.4920344106948840543215728 | `acosh∘acsch`, `acosh∘asinh` |
| 2 | 0 | ±0.5131809593292611734042484 | 0.5131809593292611734042484 | `asec∘acsch`, `asec∘asinh` |
| 3 | 0 | ±0.5530656768945257139491087 | 0.5530656768945257139491087 | `acosh∘csch`, `asech∘sinh` |
| 4 | 0 | ±0.5707963267948966192313216 | 0.5707963267948966192313216 | `acosh∘sin`, `asech∘csc` |
| 5 | 0 | ±0.5836293809324179490147617 | 0.5836293809324179490147617 | `acos∘sinh`, `asec∘csch` |
| 6 | 0 | ±0.6045824459415915543554179 | 0.6045824459415915543554179 | `acos∘csc`, `asec∘sin` |
| 7 | 0 | ±0.6674572160283837718723857 | 0.6674572160283837718723857 | `acosh∘acot`, `acosh∘atan` |
| 8 | 0 | ±0.7050268435552379949417198 | 0.7050268435552379949417198 | `acosh∘tanh`, `asech∘coth` |
| 9 | 0 | ±0.7233675245311800016931930 | 0.7233675245311800016931930 | `asec∘acot`, `asec∘atan` |
| 10 | 0 | ±0.7719368329053047250706391 | 0.7719368329053047250706391 | `acos∘coth`, `asec∘tanh` |
| 11 | 0 | ±0.8657694832396586242896018 | 0.8657694832396586242896018 | `acosh∘sech`, `asech∘cosh` |
| 12 | 0 | ±0.8735715309617679090485371 | 0.8735715309617679090485371 | `acosh∘cot`, `asech∘tan` |
| 13 | 0 | ±0.8806892354203566672269437 | 0.8806892354203566672269437 | `asech∘acsc`, `asech∘asin` |
| 14 | 0 | ±1 | 1 | `acos∘cosh`, `acosh∘cos`, `asec∘sech`, `asech∘sec` |
| 15 | 0 | ±1.012094845540689318231611 | 1.012094845540689318231611 | `acos∘tan`, `asec∘cot` |
| 16 | 0 | ±1.023227478547550579317495 | 1.023227478547550579317495 | `acos∘acsc`, `acos∘asin` |
| 17 | 0 | ±1.226191170883517070813060 | 1.226191170883517070813060 | `acos∘sec`, `asec∘cos` |
| 18 | 0 | ±1.570796326794896619231321 | 1.570796326794896619231321 | `acosh∘acos`, `acosh∘acosh`, `acosh∘asec`, `acosh∘asech`, `acoth∘acos`, `acoth∘acosh`, `acoth∘asec`, `acoth∘asech` |
| 19 | 0.6045824459415915543554179 | ±1.570796326794896619231321 | 1.683128347516331604382311 | `acoth∘cos`, `atanh∘sec` |
| 20 | 0.7524692671419271591620434 | ±1.570796326794896619231321 | 1.741726470564608659318961 | `atanh∘acsc`, `atanh∘asin` |
| 21 | 0.7617262217813367604515938 | ±1.570796326794896619231321 | 1.745745667965872367856362 | `acoth∘cot`, `atanh∘tan` |
| 22 | 0.7719368329053047250706391 | ±1.570796326794896619231321 | 1.750225006754335001739341 | `acoth∘sech`, `atanh∘cosh` |
| 23 | 1 | ±1.570796326794896619231321 | 1.862095889118586624970138 | `acoth∘tanh`, `atanh∘coth` |
| 24 | 1.059306170823243157230052 | ±1.570796326794896619231321 | 1.894605675019617813641911 | `acoth∘acot`, `acoth∘atan` |
| 25 | 1.226191170883517070813060 | ±1.570796326794896619231321 | 1.992723234125860795032980 | `acoth∘sin`, `atanh∘csc` |
| 26 | 1.259470725277459706700655 | ±1.570796326794896619231321 | 2.013372198105275823344722 | `acoth∘csch`, `atanh∘sinh` |
| 27 | 1.381889126128004643668585 | ±1.570796326794896619231321 | 2.092132562048389891904208 | `acoth∘acsch`, `acoth∘asinh` |
| 28 | 1.570796326794896619231321 | ±0.5131809593292611734042484 | 1.652499863022820484879710 | `acsc∘acsch`, `acsc∘asinh` |
| 29 | 1.570796326794896619231321 | ±0.5836293809324179490147617 | 1.675716072179263032847071 | `acsc∘csch`, `asin∘sinh` |
| 30 | 1.570796326794896619231321 | ±0.6045824459415915543554179 | 1.683128347516331604382311 | `acsc∘sin`, `asin∘csc` |
| 31 | 1.570796326794896619231321 | ±0.7233675245311800016931930 | 1.729352964498198371257660 | `acsc∘acot`, `acsc∘atan` |
| 32 | 1.570796326794896619231321 | ±0.7719368329053047250706391 | 1.750225006754335001739341 | `acsc∘tanh`, `asin∘coth` |
| 33 | 1.570796326794896619231321 | ±1 | 1.862095889118586624970138 | `acsc∘sech`, `asin∘cosh` |
| 34 | 1.570796326794896619231321 | ±1.012094845540689318231611 | 1.868619029294727968964630 | `acsc∘cot`, `asin∘tan` |
| 35 | 1.570796326794896619231321 | ±1.023227478547550579317495 | 1.874672124166548153058698 | `asin∘acsc`, `asin∘asin` |
| 36 | 1.570796326794896619231321 | ±1.226191170883517070813060 | 1.992723234125860795032980 | `acsc∘cos`, `asin∘sec` |

### 5a.8 Undefined compositions (84)

- **Inner function diverges (48).** `f∘atanh` and `f∘acoth` for all 24 functions $$f$$, because $$\operatorname{artanh}1$$ and $$\operatorname{arcoth}1$$ are $$+\infty$$. Limits as the argument tends to 1 from the allowed side were not computed.
- **Pole at 0 (32).** $$g\in\{$$`acos`, `asec`, `acosh`, `asech`$$\}$$ give $$g(1)=0$$, and $$f\in\{$$`cot`, `csc`, `coth`, `csch`, `asec`, `acsc`, `asech`, `acsch`$$\}$$ are undefined at 0.
- **Pole at $$\pi/2$$ (4).** $$g\in\{$$`asin`, `acsc`$$\}$$ give $$\pi/2$$, and `tan`, `sec` are undefined there.

### 5a.9 Reproduction

The core of the run (mpmath, 140 digits; repeat at 180 and compare; print the first 25 significant digits):

```python
import mpmath as mp
mp.mp.dps = 140
F = dict(sin=mp.sin, cos=mp.cos, tan=mp.tan, cot=mp.cot, sec=mp.sec, csc=mp.csc,
         asin=mp.asin, acos=mp.acos, atan=mp.atan, acot=mp.acot, asec=mp.asec, acsc=mp.acsc,
         sinh=mp.sinh, cosh=mp.cosh, tanh=mp.tanh, coth=mp.coth, sech=mp.sech, csch=mp.csch,
         asinh=mp.asinh, acosh=mp.acosh, atanh=mp.atanh, acoth=mp.acoth, asech=mp.asech, acsch=mp.acsch)
for g in F:
    inner = F[g](mp.mpf(1))
    if g in ('atanh', 'acoth'):
        continue                      # inner value diverges
    for f in F:
        try:
            v = F[f](inner)
        except ZeroDivisionError:
            continue                  # pole
        # then: drop tan/sec at pi/2, snap |v|<1e-60 to 0, split real/non-real
```
