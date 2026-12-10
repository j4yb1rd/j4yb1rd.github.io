# Constants

Write-ups of constants found while exploring integer sequences and related recursions. Each file gives the definition, the value, how it was obtained, the code (Mathematica and Python), and how confident the result is. All decimal constants are truncated (not rounded) to 25 significant digits unless stated.

Start with the [index](index.md), which has the summary table of every constant and a verification note.

## Files

| Section | File | Contents |
|---------|------|----------|
| index | [index.md](index.md) | Summary table of all constants, and the verification note |
| 1 | [section-1-critical-starting-values.md](section-1-critical-starting-values.md) | Critical starting values of recursions (1.1 to 1.3, and the family 1.3.1) |
| 2 | [section-2-critical-tetration-base.md](section-2-critical-tetration-base.md) | The critical tetration base $e^{1/e}$ and its bottleneck constants (2.1 to 2.5) |
| 3 | [section-3-taylor-coefficients.md](section-3-taylor-coefficients.md) | Taylor coefficients of the tower $T(a)$ |
| 4 | [section-4-convergence-exponent.md](section-4-convergence-exponent.md) | Convergence exponent $S(n)$ for $T(a)$ |
| 5a | [constants-section-5.md](constants-section-5.md) | Values $f(g(1))$ of the 24 trigonometric and hyperbolic functions |
| 5b, 5c | [constants-section-5-part-2.md](constants-section-5-part-2.md) | Values $f(g(0))$, and the real values shared with 5a |
| 6 | [constants-section-6.md](constants-section-6.md) | Limits of repeated application of the 24 functions (6.1 to 6.7) |
| 7 | [section-7-stacking-constants.md](section-7-stacking-constants.md) | The stacking constants 7.1 to 7.3 |
| 8 | [section-8-prime-constants-and-continued-fraction.md](section-8-prime-constants-and-continued-fraction.md) | Alternating prime sum (8.1) and a self-referential continued fraction (8.2) |
| 8.3 | [section-8-3-prime-constant-and-sums-over-a-set.md](section-8-3-prime-constant-and-sums-over-a-set.md) | The prime generating function $P(z)$ and generating functions over a set, with the Fibonacci example |
| 9 | [section-9-mediant-square-maps-and-root-recurrences.md](section-9-mediant-square-maps-and-root-recurrences.md) | Mediant-square maps, the doubling constant of A003095, and a root recurrence |

## Notes

- The files use LaTeX math written as `$...$` and `$$...$$`. GitHub's file viewer renders it; a GitHub Pages site needs MathJax to do the same.
- Some files mention companion documents that are not in this folder (`power-tower-bottleneck`, `general-perturbed-tower-convergence`, `compositions-and-iterations` and its `-table-1` to `-table-5` files). Those references are plain text.
- The numerical values were recomputed independently on 2026-12-10. See the verification note at the end of [index.md](index.md) for what was checked and what was not.
