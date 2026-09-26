# Why Gwet's AC1, and not Fleiss' Kappa

[🇧🇷 Português](Por-que-AC1-de-Gwet) · 🇺🇸 English (this page) · [🇪🇸 Español](Por-que-AC1-de-Gwet-es)

[← Back to Home](Home-en)

## The result that looked contradictory

Running Fleiss' Kappa on the expert-judges panel (EPMR) data gave
**κ = −0.050** — "worse than chance" — despite **17 of the 21 items**
having full agreement among the 4 judges. The target-population panel
(RPMS) shows the same pattern: **κ = −0.012**, with only 1 divergent
response out of 84.

This looks like a calculation error. It isn't. It's a known, documented
phenomenon in the statistics literature: the **kappa paradox**
(Feinstein & Cicchetti, 1990).

## Why this happens

Fleiss' Kappa calculates chance-expected agreement (*Pe*) from the sum
of the squared proportions of each response category. When one category
dominates heavily — in our case, "Yes" appears in about 93% of all
responses — that *Pe* becomes artificially high, close to 1. Since Kappa
is `(Pa − Pe) / (1 − Pe)`, a high *Pe* pushes the final result down (or
even negative), **even when observed agreement (*Pa*) is also high**.

In other words: Kappa is penalizing the **imbalance in responses**, not
a real lack of agreement among judges.

Two factors in our data make this worse:

1. **Imbalanced prevalence.** Most items are considered adequate ("Yes")
   by the judges — the *expected and desirable* outcome of a successful
   content-validity evaluation, not a problem.
2. **Small sample.** 4 judges and 21 items is a small panel; any
   kappa-type statistic becomes unstable at this size, even more so when
   a few disagreements concentrate all the "signal" kappa uses to
   calculate.

## Two solutions, calculated in the scripts

**1. CVI (Content Validity Index)** — Lynn (1986); Polit & Beck (2006).
The standard method in the psychometrics literature specifically for
this study design (a panel of judges assessing content validity item by
item, with a binary Yes/No response). It applies no chance-correction
based on prevalence — it only measures the proportion of judges who
agreed, item by item and for the scale as a whole. It doesn't suffer
from the kappa paradox. See
[CVI and content validity](CVI-e-validade-de-conteudo-en).

**2. Gwet's AC1 (2008)** — a "kappa-type" statistic (also corrected for
chance agreement), but with a different *Pe* formula: instead of the sum
of squared category proportions, AC1 uses the overall prevalence of
"Yes" across all responses (`Pe = 2 × prevalence × (1 − prevalence)`).
This formula grows more slowly under imbalanced prevalence, and was
designed specifically to avoid the kappa paradox.

## The result

| Panel | Fleiss' Kappa | Krippendorff's Alpha | Gwet's AC1 | S-CVI/Ave |
|---|---|---|---|---|
| Experts (EPMR) | −0.050 | −0.046 | **0.895** | 0.952 |
| Target population (RPMS) | −0.012 | −0.008 | **0.976** | 0.988 |

Two mathematically distinct "kappa-type" formulas (Fleiss and
Krippendorff) converging on the same negative value shows that the
problem lies in the **family of prevalence-sensitive statistics**, not in
just one of them — which is exactly why Kappa and Alpha continue to be
calculated and published here: they are evidence that choosing AC1 was
not convenience, but a consequence of the data's structure.

## Why Krippendorff's Alpha doesn't solve it either

Krippendorff's Alpha (1980) is the most **general** of the agreement
measures — it works with a variable number of raters per item, accepts
missing data, and applies to any level of measurement. But it also
corrects agreement for the variance of marginal categories, so it
suffers from the same problem under imbalanced prevalence: hence −0.046
and −0.008, in the same pattern as Fleiss' Kappa.

## Full write-up

The line-by-line explanation of the implementation (including each
function's code) is in
[`estatistica/EXPLICACAO.md`](https://github.com/lacerdaguilherme/rpms-ptbr/blob/main/estatistica/EXPLICACAO.md)
(in Portuguese), sections 9 and 11.
