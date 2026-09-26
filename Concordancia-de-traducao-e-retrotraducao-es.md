# Concordancia de traducción y retrotraducción

[🇧🇷 Português](Concordancia-de-traducao-e-retrotraducao) · [🇺🇸 English](Concordancia-de-traducao-e-retrotraducao-en) · 🇪🇸 Español (esta página)

[← Volver a Home](Home-es)

## Por qué este método es diferente de los demás

El Kappa de Fleiss, el CVI, el AC1 de Gwet y el Alfa de Krippendorff (ver
[Por qué AC1 de Gwet, y no Kappa de Fleiss](Por-que-AC1-de-Gwet-es))
miden concordancia entre **jueces que evalúan ítems** — cada evaluación
es un "Sí" o "No" categórico. La traducción y la retrotraducción no
tienen ninguna evaluación categórica: lo que existe son **varias
versiones de texto libre** del mismo ítem, traducido por personas
distintas.

No existe un coeficiente psicométrico estándar de oro para "porcentaje
de concordancia entre textos libres". Por eso se usaron dos indicadores
complementarios:

1. **% de concordancia exacta** — después de normalizar (mayúsculas/
   minúsculas, espacio extra, numeración del ítem), ¿la versión A es
   *exactamente igual* a la versión B? Es estricto: cambiar una sola
   palabra ya cuenta como "diferente".
2. **% de similitud textual** — vía `difflib.SequenceMatcher` (biblioteca
   estándar de Python), un porcentaje de 0 a 100% de cuánto se parecen
   dos cadenas de texto, incluso cuando no son idénticas. Más
   informativo para traducción libre, donde reformular con otras
   palabras (sin cambiar el sentido) es normal y esperado.

**Limitación importante:** ninguna de las dos métricas evalúa
**sentido** — solo texto literal. Dos traducciones pueden usar palabras
completamente distintas y preservar el significado perfectamente; en ese
caso el % de concordancia sale bajo aunque la traducción sea correcta.
Usa el % como indicio de qué ítems merecen una segunda lectura humana,
no como veredicto automático de calidad.

## Traducción (3 versiones comparadas)

Comparación entre la traducción lega, la traducción experta y la síntesis
final del equipo, en los 28 elementos del instrumento (título,
instrucción, 5 opciones de respuesta, 21 ítems):

| Comparación | % idéntico | Similitud promedio |
|---|---|---|
| Lega × Experta | 75,0% | 99,1% |
| Lega × Equipo | 46,4% | 91,6% |
| Experta × Equipo | 60,7% | 92,3% |
| Las 3 versiones idénticas | 46,4% | — |

Similitud promedio general (los 3 pares juntos): **94,3%**.

La versión final del equipo generalmente nace de una discusión sobre las
otras dos (no es una traducción independiente) — por eso lega×experta es
la comparación "más pura" entre dos traductores reales.

## Retrotraducción (2 retraductores × original en inglés)

Comparación entre cada retrotraducción y el inglés original real, y
entre las dos retrotraducciones entre sí, en los 30 elementos comparados
(los mismos 28 de la traducción, más 2 variantes extra probadas en los
ítems 8 y 10):

| Comparación | % idéntico | Similitud promedio |
|---|---|---|
| Retraducción 1 × Original | 6,7% | 69,6% |
| Retraducción 2 × Original | 6,7% | 66,4% |
| Retraducción 1 × Retraducción 2 | 26,7% | 83,8% |

La baja concordancia exacta contra el original es **esperada y normal**
en retrotraducción — es traducción libre de un texto que ninguno de los
retraductores había visto antes. La concordancia entre las dos
retrotraducciones entre sí es mayor (83,8%), lo cual tiene sentido: las
dos partieron del mismo texto en portugués, mientras que reconstruir
literalmente un original en inglés nunca visto es una tarea
inherentemente más difícil.

**Cuidado al usar el ítem 16 en estos datos:** la planilla fuente
etiqueta este ítem como "15." por error en la columna de referencia (la
columna con el texto retraducido en sí lo numera correctamente como
"16."). El script de análisis detecta esta duplicación automáticamente y
marca la fila con una advertencia en el informe — verifica manualmente
antes de citar este ítem específico.

## Qué se publica, y por qué

El texto completo de la RPMS (título, instrucción, 21 ítems, en las 3
versiones traducidas y en las 2 retrotraducciones) es el instrumento
original de Malm et al. (2020). Redistribuir ese texto íntegro depende
de una autorización que todavía no ha sido formalizada — por eso las
planillas originales **no están en este repositorio**.

Lo que **sí** se publica es el resultado numérico de la comparación,
ítem por ítem, sin ninguna columna de texto:
[`dados/concordancia_traducao_por_item.csv`](https://github.com/lacerdaguilherme/rpms-ptbr/blob/main/dados/concordancia_traducao_por_item.csv) y
[`dados/concordancia_retrotraducao_por_item.csv`](https://github.com/lacerdaguilherme/rpms-ptbr/blob/main/dados/concordancia_retrotraducao_por_item.csv).
Un porcentaje de similitud calculado a partir del texto es un dato
derivado, no el texto en sí — publicarlo no redistribuye el instrumento
de Malm et al.

Los scripts `verificar_concordancia_traducao.py` y
`verificar_concordancia_retrotraducao.py` leen solo esos CSV y
reproducen los porcentajes de arriba (46,4% y 6,7%) sin depender de las
planillas privadas — es el camino para auditar esos dos números sin
necesitar acceso al instrumento original.

## Lectura completa

La explicación línea por línea de la implementación está en
[`estatistica/EXPLICACAO.md`](https://github.com/lacerdaguilherme/rpms-ptbr/blob/main/estatistica/EXPLICACAO.md)
(en portugués), sección 13.
