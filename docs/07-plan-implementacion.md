# IDEA VALIDATOR: plan de implementación

**Fecha:** 6 de diciembre de 2026
**Origen:** `docs/06-analisis-skills-similares.md` (cambios A a E) y `docs/05-estado-y-mejoras.md`.
**Regla:** commit y push al cerrar cada fase; el ZIP de `dist/` se regenera cuando cambia la skill.

## Fases

| Fase | Qué | Archivos | Cierre | Estado |
|---|---|---|---|---|
| 1 | A pre-mortem por supuesto; B antipatrones; C intentos fallidos en la búsqueda 1; D fuente y año, y cobertura | `SKILL.md` | Cada cambio visible en SKILL.md (790 palabras tras la fase 1) | Hecha |
| 2 | E ficha para retomar: dictamen, confianza, prueba con criterios y fecha; `validacion.md` la usa al leer resultados | `SKILL.md`, `validacion.md`, `tests/casos.md`, ZIP | Los casos 15 y 16 se resuelven con la ficha. SKILL.md llegó a 818 palabras (tope fijado: 850); si la fase 5 no justifica algún apartado, se recorta | Hecha |
| 3 | Prueba con PETCA, con y sin skill | `docs/04`, `tests/casos.md` (registro) | Tabla de comparación llena | Pendiente: requiere al autor (2 datos del prompt y correr los chats) |
| 4 | Casos 2, 8, 10, 11, 14 y 15 | `tests/casos.md` | Cada caso con pasa o falla y qué cambiar | Pendiente: requiere al autor |
| 5 | Decidir con datos: presupuesto de búsqueda (contradicción 4 de `docs/05`) y qué referencias se retiran | `SKILL.md`, `docs/03`, `docs/05` | Cada apartado muestra un caso donde mejoró la respuesta | Pendiente |
| 6 | Confirmar el diferenciador: ¿supera a un prompt simple en 2, 8, 10 y 11? | `docs/06`, README | Diferenciador confirmado o recortado | Pendiente |

## No se implementa

Puntuaciones sin rúbrica, flujos largos, archivos de estado, personas sintéticas, tamaño de mercado, comparar ideas y disparadores en inglés (hasta que el uso real los pida).

## Criterio de parada

Si la fase 6 falla, se recorta la skill en lugar de añadir apartados.
