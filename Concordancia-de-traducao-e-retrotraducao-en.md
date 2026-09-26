# Translation and back-translation agreement

[🇧🇷 Português](Concordancia-de-traducao-e-retrotraducao) · 🇺🇸 English (this page) · [🇪🇸 Español](Concordancia-de-traducao-e-retrotraducao-es)

[← Back to Home](Home-en)

## Why this method is different from the others

Fleiss' Kappa, CVI, Gwet's AC1 and Krippendorff's Alpha (see
[Why Gwet's AC1, and not Fleiss' Kappa](Por-que-AC1-de-Gwet-en)) measure
agreement between **judges rating items** — each rating is a categorical
"Yes" or "No". Translation and back-translation involve no categorical
rating at all: what exists are **several free-text versions** of the
same item, translated by different people.

There is no gold-standard psychometric coefficient for "percentage of
agreement between free texts." So two complementary indicators were
used:

1. **% exact agreement** — after normalizing (case, extra whitespace,
   item numbering), is version A *exactly equal* to version B? This is
   strict: swapping even a single word already counts as "different".
2. **% textual similarity** — via `difflib.SequenceMatcher` (Python
   standard library), a percentage from 0 to 100% of how alike two
   strings are, even when not identical. More informative for free
   translation, where rewording without changing meaning is normal and
   expected.

**Important limitation:** neither metric evaluates **meaning** — only
literal text. Two translations can use completely different words and
still preserve meaning perfectly; in that case the agreement percentage
comes out low even though the translation is correct. Use the percentage
as a cue for which items deserve a second human read, not as an
automatic verdict on translation quality.

## Translation (3 versions compared)

Comparison between the lay translation, the expert translation, and the
team's final synthesis, across the instrument's 28 elements (title,
instructions, 5 response options, 21 items):

| Comparison | % identical | Average similarity |
|---|---|---|
| Lay × Expert | 75.0% | 99.1% |
| Lay × Team | 46.4% | 91.6% |
| Expert × Team | 60.7% | 92.3% |
| All 3 versions identical | 46.4% | — |

Overall average similarity (all 3 pairs together): **94.3%**.

The team's final version is usually built from a discussion on top of
the other two (it isn't an independent translation) — which is why
lay×expert is the "purest" comparison between two actual translators.

## Back-translation (2 back-translators × English original)

Comparison between each back-translation and the real English original,
and between the two back-translations themselves, across the 30
compared elements (the same 28 from translation, plus 2 extra variants
tested in items 8 and 10):

| Comparison | % identical | Average similarity |
|---|---|---|
| Back-translation 1 × Original | 6.7% | 69.6% |
| Back-translation 2 × Original | 6.7% | 66.4% |
| Back-translation 1 × Back-translation 2 | 26.7% | 83.8% |

Low exact agreement against the original is **expected and normal** in
back-translation — it's a free translation of a text neither
back-translator had seen before. Agreement between the two
back-translations themselves is higher (83.8%), which makes sense: both
started from the same Portuguese text, while literally reconstructing an
English original never seen is inherently harder.

**Caution when using item 16 in this data:** the source spreadsheet
mislabels this item as "15." in the reference column (the column with
the back-translated text itself correctly numbers it "16."). The
analysis script automatically detects this duplication and flags the row
with a warning in the report — check manually before citing this
specific item.

## What is published, and why

The RPMS's full text (title, instructions, 21 items, in the 3 translated
versions and the 2 back-translations) is Malm et al.'s (2020) original
instrument. Redistributing that full text depends on authorization that
has not yet been granted — so the original spreadsheets **are not in
this repository**.

What **is** published is the numeric result of the comparison, item by
item, with no text column at all:
[`dados/concordancia_traducao_por_item.csv`](https://github.com/lacerdaguilherme/rpms-ptbr/blob/main/dados/concordancia_traducao_por_item.csv) and
[`dados/concordancia_retrotraducao_por_item.csv`](https://github.com/lacerdaguilherme/rpms-ptbr/blob/main/dados/concordancia_retrotraducao_por_item.csv).
A similarity percentage calculated from the text is derived data, not
the text itself — publishing it does not redistribute Malm et al.'s
instrument.

The `verificar_concordancia_traducao.py` and
`verificar_concordancia_retrotraducao.py` scripts read only these CSVs
and reproduce the percentages above (46.4% and 6.7%) without depending
on the private spreadsheets — this is the path for auditing those two
numbers without needing access to the original instrument.

## Full write-up

The line-by-line explanation of the implementation is in
[`estatistica/EXPLICACAO.md`](https://github.com/lacerdaguilherme/rpms-ptbr/blob/main/estatistica/EXPLICACAO.md)
(in Portuguese), section 13.
