[🇧🇷 Português](Home) · 🇺🇸 English (this page) · [🇪🇸 Español](Home-es)

# RPMS-PT/BR — wiki

This wiki explains **why** each statistical method in this repository
was chosen and **how** to interpret the results — the [README](https://github.com/lacerdaguilherme/rpms-ptbr#readme)
already covers **how to run** the scripts; here the focus is the
methodological reasoning behind each number, for anyone who wants to
understand it without reading the code line by line.

Full source for everything here:
[`estatistica/EXPLICACAO.md`](https://github.com/lacerdaguilherme/rpms-ptbr/blob/main/estatistica/EXPLICACAO.md)
(line-by-line explanation of each script, in Portuguese) and
[`estatistica/RESULTADOS_PARA_ARTIGO.md`](https://github.com/lacerdaguilherme/rpms-ptbr/blob/main/estatistica/RESULTADOS_PARA_ARTIGO.md)
(text and tables ready to use, with the real values).

## Pages

- **[Why Gwet's AC1, and not Fleiss' Kappa](Por-que-AC1-de-Gwet-en)** —
  the kappa paradox, why two coefficients came out negative despite high
  agreement, and why that's not a bug.
- **[CVI and content validity](CVI-e-validade-de-conteudo-en)** — what
  I-CVI/S-CVI are, Lynn's (1986) criterion for small panels, and the
  per-item values.
- **[Translation and back-translation agreement](Concordancia-de-traducao-e-retrotraducao-en)** —
  how the agreement percentage between translated versions was
  calculated, what it measures (and what it does **not** measure), and
  why the instrument's text is not published.
- **[How responses were coded](Como-as-respostas-foram-codificadas-en)** —
  the rule "Yes + improvement suggestion = agreement" vs. "Yes +
  objection about a flaw = disagreement," and the history of the fix to
  that rule.
- **[References](Referencias-en)** — full list in APA 7th edition.

## Result you should get

| Panel | Items | Raters | Gwet's AC1 | S-CVI/Ave | S-CVI/UA |
|---|---|---|---|---|---|
| Expert judges | 21 | 4 | 0.895 | 0.952 | 0.810 |
| Target population | 21 | 4 | 0.976 | 0.988 | 0.952 |

To reproduce this on your own machine, see the "How to run" section of
the [README](https://github.com/lacerdaguilherme/rpms-ptbr#readme).
