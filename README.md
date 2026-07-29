# Small-deviation probability estimates

This repository records sharp and reproducible refinements of probability
estimates for sums of independent nonnegative random variables.

## Current result

Let \(X_1,\ldots,X_n\) be independent and nonnegative, let
\(\mathbb E X_i\leq 1\), and put \(S=\sum_i X_i\).  For \(1\leq n\leq 4\)
and every \(\delta>0\),

```math
\mathbb P\!\left(S<\mathbb ES+\delta\right)
\geq
c_{n,\delta}
:=
\min\left\{
\frac{\delta}{1+\delta},
\left(1-\frac{1}{n+\delta}\right)^n
\right\}.
```

The constant is sharp for every \(n\leq4\) and every \(\delta>0\).

| Result | Mathematical status | What improves | Novelty status |
|---|---|---|---|
| [Sharp bound in dimensions at most four](notes/LowDimensionalSmallDeviations.md) | Complete corollary of Samuels' theorem and the finite-dimensional inequality in Paulin's proof; explicit extremizers | For \(2\leq n\leq4\) and \(0<\delta<1\), strictly improves the \(\delta(n/(n+\delta))^n\) branch of [arXiv:2607.23980](https://arxiv.org/abs/2607.23980) | The low-dimensional sharp theorem is classical; no priority claim |
| [Bivariate merger proof](notes/LowDimensionalSmallDeviations.md#4-a-modern-bivariate-proof) | Complete proof from the valid merger \(K_2^{\mathrm{ad}}\) | Gives a short modern derivation of the exact \(n=2\) constant | Explicitly recorded by [Nie--Wei](https://arxiv.org/abs/2607.24528); no priority claim |
| [Concurrent-work comparison](CONCURRENT_WORK.md) | Formula and dependency audit of three July 2026 manuscripts | Separates their common small-slack bound, their different large-slack scopes, and our independent classical proof path | Chronology only; no priority inference |

For \(\delta\geq1\), this agrees with the sharp branch in
arXiv:2607.23980.  The gain is in the unresolved small-slack regime:
for \(2\leq n\leq4\) and \(0<\delta<1\),

```math
c_{n,\delta}
>
\delta\left(\frac{n}{n+\delta}\right)^n.
```

## Verification

Run:

```text
python verification/verify_low_dimensional_bounds.py
```

The checker uses exact rational arithmetic and has no third-party
dependencies.  It verifies the algebraic comparisons, the two sharpness
families, the reduction of the Samuels candidates to the endpoint candidates
on a large exact grid, the agreement of the three concurrent small-slack
formulas, and the strict large-slack comparison with Stander's stated
every-slack corollary. It is an audit of the formulas, not a replacement for
the cited theorems.

## Scope

This repository does **not** claim a new proof of the arbitrary-dimensional
small-slack case.  Samuels proved the relevant extremal theorem only through
four variables; the general case remains outside the result recorded here.
The \(n\leq4\) proof recorded here is independent of the new
Vlassis--Thomas calibration theorem used by the three July 2026 manuscripts.
See [CONCURRENT_WORK.md](CONCURRENT_WORK.md) for the comparison and
[LITERATURE_PRIORITY.md](LITERATURE_PRIORITY.md) for the source and priority
boundary.
