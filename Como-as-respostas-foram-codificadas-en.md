# How responses were coded

[🇧🇷 Português](Como-as-respostas-foram-codificadas) · 🇺🇸 English (this page) · [🇪🇸 Español](Como-as-respostas-foram-codificadas-es)

[← Back to Home](Home-en)

This is the methodological point that matters most for anyone
reanalyzing the data, and it is open to inspection.

## The free-text field next to the binary response

The original spreadsheet has, next to the binary response (Yes/No), a
free-text field where the rater could write a comment. In nine cases in
the expert panel and one in the target-population panel, someone wrote
something there. These notes are **not all of the same nature**:

- **Suggestion to improve an item the rater approved.** Along the lines
  of "maybe swap 'social status' for 'social conditions'" or "Note:
  mention accent." The rater doesn't contest the item, they propose
  improving it. **Counts as agreement**, because that's what they
  answered (they marked "Yes").
- **Objection pointing to a flaw in the item as worded.** This happens
  exactly once in the whole study: in item 6 of the target-population
  panel, the rater noted that the word "deslocamento"
  ("displacement/commute") is not understood by most foreigners.
  **Counts as disagreement**, because the item failed to communicate
  with that respondent, even though it received a "Yes" mark.

## Where this decision is declared

Not hidden in the script's internal logic — declared explicitly at the
top of each one, in a constant:

```python
# in the expert-panel scripts (EPMR)
ITENS_COM_RESSALVA_RECLASSIFICADA = frozenset()

# in the target-population scripts (RPMS)
ITENS_COM_RESSALVA_RECLASSIFICADA = frozenset({6})
```

## You can test the effect of this choice

Since the published CSVs (`dados/avaliacao_epmr.csv`,
`dados/avaliacao_rpms.csv`) include the `tem_ressalva` column, just
change the constant above and run again:

| Configuration | Experts (EPMR) | Target population (RPMS) |
|---|---|---|
| `frozenset()` (no reclassification) | AC1 = 0.895 | AC1 undefined (unanimity: Pa = 1, Pe = 0) |
| `frozenset({6})` (only RPMS item 6) | AC1 = 0.895 | AC1 = 0.976 |
| every objection reclassified | AC1 = 0.735 | AC1 = 0.976 |

## History of the fix (why the third row matters)

The third row above is **not hypothetical** — it was the rule that
actually applied between 2026-08-21 and 2026-09-11. The original
implementation generalized the advisor's decision (made specifically
about RPMS item 6) to **any** filled-in free-text field, which affected
5 other cases in the expert panel (items 4, 5, 8, 10 and 17) and dropped
the EPMR's AC1 from 0.895 to 0.735 — diverging from the number already
presented at the poster.

A cell-by-cell audit on 2026-09-11 showed these 5 cases are of a
different nature than item 6: they are **suggestions to improve items
that were already approved** ("maybe swap social status for social
conditions", "Note: mention accent"...), not flags of a flaw in the item
as worded. The advisor confirmed the 2026-08-21 decision applied only to
the specific item-6 case. The scripts were fixed: the reclassification
became explicit and named per item
(`ITENS_COM_RESSALVA_RECLASSIFICADA`), instead of firing automatically on
any filled-in justification field. With that, the numbers matched the
poster's again.

## Full write-up

The complete cell-by-cell audit, including the text of each of the 10
notes involved, is in
[`estatistica/EXPLICACAO.md`](https://github.com/lacerdaguilherme/rpms-ptbr/blob/main/estatistica/EXPLICACAO.md)
(in Portuguese), sections 14 and 16.
