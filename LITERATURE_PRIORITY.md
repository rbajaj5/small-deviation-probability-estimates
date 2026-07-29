# Literature-priority audit

## Verdict

The sharp bound recorded here for \(n\leq4\) is not a new standalone theorem.
It follows from:

1. Samuels' extremal theorem for sums of at most four independent nonnegative
   random variables;
2. the stronger finite-dimensional inequality obtained inside Paulin's proof
   that Samuels' conjecture implies Feige's dimension-free conjecture; and
3. the elementary mean-completion transformation
   \(Y_i=X_i+1-\mathbb EX_i\).

The useful contribution of this repository is organizational:

- it states the exact low-dimensional consequence in the notation of
  arXiv:2607.23980;
- it proves that the result strictly improves that paper's \(0<\delta<1\)
  branch for \(2\leq n\leq4\);
- it records both sharpness families; and
- it gives a short \(n=2\) derivation from the 2026 admissible merger
  \(K_2^{\mathrm{ad}}\).

No literature-priority claim is made for either the low-dimensional constant
or the bivariate proof route.

## Source matrix

| Source | Relevant content | Relationship to this repository |
|---|---|---|
| [Samuels (1966)](https://doi.org/10.1214/aoms/1177699614) and Samuels (1968) | Extremal lower-tail theorem proved through four summands | Supplies the classical low-dimensional result |
| [Feige (2004/2005 manuscript)](https://www.wisdom.weizmann.ac.il/~feige/Others/newmarkov.pdf) | States both endpoint extremizers and reports Samuels' theorem for \(n\leq4\) | Supplies the centered-small-deviation formulation and historical boundary |
| [Paulin (2017)](https://arxiv.org/abs/1703.05152) | Proves that Samuels' conjecture implies Feige's dimension-free conjecture; the proof first gives a stronger finite-dimensional two-endpoint inequality | Reduces the finite Samuels family to the two endpoint candidates in the equal-weight specialization |
| [Vlassis--Thomas (2026)](https://arxiv.org/abs/2607.08415) | Proves validity of Gaffke's Dirichlet merger | Underlies the geometric proof in arXiv:2607.23980 |
| [Ming--Ramdas--Shen--Wang--Waudby-Smith (2026)](https://arxiv.org/abs/2607.18661) | Constructs the exact admissible bivariate dominator \(K_2^{\mathrm{ad}}\) | Supplies the merger used in the short \(n=2\) proof |
| [Fu--Han--Wang--Yan--Zhang--Zhou (2026)](https://arxiv.org/abs/2607.23980) | Gives the dimension-dependent bound for every \(n,\delta\), sharp for \(\delta\geq1\) | Immediate baseline being sharpened in dimensions \(2,3,4\) |
| [Nie--Wei (2026)](https://arxiv.org/abs/2607.24528) | Gives another Dirichlet-merger proof at unit slack and says arbitrary \(\delta\) remains open | Confirms the July 2026 scope boundary |

## About the claimed full proof

[arXiv:2508.07316](https://arxiv.org/abs/2508.07316) claims the full
arbitrary-\(\delta\) conjecture.  Later July 2026 papers still describe the
small-slack general-dimensional case as open.  This audit does not attempt to
resolve that discrepancy, does not rely on the claimed proof, and makes no
statement about its correctness.

## Searches performed

The audit used combinations of:

- `"Samuels conjecture" n <= 4`;
- `"Samuels conjecture" two random variables exact`;
- `Feige conjecture arbitrary delta`;
- `small deviations independent nonnegative random variables`;
- `Gaffke merger admissible K2`;
- the reference lists of arXiv:2607.23980, arXiv:2607.18661, and
  arXiv:2607.24528.

The positive identification of Samuels' theorem and the finite-dimensional
inequality in Paulin's proof is decisive.  Search silence would not establish
priority.
