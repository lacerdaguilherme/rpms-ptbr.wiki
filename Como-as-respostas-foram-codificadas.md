# Como as respostas foram codificadas

🇧🇷 Português (esta página) · [🇺🇸 English](Como-as-respostas-foram-codificadas-en) · [🇪🇸 Español](Como-as-respostas-foram-codificadas-es)

[← Voltar para a Home](Home)

Este é o ponto metodológico que mais importa pra quem for reanalisar os
dados, e está aberto à inspeção.

## O campo livre ao lado da resposta binária

A planilha original tem, ao lado da resposta binária (Sim/Não), um campo
livre onde o avaliador podia escrever um comentário. Em nove casos no
painel de especialistas e um no painel da população-alvo, alguém
escreveu algo ali. Essas anotações **não são todas da mesma natureza**:

- **Sugestão de aprimoramento de um item que o avaliador aprovou.** Do
  tipo "talvez trocar 'status social' por 'condições sociais'" ou "Obs:
  falar sobre sotaque". O avaliador não contesta o item, propõe
  melhorá-lo. **Conta como concordância**, porque foi isso que ele
  respondeu (marcou "Sim").
- **Ressalva que aponta falha no item como está redigido.** Acontece uma
  única vez em todo o estudo: no item 6 do painel da população-alvo, a
  avaliadora registrou que a palavra "deslocamento" não é compreendida
  pela maioria dos estrangeiros. **Conta como discordância**, porque o
  item não cumpriu sua função de comunicação com aquela respondente,
  mesmo tendo recebido marcação "Sim".

## Onde essa decisão está declarada

Não escondida na lógica interna do script — declarada de forma explícita
no topo de cada um, numa constante:

```python
# nos scripts do painel de especialistas (EPMR)
ITENS_COM_RESSALVA_RECLASSIFICADA = frozenset()

# nos scripts do painel da população-alvo (RPMS)
ITENS_COM_RESSALVA_RECLASSIFICADA = frozenset({6})
```

## Você pode testar o efeito dessa escolha

Como os CSVs publicados (`dados/avaliacao_epmr.csv`,
`dados/avaliacao_rpms.csv`) trazem a coluna `tem_ressalva`, basta alterar
a constante acima e rodar de novo:

| Configuração | Especialistas (EPMR) | População-alvo (RPMS) |
|---|---|---|
| `frozenset()` (nenhuma reclassificação) | AC1 = 0,895 | AC1 indefinido (unanimidade: Pa = 1, Pe = 0) |
| `frozenset({6})` (só o item 6 do RPMS) | AC1 = 0,895 | AC1 = 0,976 |
| toda ressalva reclassificada | AC1 = 0,735 | AC1 = 0,976 |

## Histórico da correção (por que a terceira linha importa)

A terceira linha da tabela acima **não é hipotética** — foi a regra que
realmente vigorou entre 21/08 e 11/09/2026. A implementação original
generalizou a decisão da orientadora (tomada em cima do caso específico
do item 6 do RPMS) para **qualquer** célula preenchida no campo livre,
o que atingiu outros 5 casos no painel de especialistas (itens 4, 5, 8,
10 e 17) e derrubou o AC1 do EPMR de 0,895 para 0,735 — divergindo do
número já apresentado no pôster.

Uma auditoria célula a célula em 11/09/2026 mostrou que esses 5 casos são
de natureza diferente do item 6: são **sugestões de aprimoramento em
itens já aprovados** ("talvez trocar status social por condições
sociais", "Obs: falar sobre sotaque"...), não apontamentos de falha no
item como redigido. A orientadora confirmou que a decisão de 21/08 valia
só pro caso específico do item 6. Os scripts foram corrigidos: a
reclassificação passou a ser explícita e nomeada por item
(`ITENS_COM_RESSALVA_RECLASSIFICADA`), em vez de disparar automaticamente
em qualquer justificativa preenchida. Com isso, os números voltaram a
bater com os do pôster.

## Leitura completa

A auditoria célula a célula completa, incluindo o texto de cada uma das
10 ressalvas envolvidas, está em
[`estatistica/EXPLICACAO.md`](https://github.com/lacerdaguilherme/rpms-ptbr/blob/main/estatistica/EXPLICACAO.md),
seções 14 e 16.
