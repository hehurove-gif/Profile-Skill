# IDEA VALIDATOR: alcance v0.4

**Fecha:** 6 de diciembre de 2026 (v0.3: 3 de diciembre de 2026)
**Estado:** delimitado; borrador de la skill con 3 referencias, sin probar
**Reemplaza:** el alcance del MVP del documento 02 (secciones 5, 8, 12 y 13). Del documento 02 siguen vigentes solo los objetivos y los principios de evidencia (secciones 3, 4 y 11); el modelo de personas (7), el sistema de seis dimensiones (10) y los criterios de aceptación (15) quedan sustituidos por este documento y por `tests/casos.md`.

**Cambios en v0.4:** se agregan `validacion.md` (escalera de evidencia, menú de pruebas, guion de entrevista y lectura de resultados) y `lentes-de-perfil.md` (ocupación, rol, contexto y momento de vida para hallar perfiles no previstos). Se añade privacidad a `personalidad.md` y casos de prueba en `tests/casos.md`. Estas referencias se agregaron antes de correr la prueba, por decisión del autor; si la prueba no las justifica, se retiran.

## 1. Definición

Skill de uso propio en claude.ai que, ante una idea, muestra perfiles de personas que el desarrollador no está considerando, cuestiona sus supuestos y entrega una decisión clara con la siguiente prueba.

## 2. Decisiones tomadas

| Tema | Decisión |
|---|---|
| Usuario de la v1 | El propio autor |
| Entorno | claude.ai (se sube como ZIP; requiere ejecución de código activada) |
| Núcleo | Un solo flujo, con más peso en descubrir perfiles y su ajuste con la idea |
| Entrada incompleta | Hasta 3 preguntas antes de buscar |
| Origen de perfiles | Evidencia pública de la web y personas que el autor describa |
| Perfiles por análisis | Hasta 5 |
| Búsquedas | 3 por defecto; hasta 2 más si faltan fuentes; tope de 5 |
| Perfiles sin fuente | Se entregan marcados como hipótesis |
| Formato | Tabla resumen; el detalle de un perfil solo si se pide |
| MBTI y adjetivos | Opcionales, solo si la persona los declaró |
| Caso de prueba | PETCA / Dopta |
| Criterio de éxito | Una decisión clara |

## 3. Reglas

- **Evidencia:** cada perfil se etiqueta como `evidencia web`, `descrito por el autor` o `hipótesis`. Está prohibido rellenar fuentes.
- **Dictamen (propuesta):** siempre uno solo (continuar, modificar, investigar más o descartar), con nivel de confianza, qué lo cambiaría y la siguiente prueba. «Investigar más» sin prueba concreta no es válido.
- **Privacidad:** se describen tipos de persona. No se busca a individuos.

## 4. Flujo único

1. **Entrada:** idea, problema, público que el autor imagina y estado actual. Si falta algo, hasta 3 preguntas.
2. **Búsqueda:** alternativas, quejas y públicos no previstos. Dos más solo si faltan fuentes.
3. **Perfiles:** el obvio, dos inesperados, uno que rechazaría la idea y uno que influye sin ser usuario (paga, recomienda o se beneficia).
4. **Crítica:** los 3 supuestos más peligrosos.
5. **Dictamen y prueba:** una prueba con criterio de éxito y de fracaso.
6. **Detalle bajo demanda:** situación, progreso que busca, motivos de uso y de rechazo, y una pregunta para confirmarlo.

## 5. Salida

1. Dictamen.
2. Tabla: perfil, por qué la usaría, por qué no, evidencia.
3. Tres supuestos peligrosos.
4. Siguiente prueba.

Meta propuesta: menos de 600 palabras sin contar el detalle bajo demanda.

## 6. Archivos

```text
idea-validator/
├── SKILL.md
└── references/
    ├── personalidad.md      # solo si hay MBTI o rasgos declarados
    ├── lentes-de-perfil.md  # solo si quedan menos de 2 perfiles no previstos
    └── validacion.md        # solo si la prueba son entrevistas, piden guion o traen resultados
```

Fuera de la skill: `tests/casos.md` (casos de prueba) y `dist/` (ZIP para subir).

Regla: cada referencia se abre solo con su disparador. Se agregan más archivos solo cuando una prueba muestre que hacen falta.

## 7. Fuera de la v1

Cinco motores separados, catálogo ocupacional detallado (los lentes de perfil son una lista breve de preguntas, no un catálogo), puntuación en seis dimensiones, workflows, plantillas múltiples, scripts, base de datos y perfiles simulados presentados como reales.

## 8. Prueba antes de dar por buena la skill

1. El autor anota primero qué públicos ya considera para PETCA / Dopta. **Hecho:** ver el documento 04.
2. Se analiza PETCA con un prompt simple, sin la skill.
3. Se analiza con la skill, en una conversación nueva.
4. Se comparan: claridad de la decisión, perfiles no anotados en el paso 1, fuentes que sí respaldan lo dicho y consumo.

Si la skill no supera al prompt simple, se simplifica o no se construye.

## 9. Referencias públicas para no partir de cero

| Referencia | Qué aprovechar | Licencia |
|---|---|---|
| https://github.com/mohitagw15856/pm-claude-skills (startup-idea-validator) | Riesgos fatales, prueba barata, veredicto | MIT |
| https://claudeskills.info/skills/buildgreatproducts/builder-os/idea-validator/ | No inventar datos de mercado; probar conducta actual | MIT según la ficha |
| https://github.com/ferdinandobons/startup-skill | Retomar trabajo interrumpido; su README advierte consumo alto | MIT |

## 10. Siguiente paso

Correr las dos pruebas del documento 04 y ajustar o recortar la skill según el resultado.
