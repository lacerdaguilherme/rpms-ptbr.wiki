[🇧🇷 Português](Home) · [🇺🇸 English](Home-en) · 🇪🇸 Español (esta página)

# RPMS-PT/BR — wiki

Esta wiki explica **por qué** se eligió cada método estadístico de este
repositorio y **cómo** interpretar los resultados — el [README](https://github.com/lacerdaguilherme/rpms-ptbr#readme)
ya cubre **cómo ejecutar** los scripts; aquí el foco es el razonamiento
metodológico detrás de cada número, para quien quiera entenderlo sin
tener que leer el código línea por línea.

Fuente completa de todo esto:
[`estatistica/EXPLICACAO.md`](https://github.com/lacerdaguilherme/rpms-ptbr/blob/main/estatistica/EXPLICACAO.md)
(explicación línea por línea de cada script, en portugués) y
[`estatistica/RESULTADOS_PARA_ARTIGO.md`](https://github.com/lacerdaguilherme/rpms-ptbr/blob/main/estatistica/RESULTADOS_PARA_ARTIGO.md)
(texto y tablas listos, con los valores reales).

## Páginas

- **[Por qué AC1 de Gwet, y no Kappa de Fleiss](Por-que-AC1-de-Gwet-es)** —
  la paradoja del kappa, por qué dos coeficientes dieron valor negativo
  a pesar de la alta concordancia, y por qué eso no es un error.
- **[CVI y validez de contenido](CVI-e-validade-de-conteudo-es)** — qué
  son el I-CVI/S-CVI, el criterio de Lynn (1986) para paneles pequeños, y
  los valores por ítem.
- **[Concordancia de traducción y retrotraducción](Concordancia-de-traducao-e-retrotraducao-es)** —
  cómo se calculó el % de concordancia entre versiones traducidas, qué
  mide (y qué **no** mide), y por qué el texto del instrumento no está
  publicado.
- **[Cómo se codificaron las respuestas](Como-as-respostas-foram-codificadas-es)** —
  la regla "Sí + sugerencia de mejora = concordancia" vs. "Sí + objeción
  por una falla = discordancia", y la historia de la corrección de esa
  regla.
- **[Referencias](Referencias-es)** — lista completa en APA 7.

## Resultado que deberías obtener

| Panel | Ítems | Evaluadores | AC1 de Gwet | S-CVI/Ave | S-CVI/UA |
|---|---|---|---|---|---|
| Jueces expertos | 21 | 4 | 0,895 | 0,952 | 0,810 |
| Población objetivo | 21 | 4 | 0,976 | 0,988 | 0,952 |

Para reproducir esto en tu máquina, ver la sección "Cómo ejecutar" del
[README](https://github.com/lacerdaguilherme/rpms-ptbr#readme).
