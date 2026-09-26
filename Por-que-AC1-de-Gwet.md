# Por que AC1 de Gwet, e não Kappa de Fleiss

🇧🇷 Português (esta página) · [🇺🇸 English](Por-que-AC1-de-Gwet-en) · [🇪🇸 Español](Por-que-AC1-de-Gwet-es)

[← Voltar para a Home](Home)

## O resultado que parecia contraditório

Ao rodar o Kappa de Fleiss nos dados do painel de especialistas (EPMR),
o resultado foi **κ = −0,050** — "pior que o acaso" — mesmo com **17 dos
21 itens** tendo concordância total entre os 4 juízes. No painel da
população-alvo (RPMS), o quadro se repete: **κ = −0,012**, com apenas 1
resposta divergente entre 84.

Isso parece um erro de cálculo. Não é. É um fenômeno conhecido e
documentado na literatura de estatística: o **paradoxo do kappa**
(Feinstein & Cicchetti, 1990).

## Por que isso acontece

O Kappa de Fleiss calcula a concordância esperada ao acaso (*Pe*) a
partir da soma dos quadrados das proporções de cada categoria de
resposta. Quando uma categoria domina muito — no nosso caso, "Sim"
aparece em cerca de 93% de todas as respostas — essa *Pe* fica
artificialmente alta, perto de 1. Como o Kappa é `(Pa − Pe) / (1 − Pe)`,
um *Pe* alto empurra o resultado final pra baixo (ou até negativo),
**mesmo que a concordância observada (*Pa*) também esteja alta**.

Em outras palavras: o Kappa está penalizando o **desbalanceamento das
respostas**, não a falta de concordância real entre os juízes.

Dois fatores dos nossos dados agravam isso:

1. **Prevalência desbalanceada.** A maioria dos itens é considerada
   adequada ("Sim") pelos juízes — o resultado *esperado e desejável*
   numa avaliação de validade de conteúdo bem-sucedida, não um problema.
2. **Amostra pequena.** 4 juízes e 21 itens é um painel pequeno;
   qualquer estatística do tipo kappa fica instável nesse tamanho, ainda
   mais quando poucas discordâncias concentram todo o "sinal" que o
   kappa usa pra calcular.

## Duas soluções, calculadas nos scripts

**1. CVI (Content Validity Index)** — Lynn (1986); Polit & Beck (2006).
Método padrão da literatura de psicometria especificamente pra esse
desenho de estudo (painel de juízes avaliando validade de conteúdo item
a item, resposta binária Sim/Não). Não usa correção por "acaso" baseada
em prevalência — só mede a proporção de juízes que concordou, item a
item e na escala como um todo. Não sofre do paradoxo do kappa. Ver
[CVI e validade de conteúdo](CVI-e-validade-de-conteudo).

**2. AC1 de Gwet (2008)** — uma estatística "tipo kappa" (também
corrigida por concordância ao acaso), mas com uma fórmula de *Pe*
diferente: em vez da soma dos quadrados das proporções por categoria, o
AC1 usa a prevalência geral de "Sim" entre todas as respostas
(`Pe = 2 × prevalência × (1 − prevalência)`). Essa fórmula cresce mais
devagar sob prevalência desbalanceada, e foi desenhada especificamente
pra não sofrer do paradoxo do kappa.

## O resultado

| Painel | Kappa de Fleiss | Alpha de Krippendorff | AC1 de Gwet | S-CVI/Ave |
|---|---|---|---|---|
| Especialistas (EPMR) | −0,050 | −0,046 | **0,895** | 0,952 |
| População-alvo (RPMS) | −0,012 | −0,008 | **0,976** | 0,988 |

Duas fórmulas matematicamente distintas do "tipo kappa" (Fleiss e
Krippendorff) convergindo para o mesmo valor negativo mostram que o
problema está na **família de estatísticas sensíveis à prevalência**, não
em uma delas isoladamente — e é justamente por isso que Kappa e Alpha
continuam sendo calculados e publicados aqui: eles são a evidência de
que escolher o AC1 não foi conveniência, foi consequência da estrutura
dos dados.

## Por que o Alpha de Krippendorff também não resolve

O Alpha de Krippendorff (1980) é o coeficiente mais **geral** entre as
medidas de concordância — funciona com número variável de avaliadores por
item, aceita dado faltante, e serve pra qualquer nível de mensuração. Mas
ele também corrige a concordância pela variância das categorias
marginais, então sofre do mesmo problema sob prevalência desbalanceada:
daí dar −0,046 e −0,008, no mesmo padrão do Kappa de Fleiss.

## Leitura completa

A explicação linha por linha da implementação (incluindo o código de
cada função) está em
[`estatistica/EXPLICACAO.md`](https://github.com/lacerdaguilherme/rpms-ptbr/blob/main/estatistica/EXPLICACAO.md),
seções 9 e 11.
