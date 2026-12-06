# IDEA VALIDATOR: estado y mejoras (v0.4)

**Fecha:** 6 de diciembre de 2026
**Estado de la skill:** borrador sin probar. El siguiente paso real es la prueba con PETCA, no más apartados.

## Qué hace hoy

1. **Entrada.** Pide idea, problema, público imaginado y estado actual. Hace hasta 3 preguntas en un solo mensaje y no busca antes de la respuesta. El público imaginado es la línea base.
2. **Búsqueda.** 3 consultas (alternativas, quejas, públicos no previstos), hasta 2 más si faltan fuentes. Sin búsqueda web, todo queda como hipótesis.
3. **Perfiles.** Hasta 5: el obvio, dos no previstos, uno que rechazaría la idea y uno que influye sin usar. Cada uno lleva etiqueta Web (con enlace), Autor o Hipótesis. Si quedan menos de 2 no previstos, abre `lentes-de-perfil.md`.
4. **Supuestos.** Los 3 más dañinos, con importancia y evidencia; el de mucha importancia y poca evidencia se prueba primero.
5. **Dictamen.** Continuar, modificar, investigar más o descartar, con confianza y qué lo cambiaría. Sin porcentajes. Continuar exige conducta o compromiso observados.
6. **Prueba.** Una sola, en una semana, con criterios numéricos de éxito y fracaso, dirigida al supuesto prioritario. `validacion.md` aporta menú de pruebas, guion de entrevista y lectura de resultados.
7. **Salida.** Menos de 600 palabras: dictamen, tabla de perfiles, supuestos y prueba. Detalle de un perfil solo si lo piden.
8. **Personalidad.** Solo con MBTI o rasgos declarados; sirve para preguntas, no cambia el dictamen.

## Qué no hace (a propósito)

Probabilidades de éxito, deducir MBTI, buscar personas concretas, catálogos extensos, scripts, base de datos, memoria entre conversaciones.

## Contradicciones halladas

| # | Contradicción | Estado |
|---|---|---|
| 1 | El alcance (doc 03) dice que se agregan archivos solo cuando una prueba lo justifique y que sin ganar al prompt simple se recorta; la skill sigue sin probar y se le agregaron apartados | Asumida por decisión del autor. Si la prueba no justifica `validacion.md` y `lentes-de-perfil.md`, se retiran |
| 2 | El doc 02 seguía describiendo como vigentes los catálogos MBTI/ocupaciones, las seis dimensiones y el informe de 9 secciones; el doc 03 solo reemplazaba 4 secciones | Corregido en el encabezado del doc 03 |
| 3 | El objetivo del Project habla de personalidad, ocupaciones y contextos sociales; la skill las tenía casi ausentes (el doc 03 descartó el catálogo ocupacional) | Resuelto sin catálogo: `lentes-de-perfil.md` usa esas variables solo para generar candidatos |
| 4 | El presupuesto cuenta "cada página abierta" dentro de las 3 consultas, pero la etiqueta Web exige una fuente consultada: con ese tope casi todo saldrá Hipótesis | **Pendiente.** Decidir tras la prueba cuántos perfiles salen como Web |
| 5 | Continuar exigía conducta observada, algo que la skill casi nunca ve en la primera evaluación; riesgo de sesgo a negar | Mitigado (acepta compromiso y es un paso, no construir todo); casos 14 y 15 lo verifican |
| 6 | El doc 03 estaba nombrado v0.2 en el Project y titulado v0.3; y hay dos copias (Project y repo) | Versión v0.4; el repo es la fuente y el Project es espejo |

## Mejoras pendientes (en orden)

1. **Correr la prueba PETCA** (`docs/04`): falta una frase del problema y confirmar si hay usuarios o refugios reales. Es la condición del doc 03 para seguir.
2. **Correr los casos 2, 8, 10, 11, 14 y 15** de `tests/casos.md`.
3. **Resolver la contradicción 4** con los datos de la prueba.
4. **Retirar lo que no gane.** Cada apartado debe mostrar un caso donde mejoró la respuesta.
5. **Medir consumo:** `SKILL.md` ronda 700 palabras siempre cargadas; las referencias solo con su disparador.

## Candidatas que no se agregaron todavía

- Comparar dos ideas entre sí.
- Guardar el análisis para retomarlo en otra conversación (hoy el usuario debe pegarlo).
- Disparadores en inglés en la descripción.

Se agregan solo si la prueba o el uso real muestran la necesidad.
