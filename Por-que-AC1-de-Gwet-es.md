# Por qué AC1 de Gwet, y no Kappa de Fleiss

[🇧🇷 Português](Por-que-AC1-de-Gwet) · [🇺🇸 English](Por-que-AC1-de-Gwet-en) · 🇪🇸 Español (esta página)

[← Volver a Home](Home-es)

## El resultado que parecía contradictorio

Al ejecutar el Kappa de Fleiss sobre los datos del panel de expertos
(EPMR), el resultado fue **κ = −0,050** — "peor que el azar" — a pesar
de que **17 de los 21 ítems** tuvieron concordancia total entre los 4
jueces. En el panel de población objetivo (RPMS) se repite el patrón:
**κ = −0,012**, con solo 1 respuesta divergente de 84.

Esto parece un error de cálculo. No lo es. Es un fenómeno conocido y
documentado en la literatura estadística: la **paradoja del kappa**
(Feinstein & Cicchetti, 1990).

## Por qué ocurre esto

El Kappa de Fleiss calcula la concordancia esperada por azar (*Pe*) a
partir de la suma de los cuadrados de las proporciones de cada categoría
de respuesta. Cuando una categoría domina mucho — en nuestro caso, "Sí"
aparece en cerca del 93% de todas las respuestas — ese *Pe* se vuelve
artificialmente alto, cercano a 1. Como el Kappa es
`(Pa − Pe) / (1 − Pe)`, un *Pe* alto empuja el resultado final hacia
abajo (incluso a negativo), **aunque la concordancia observada (*Pa*)
también sea alta**.

En otras palabras: el Kappa está penalizando el **desbalance de las
respuestas**, no la falta de concordancia real entre los jueces.

Dos factores de nuestros datos agravan esto:

1. **Prevalencia desbalanceada.** La mayoría de los ítems son
   considerados adecuados ("Sí") por los jueces — el resultado
   *esperado y deseable* de una evaluación de validez de contenido
   exitosa, no un problema.
2. **Muestra pequeña.** 4 jueces y 21 ítems es un panel pequeño;
   cualquier estadístico de tipo kappa se vuelve inestable en ese
   tamaño, más aún cuando pocas discordancias concentran toda la
   "señal" que el kappa usa para calcular.

## Dos soluciones, calculadas en los scripts

**1. CVI (Content Validity Index)** — Lynn (1986); Polit & Beck (2006).
Método estándar de la literatura de psicometría específicamente para
este diseño de estudio (panel de jueces evaluando validez de contenido
ítem por ítem, con respuesta binaria Sí/No). No aplica ninguna
corrección por azar basada en prevalencia — solo mide la proporción de
jueces que concordó, ítem por ítem y en la escala completa. No sufre la
paradoja del kappa. Ver
[CVI y validez de contenido](CVI-e-validade-de-conteudo-es).

**2. AC1 de Gwet (2008)** — un estadístico "tipo kappa" (también
corregido por concordancia al azar), pero con una fórmula de *Pe*
diferente: en vez de la suma de los cuadrados de las proporciones por
categoría, el AC1 usa la prevalencia general de "Sí" entre todas las
respuestas (`Pe = 2 × prevalencia × (1 − prevalencia)`). Esta fórmula
crece más lentamente bajo prevalencia desbalanceada, y fue diseñada
específicamente para no sufrir la paradoja del kappa.

## El resultado

| Panel | Kappa de Fleiss | Alfa de Krippendorff | AC1 de Gwet | S-CVI/Ave |
|---|---|---|---|---|
| Expertos (EPMR) | −0,050 | −0,046 | **0,895** | 0,952 |
| Población objetivo (RPMS) | −0,012 | −0,008 | **0,976** | 0,988 |

Dos fórmulas matemáticamente distintas de tipo kappa (Fleiss y
Krippendorff) que convergen en el mismo valor negativo muestran que el
problema está en la **familia de estadísticos sensibles a la
prevalencia**, no en uno de ellos aislado — y es justamente por eso que
Kappa y Alfa se siguen calculando y publicando aquí: son la evidencia de
que elegir el AC1 no fue conveniencia, sino consecuencia de la
estructura de los datos.

## Por qué el Alfa de Krippendorff tampoco lo resuelve

El Alfa de Krippendorff (1980) es el coeficiente más **general** entre
las medidas de concordancia — funciona con número variable de
evaluadores por ítem, acepta datos faltantes, y sirve para cualquier
nivel de medición. Pero también corrige la concordancia por la varianza
de las categorías marginales, así que sufre el mismo problema bajo
prevalencia desbalanceada: de ahí −0,046 y −0,008, en el mismo patrón
que el Kappa de Fleiss.

## Lectura completa

La explicación línea por línea de la implementación (incluyendo el
código de cada función) está en
[`estatistica/EXPLICACAO.md`](https://github.com/lacerdaguilherme/rpms-ptbr/blob/main/estatistica/EXPLICACAO.md)
(en portugués), secciones 9 y 11.
