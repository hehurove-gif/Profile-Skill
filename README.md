# Profile Skill: IDEA VALIDATOR

Skill de Claude que evalúa una idea o proyecto: busca perfiles de personas que el creador no está considerando, cuestiona sus supuestos y entrega un dictamen con la siguiente prueba.

> **Estado:** borrador v0.4, sin probar. Casos de prueba en [`tests/casos.md`](tests/casos.md).

## Instalación en claude.ai

1. Activa la ejecución de código.
2. En *Customize > Skills*, elige subir una skill.
3. Carga [`dist/idea-validator.zip`](dist/idea-validator.zip).

El ZIP se genera a partir de `idea-validator/`. Si cambias la skill, vuelve a crearlo:

```bash
zip -r dist/idea-validator.zip idea-validator
```

## Cómo funciona

1. Hace hasta 3 preguntas si falta información.
2. Usa normalmente 3 consultas web, con un máximo de 5.
3. Entrega hasta 5 perfiles marcados como web, autor o hipótesis.
4. Señala 3 supuestos peligrosos y marca cuál probar primero (mucha importancia, poca evidencia).
5. Dictamina (continuar, modificar, investigar más o descartar) y propone una prueba que ataque ese supuesto.
6. Si traes los resultados de la prueba, los compara con los criterios fijados y actualiza el dictamen.

Las referencias se abren solo cuando hacen falta:

| Archivo | Se lee cuando |
|---|---|
| `references/lentes-de-perfil.md` | Quedan menos de 2 perfiles no previstos o preguntas "¿a quién más?" |
| `references/validacion.md` | La prueba son entrevistas, piden el guion o traen resultados |
| `references/personalidad.md` | Declaras un MBTI o rasgos de una persona concreta |

## Contenido

| Ruta | Qué es |
|---|---|
| [`idea-validator/`](idea-validator/) | La skill |
| [`tests/casos.md`](tests/casos.md) | Casos de prueba y registro de resultados |
| [`dist/`](dist/) | ZIP para subir a claude.ai |
| [`docs/01-investigacion-claude-skills-y-modelos.md`](docs/01-investigacion-claude-skills-y-modelos.md) | Investigación base |
| [`docs/02-delimitacion-idea-validator.md`](docs/02-delimitacion-idea-validator.md) | Delimitación inicial v0.1 |
| [`docs/03-alcance.md`](docs/03-alcance.md) | Alcance vigente v0.4 |
| [`docs/04-prueba-petca.md`](docs/04-prueba-petca.md) | Plan de prueba con PETCA |
| [`docs/05-estado-y-mejoras.md`](docs/05-estado-y-mejoras.md) | Qué hace hoy, contradicciones halladas y mejoras pendientes |
| [`docs/06-analisis-skills-similares.md`](docs/06-analisis-skills-similares.md) | Skills públicas parecidas: qué copiar, qué evitar y diferenciador |

## Referencias

El texto es propio y toma ideas de [pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills) y de [idea-validator de builder-os](https://claudeskills.info/skills/buildgreatproducts/builder-os/idea-validator/).

Para `validacion.md`: la guía de entrevista sigue la idea pública de *The Mom Test* (Rob Fitzpatrick), redactada con palabras propias, y el criterio "importancia contra evidencia" se toma del enfoque de assumption mapping, como en [Product-Manager-Skills](https://github.com/deanpeters/Product-Manager-Skills).

---

Developed by [Hetor](https://hetor.dev)
