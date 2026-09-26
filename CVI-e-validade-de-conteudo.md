# CVI e validade de conteúdo

🇧🇷 Português (esta página) · [🇺🇸 English](CVI-e-validade-de-conteudo-en) · [🇪🇸 Español](CVI-e-validade-de-conteudo-es)

[← Voltar para a Home](Home)

## O que é o CVI

O **Content Validity Index** (Índice de Validade de Conteúdo) é o método
padrão da literatura de psicometria pra um painel de juízes avaliando,
item a item, se cada item de uma escala representa adequadamente o
construto que ela pretende medir (Lynn, 1986; Polit & Beck, 2006). É
calculado em dois níveis:

- **I-CVI (item-level)** — a proporção de juízes que aprovou aquele item
  específico. Se 3 dos 4 juízes marcaram "Sim" num item, I-CVI = 0,75.
- **S-CVI (scale-level)** — agregado pra escala inteira, calculado de
  duas formas:
  - **S-CVI/Ave** — a média aritmética de todos os I-CVI.
  - **S-CVI/UA** (*universal agreement*) — a proporção de itens em que
    **todos** os juízes concordaram (I-CVI = 1,00).

Diferente do Kappa de Fleiss e do Alpha de Krippendorff (ver
[Por que AC1 de Gwet, e não Kappa de Fleiss](Por-que-AC1-de-Gwet)), o CVI
não aplica nenhuma correção por concordância esperada ao acaso baseada em
prevalência — por isso não sofre do paradoxo do kappa.

## O critério de Lynn (1986)

Quanto menor o painel de juízes, mais alto precisa ser o I-CVI pra ser
estatisticamente aceitável — com poucos juízes, uma única discordância
já derruba bastante a chance de a concordância não ter sido por acaso:

| Nº de juízes | I-CVI mínimo aceitável |
|---|---|
| até 5 | 1,00 |
| 6 a 8 | 0,83 |
| mais de 8 | 0,78 |

Com os 4 juízes deste estudo, o critério mínimo é **1,00** — ou seja,
qualquer item com pelo menos um "Não" já fica marcado como abaixo do
critério.

Pra S-CVI, o critério de aceitação usado é o de Polit, Beck & Owen
(2007): **S-CVI/Ave ≥ 0,90** e **S-CVI/UA ≥ 0,80**.

## Os valores deste estudo

**Painel de especialistas (EPMR):** o I-CVI foi igual a 1,00 em 17 dos
21 itens; os itens 13, 15, 20 e 21 obtiveram I-CVI = 0,75, abaixo do
critério mínimo de 1,00 pra um painel de 4 juízes. Em nível de escala:
**S-CVI/Ave = 0,952** e **S-CVI/UA = 0,810**, ambos acima dos critérios
de aceitação.

**Painel da população-alvo (RPMS):** 20 dos 21 itens tiveram I-CVI =
1,00 (unanimidade); o item 6 obteve I-CVI = 0,75. Em nível de escala:
**S-CVI/Ave = 0,988** e **S-CVI/UA = 0,952**.

| Painel | S-CVI/Ave | S-CVI/UA | Critério (Polit, Beck & Owen, 2007) |
|---|---|---|---|
| Especialistas (EPMR) | 0,952 | 0,810 | ≥ 0,90 / ≥ 0,80 |
| População-alvo (RPMS) | 0,988 | 0,952 | ≥ 0,90 / ≥ 0,80 |

Os dois painéis ficam acima dos dois critérios de aceitação.

## Onde estão os I-CVI por item

O texto do instrumento (os 21 itens da RPMS) é de Malm et al. (2020) e
não pode ser redistribuído sem autorização — por isso os I-CVI
individuais não aparecem em uma tabela publicada item a item com o
enunciado ao lado. Os valores agregados (S-CVI) e a lista de **quais**
itens ficaram abaixo do critério (por número, sem o texto) estão em
[`estatistica/RESULTADOS_PARA_ARTIGO.md`](https://github.com/lacerdaguilherme/rpms-ptbr/blob/main/estatistica/RESULTADOS_PARA_ARTIGO.md),
seção 2.

## Comparação com o instrumento original

Malm et al. (2020), ao desenvolver a versão original da RPMS, submeteram
a escala a seis profissionais clínicos e reportaram **I-CVI entre 0,80 e
1,00** e **S-CVI de 0,95**. Os valores da adaptação brasileira (0,952 e
0,988) se situam no mesmo patamar, o que sugere que a versão em
português brasileiro preservou o padrão de validade de conteúdo do
instrumento original.

## Leitura completa

A explicação linha por linha da implementação (`calcular_icvi_por_item`,
`calcular_scvi_ave`, `calcular_scvi_ua`, `icvi_minimo_aceitavel`) está em
[`estatistica/EXPLICACAO.md`](https://github.com/lacerdaguilherme/rpms-ptbr/blob/main/estatistica/EXPLICACAO.md),
seção 10.
