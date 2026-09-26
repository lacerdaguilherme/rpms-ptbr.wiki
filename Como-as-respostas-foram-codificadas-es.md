# Cómo se codificaron las respuestas

[🇧🇷 Português](Como-as-respostas-foram-codificadas) · [🇺🇸 English](Como-as-respostas-foram-codificadas-en) · 🇪🇸 Español (esta página)

[← Volver a Home](Home-es)

Este es el punto metodológico que más importa para quien vaya a
reanalizar los datos, y está abierto a inspección.

## El campo libre junto a la respuesta binaria

La planilla original tiene, junto a la respuesta binaria (Sí/No), un
campo libre donde el evaluador podía escribir un comentario. En nueve
casos del panel de expertos y uno del panel de población objetivo,
alguien escribió algo ahí. Esas anotaciones **no son todas de la misma
naturaleza**:

- **Sugerencia de mejora de un ítem que el evaluador aprobó.** Del tipo
  "tal vez cambiar 'estatus social' por 'condiciones sociales'" u
  "Obs.: mencionar el acento". El evaluador no objeta el ítem, propone
  mejorarlo. **Cuenta como concordancia**, porque eso fue lo que
  respondió (marcó "Sí").
- **Objeción que señala una falla en el ítem tal como está redactado.**
  Ocurre una única vez en todo el estudio: en el ítem 6 del panel de
  población objetivo, la evaluadora registró que la palabra
  "deslocamento" ("desplazamiento/traslado") no es comprendida por la
  mayoría de los extranjeros. **Cuenta como discordancia**, porque el
  ítem no cumplió su función de comunicación con esa respondiente, aun
  habiendo recibido la marca "Sí".

## Dónde está declarada esta decisión

No escondida en la lógica interna del script — declarada explícitamente
al inicio de cada uno, en una constante:

```python
# en los scripts del panel de expertos (EPMR)
ITENS_COM_RESSALVA_RECLASSIFICADA = frozenset()

# en los scripts del panel de población objetivo (RPMS)
ITENS_COM_RESSALVA_RECLASSIFICADA = frozenset({6})
```

## Puedes probar el efecto de esta decisión

Como los CSV publicados (`dados/avaliacao_epmr.csv`,
`dados/avaliacao_rpms.csv`) incluyen la columna `tem_ressalva`, basta con
cambiar la constante de arriba y ejecutar de nuevo:

| Configuración | Expertos (EPMR) | Población objetivo (RPMS) |
|---|---|---|
| `frozenset()` (sin reclasificación) | AC1 = 0,895 | AC1 indefinido (unanimidad: Pa = 1, Pe = 0) |
| `frozenset({6})` (solo el ítem 6 del RPMS) | AC1 = 0,895 | AC1 = 0,976 |
| toda objeción reclasificada | AC1 = 0,735 | AC1 = 0,976 |

## Historia de la corrección (por qué importa la tercera fila)

La tercera fila de arriba **no es hipotética** — fue la regla que
realmente estuvo vigente entre el 21/08 y el 11/09/2026. La
implementación original generalizó la decisión de la orientadora (tomada
sobre el caso específico del ítem 6 del RPMS) a **cualquier** campo
libre completado, lo que afectó otros 5 casos en el panel de expertos
(ítems 4, 5, 8, 10 y 17) y bajó el AC1 del EPMR de 0,895 a 0,735 —
divergiendo del número ya presentado en el póster.

Una auditoría celda por celda el 11/09/2026 mostró que esos 5 casos son
de naturaleza distinta al ítem 6: son **sugerencias de mejora en ítems ya
aprobados** ("tal vez cambiar estatus social por condiciones sociales",
"Obs.: mencionar el acento"...), no señalamientos de una falla en el
ítem tal como está redactado. La orientadora confirmó que la decisión
del 21/08 aplicaba solo al caso específico del ítem 6. Los scripts fueron
corregidos: la reclasificación pasó a ser explícita y nombrada por ítem
(`ITENS_COM_RESSALVA_RECLASSIFICADA`), en vez de dispararse
automáticamente ante cualquier justificación completada. Con eso, los
números volvieron a coincidir con los del póster.

## Lectura completa

La auditoría celda por celda completa, incluyendo el texto de cada una
de las 10 objeciones involucradas, está en
[`estatistica/EXPLICACAO.md`](https://github.com/lacerdaguilherme/rpms-ptbr/blob/main/estatistica/EXPLICACAO.md)
(en portugués), secciones 14 y 16.
