🇧🇷 Português (esta página) · [🇺🇸 English](Home-en) · [🇪🇸 Español](Home-es)

# RPMS-PT/BR — wiki

Esta wiki explica **por quê** cada método estatístico deste repositório
foi escolhido e **como** interpretar os resultados — o [README](https://github.com/lacerdaguilherme/rpms-ptbr#readme)
já cobre **como rodar** os scripts; aqui o foco é o raciocínio
metodológico por trás de cada número, pra quem quer entender sem
precisar ler o código linha a linha.

Fonte completa de tudo aqui: [`estatistica/EXPLICACAO.md`](https://github.com/lacerdaguilherme/rpms-ptbr/blob/main/estatistica/EXPLICACAO.md)
(explicação linha por linha de cada script) e
[`estatistica/RESULTADOS_PARA_ARTIGO.md`](https://github.com/lacerdaguilherme/rpms-ptbr/blob/main/estatistica/RESULTADOS_PARA_ARTIGO.md)
(texto e tabelas prontos, com os valores reais).

## Páginas

- **[Por que AC1 de Gwet, e não Kappa de Fleiss](Por-que-AC1-de-Gwet)** — o
  paradoxo do kappa, por que dois coeficientes deram valor negativo
  mesmo com concordância alta, e por que isso não é um bug.
- **[CVI e validade de conteúdo](CVI-e-validade-de-conteudo)** — o que é
  I-CVI/S-CVI, o critério de Lynn (1986) pra painéis pequenos, e os
  valores por item.
- **[Concordância de tradução e retrotradução](Concordancia-de-traducao-e-retrotraducao)** —
  como a % de concordância entre versões traduzidas foi calculada, o que
  ela mede (e o que ela **não** mede), e por que o texto do instrumento
  não está publicado.
- **[Como as respostas foram codificadas](Como-as-respostas-foram-codificadas)** —
  a regra "Sim + sugestão de melhoria = concordância" vs. "Sim + ressalva
  de falha = discordância", e o histórico da correção dessa regra.
- **[Referências](Referencias)** — lista completa em APA 7.

## Resultado que você deve obter

| Painel | Itens | Avaliadores | AC1 de Gwet | S-CVI/Ave | S-CVI/UA |
|---|---|---|---|---|---|
| Juízes especialistas | 21 | 4 | 0,895 | 0,952 | 0,810 |
| População-alvo | 21 | 4 | 0,976 | 0,988 | 0,952 |

Pra reproduzir isso na sua máquina, ver a seção "Como rodar" do
[README](https://github.com/lacerdaguilherme/rpms-ptbr#readme).
