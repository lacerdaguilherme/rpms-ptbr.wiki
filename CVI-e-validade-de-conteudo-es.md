# CVI y validez de contenido

[🇧🇷 Português](CVI-e-validade-de-conteudo) · [🇺🇸 English](CVI-e-validade-de-conteudo-en) · 🇪🇸 Español (esta página)

[← Volver a Home](Home-es)

## Qué es el CVI

El **Content Validity Index** (Índice de Validez de Contenido) es el
método estándar de la literatura de psicometría para un panel de jueces
que evalúa, ítem por ítem, si cada ítem de una escala representa
adecuadamente el constructo que pretende medir (Lynn, 1986; Polit &
Beck, 2006). Se calcula en dos niveles:

- **I-CVI (a nivel de ítem)** — la proporción de jueces que aprobó ese
  ítem específico. Si 3 de 4 jueces marcaron "Sí" en un ítem, I-CVI =
  0,75.
- **S-CVI (a nivel de escala)** — agregado para toda la escala,
  calculado de dos formas:
  - **S-CVI/Ave** — el promedio aritmético de todos los I-CVI.
  - **S-CVI/UA** (*universal agreement*) — la proporción de ítems en los
    que **todos** los jueces concordaron (I-CVI = 1,00).

A diferencia del Kappa de Fleiss y el Alfa de Krippendorff (ver
[Por qué AC1 de Gwet, y no Kappa de Fleiss](Por-que-AC1-de-Gwet-es)), el
CVI no aplica ninguna corrección por concordancia esperada al azar
basada en prevalencia — por eso no sufre la paradoja del kappa.

## El criterio de Lynn (1986)

Cuanto más pequeño el panel de jueces, más alto debe ser el I-CVI para
ser estadísticamente aceptable — con pocos jueces, una sola discordancia
ya reduce bastante la probabilidad de que la concordancia no haya sido
por azar:

| Nº de jueces | I-CVI mínimo aceptable |
|---|---|
| hasta 5 | 1,00 |
| 6 a 8 | 0,83 |
| más de 8 | 0,78 |

Con los 4 jueces de este estudio, el criterio mínimo es **1,00** — es
decir, cualquier ítem con al menos un "No" ya queda marcado por debajo
del criterio.

Para el S-CVI, el criterio de aceptación usado es el de Polit, Beck &
Owen (2007): **S-CVI/Ave ≥ 0,90** y **S-CVI/UA ≥ 0,80**.

## Los valores de este estudio

**Panel de expertos (EPMR):** el I-CVI fue igual a 1,00 en 17 de los 21
ítems; los ítems 13, 15, 20 y 21 obtuvieron I-CVI = 0,75, por debajo del
criterio mínimo de 1,00 para un panel de 4 jueces. A nivel de escala:
**S-CVI/Ave = 0,952** y **S-CVI/UA = 0,810**, ambos por encima de los
criterios de aceptación.

**Panel de población objetivo (RPMS):** 20 de los 21 ítems tuvieron
I-CVI = 1,00 (unanimidad); el ítem 6 obtuvo I-CVI = 0,75. A nivel de
escala: **S-CVI/Ave = 0,988** y **S-CVI/UA = 0,952**.

| Panel | S-CVI/Ave | S-CVI/UA | Criterio (Polit, Beck & Owen, 2007) |
|---|---|---|---|
| Expertos (EPMR) | 0,952 | 0,810 | ≥ 0,90 / ≥ 0,80 |
| Población objetivo (RPMS) | 0,988 | 0,952 | ≥ 0,90 / ≥ 0,80 |

Ambos paneles quedan por encima de los dos criterios de aceptación.

## Dónde están los I-CVI por ítem

El texto del instrumento (los 21 ítems de la RPMS) es de Malm et al.
(2020) y no puede redistribuirse sin autorización — por eso los valores
individuales de I-CVI no aparecen en una tabla publicada junto al
enunciado de cada ítem. Los valores agregados (S-CVI) y la lista de
**qué** ítems quedaron por debajo del criterio (por número, sin el
texto) están en
[`estatistica/RESULTADOS_PARA_ARTIGO.md`](https://github.com/lacerdaguilherme/rpms-ptbr/blob/main/estatistica/RESULTADOS_PARA_ARTIGO.md),
sección 2.

## Comparación con el instrumento original

Malm et al. (2020), al desarrollar la versión original de la RPMS,
sometieron la escala a seis profesionales clínicos y reportaron **I-CVI
entre 0,80 y 1,00** y **S-CVI de 0,95**. Los valores de la adaptación
brasileña (0,952 y 0,988) se ubican en el mismo nivel, lo que sugiere que
la versión en portugués brasileño preservó el estándar de validez de
contenido del instrumento original.

## Lectura completa

La explicación línea por línea de la implementación
(`calcular_icvi_por_item`, `calcular_scvi_ave`, `calcular_scvi_ua`,
`icvi_minimo_aceitavel`) está en
[`estatistica/EXPLICACAO.md`](https://github.com/lacerdaguilherme/rpms-ptbr/blob/main/estatistica/EXPLICACAO.md)
(en portugués), sección 10.
