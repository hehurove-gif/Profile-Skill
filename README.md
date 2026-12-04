# Profile Skill: IDEA VALIDATOR

Skill de Claude que evalúa una idea o proyecto: busca perfiles de personas que el creador no está considerando, cuestiona sus supuestos y entrega un dictamen con la siguiente prueba.

> **Estado:** borrador sin probar.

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
2. Usa 3 consultas web (máximo 5).
3. Entrega hasta 5 perfiles marcados como web, autor o hipótesis.
4. Señala 3 supuestos peligrosos.
5. Dictamina (continuar, modificar, investigar más o descartar) y propone una prueba.

## Contenido

| Ruta | Qué es |
|---|---|
| [`idea-validator/`](idea-validator/) | La skill |
| [`dist/`](dist/) | ZIP para subir a claude.ai |
| [`docs/01-investigacion-claude-skills-y-modelos.md`](docs/01-investigacion-claude-skills-y-modelos.md) | Investigación base |
| [`docs/02-delimitacion-idea-validator.md`](docs/02-delimitacion-idea-validator.md) | Delimitación inicial v0.1 |
| [`docs/03-alcance.md`](docs/03-alcance.md) | Alcance vigente v0.3 |
| [`docs/04-prueba-petca.md`](docs/04-prueba-petca.md) | Plan de prueba |

## Referencias

El texto es propio y toma ideas de [pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills) y de [idea-validator de builder-os](https://claudeskills.info/skills/buildgreatproducts/builder-os/idea-validator/).

---

Developed by [Hetor](https://hetor.dev)
