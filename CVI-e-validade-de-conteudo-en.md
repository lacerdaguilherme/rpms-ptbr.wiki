# CVI and content validity

[🇧🇷 Português](CVI-e-validade-de-conteudo) · 🇺🇸 English (this page) · [🇪🇸 Español](CVI-e-validade-de-conteudo-es)

[← Back to Home](Home-en)

## What the CVI is

The **Content Validity Index** is the standard method in the
psychometrics literature for a panel of judges assessing, item by item,
whether each item of a scale adequately represents the construct it is
meant to measure (Lynn, 1986; Polit & Beck, 2006). It is calculated at
two levels:

- **I-CVI (item-level)** — the proportion of judges who approved that
  specific item. If 3 of 4 judges marked "Yes" on an item, I-CVI = 0.75.
- **S-CVI (scale-level)** — aggregated for the whole scale, calculated
  two ways:
  - **S-CVI/Ave** — the arithmetic mean of all I-CVI values.
  - **S-CVI/UA** (*universal agreement*) — the proportion of items on
    which **all** judges agreed (I-CVI = 1.00).

Unlike Fleiss' Kappa and Krippendorff's Alpha (see
[Why Gwet's AC1, and not Fleiss' Kappa](Por-que-AC1-de-Gwet-en)), the CVI
applies no correction for chance agreement based on prevalence — so it
doesn't suffer from the kappa paradox.

## Lynn's (1986) criterion

The smaller the judge panel, the higher the I-CVI needs to be to be
statistically acceptable — with few judges, a single disagreement
already substantially lowers the odds that the agreement wasn't due to
chance:

| Number of judges | Minimum acceptable I-CVI |
|---|---|
| up to 5 | 1.00 |
| 6 to 8 | 0.83 |
| more than 8 | 0.78 |

With this study's 4 judges, the minimum criterion is **1.00** — meaning
any item with at least one "No" is already flagged as below criterion.

For S-CVI, the acceptance criterion used is Polit, Beck & Owen's (2007):
**S-CVI/Ave ≥ 0.90** and **S-CVI/UA ≥ 0.80**.

## The values in this study

**Expert panel (EPMR):** I-CVI was equal to 1.00 in 17 of the 21 items;
items 13, 15, 20 and 21 obtained I-CVI = 0.75, below the minimum
criterion of 1.00 for a 4-judge panel. At the scale level: **S-CVI/Ave =
0.952** and **S-CVI/UA = 0.810**, both above the acceptance criteria.

**Target-population panel (RPMS):** 20 of the 21 items had I-CVI = 1.00
(unanimity); item 6 obtained I-CVI = 0.75. At the scale level:
**S-CVI/Ave = 0.988** and **S-CVI/UA = 0.952**.

| Panel | S-CVI/Ave | S-CVI/UA | Criterion (Polit, Beck & Owen, 2007) |
|---|---|---|---|
| Experts (EPMR) | 0.952 | 0.810 | ≥ 0.90 / ≥ 0.80 |
| Target population (RPMS) | 0.988 | 0.952 | ≥ 0.90 / ≥ 0.80 |

Both panels are above both acceptance criteria.

## Where the per-item I-CVI values are

The instrument's text (the RPMS's 21 items) belongs to Malm et al.
(2020) and cannot be redistributed without authorization — so individual
I-CVI values don't appear in a published table alongside the item
wording. The aggregate values (S-CVI) and the list of **which** items
fell below the criterion (by number, without the text) are in
[`estatistica/RESULTADOS_PARA_ARTIGO.md`](https://github.com/lacerdaguilherme/rpms-ptbr/blob/main/estatistica/RESULTADOS_PARA_ARTIGO.md),
section 2.

## Comparison with the original instrument

Malm et al. (2020), when developing the original RPMS, submitted the
scale to six clinical professionals and reported **I-CVI ranging from
0.80 to 1.00** and **S-CVI of 0.95**. The Brazilian adaptation's values
(0.952 and 0.988) sit at the same level, suggesting that the Brazilian
Portuguese version preserved the original instrument's content-validity
standard.

## Full write-up

The line-by-line explanation of the implementation
(`calcular_icvi_por_item`, `calcular_scvi_ave`, `calcular_scvi_ua`,
`icvi_minimo_aceitavel`) is in
[`estatistica/EXPLICACAO.md`](https://github.com/lacerdaguilherme/rpms-ptbr/blob/main/estatistica/EXPLICACAO.md)
(in Portuguese), section 10.
