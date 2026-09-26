# Concordância de tradução e retrotradução

🇧🇷 Português (esta página) · [🇺🇸 English](Concordancia-de-traducao-e-retrotraducao-en) · [🇪🇸 Español](Concordancia-de-traducao-e-retrotraducao-es)

[← Voltar para a Home](Home)

## Por que esse método é diferente dos outros

Kappa de Fleiss, CVI, AC1 de Gwet e Alpha de Krippendorff (ver
[Por que AC1 de Gwet, e não Kappa de Fleiss](Por-que-AC1-de-Gwet)) medem
concordância entre **juízes avaliando itens** — cada avaliação é um
"Sim" ou "Não" categórico. Tradução e retrotradução não têm avaliação
categórica nenhuma: o que existe são **várias versões de texto livre**
do mesmo item, traduzido por pessoas diferentes.

Não existe um coeficiente psicométrico padrão-ouro pra "porcentagem de
concordância entre textos livres". Por isso, dois indicadores
complementares foram usados:

1. **% de concordância exata** — depois de normalizar (maiúscula/minúscula,
   espaço extra, numeração do item), a versão A é *exatamente igual* à
   versão B? É rígido: qualquer troca de uma única palavra já conta como
   "diferente".
2. **% de similaridade textual** — via `difflib.SequenceMatcher` (Python
   padrão), um percentual de 0 a 100% de o quanto duas strings se
   parecem, mesmo quando não são idênticas. Mais informativo pra tradução
   livre, onde reformular com outras palavras (sem mudar o sentido) é
   normal e esperado.

**Limitação importante:** nenhuma das duas métricas avalia **sentido** —
só texto literal. Duas traduções podem usar palavras completamente
diferentes e preservar o significado perfeitamente; nesse caso a %
de concordância dá baixa mesmo a tradução estando correta. Use a % como
indício de quais itens merecem uma segunda leitura humana, não como
veredito automático de qualidade.

## Tradução (3 versões comparadas)

Comparação entre tradução leiga, tradução especialista e a síntese final
da equipe, nos 28 elementos do instrumento (título, instrução, 5 opções
de resposta, 21 itens):

| Comparação | % idêntico | Similaridade média |
|---|---|---|
| Leiga × Especialista | 75,0% | 99,1% |
| Leiga × Equipe | 46,4% | 91,6% |
| Especialista × Equipe | 60,7% | 92,3% |
| As 3 versões idênticas | 46,4% | — |

Similaridade média geral (os 3 pares juntos): **94,3%**.

A versão final da equipe geralmente nasce de uma discussão em cima das
outras duas (não é uma tradução independente) — por isso leiga×especialista
é a comparação "mais pura" entre dois tradutores de verdade.

## Retrotradução (2 retradutores × original em inglês)

Comparação entre cada retrotradução e o inglês original de verdade, e
entre as duas retrotraduções entre si, nos 30 elementos comparados (os
mesmos 28 da tradução, mais 2 variantes extras testadas nos itens 8 e
10):

| Comparação | % idêntico | Similaridade média |
|---|---|---|
| Retradução 1 × Original | 6,7% | 69,6% |
| Retradução 2 × Original | 6,7% | 66,4% |
| Retradução 1 × Retradução 2 | 26,7% | 83,8% |

A concordância exata baixa contra o original é **esperada e normal** em
retrotradução — é tradução livre de um texto que ninguém dos
retradutores viu antes. A concordância entre as duas retraduções entre
si é maior (83,8%), o que faz sentido: as duas partiram do mesmo texto em
português, enquanto reconstruir literalmente um original em inglês nunca
visto é uma tarefa mais difícil por natureza.

**Cuidado ao usar o item 16 nesses dados:** a planilha-fonte rotula esse
item como "15." por engano na coluna de referência (a coluna com o texto
retraduzido em si numera corretamente como "16."). O script de análise
detecta essa duplicação automaticamente e marca a linha com um aviso no
relatório — confira manualmente antes de citar esse item específico.

## O que é publicado, e por quê

O texto completo da RPMS (título, instrução, 21 itens, nas 3 versões
traduzidas e nas 2 retraduções) é o instrumento original de Malm et al.
(2020). Redistribuir esse texto integral depende de autorização que
ainda não foi formalizada — por isso as planilhas originais **não estão
neste repositório**.

O que **é** publicado é o resultado numérico da comparação, item por
item, sem nenhuma coluna de texto:
[`dados/concordancia_traducao_por_item.csv`](https://github.com/lacerdaguilherme/rpms-ptbr/blob/main/dados/concordancia_traducao_por_item.csv) e
[`dados/concordancia_retrotraducao_por_item.csv`](https://github.com/lacerdaguilherme/rpms-ptbr/blob/main/dados/concordancia_retrotraducao_por_item.csv).
Uma % de similaridade calculada a partir do texto é dado derivado, não o
texto em si — publicá-la não redistribui o instrumento do Malm et al.

Os scripts `verificar_concordancia_traducao.py` e
`verificar_concordancia_retrotraducao.py` leem só esses CSVs e reproduzem
os percentuais acima (46,4% e 6,7%) sem depender das planilhas privadas
— é o caminho pra auditar esses dois números sem precisar de acesso ao
instrumento original.

## Leitura completa

A explicação linha por linha da implementação está em
[`estatistica/EXPLICACAO.md`](https://github.com/lacerdaguilherme/rpms-ptbr/blob/main/estatistica/EXPLICACAO.md),
seção 13.
