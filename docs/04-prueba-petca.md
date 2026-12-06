# IDEA VALIDATOR: prueba con PETCA / Dopta

**Fecha:** 3 de diciembre de 2026
**Estado:** borrador de la skill en `idea-validator/`, sin probar.

## Línea base (públicos que el autor ya considera)

1. Refugios que quieren promocionarse y facilitar el proceso y seguimiento de adopción.
2. Personas que quieren adoptar, y que sea de un refugio.
3. Personas que regalan perros (por ejemplo, por una camada o una mudanza donde no aceptan mascotas).

## Contradicción por resolver

El público 2 quiere adoptar de un refugio, pero el 3 ofrece perros fuera de un refugio. Falta decidir quién recibe esos perros: los refugios, o adoptantes que aceptan particulares. Hipótesis de riesgo sin verificar: abrir a particulares exige revisarlos (por ejemplo, ventas encubiertas) y los refugios podrían no querer compartir plataforma.

## Prompt de prueba (idéntico en ambas corridas)

> Evalúa esta idea: PETCA / Dopta, adopción de perros en CDMX. Problema: [completar en una frase: qué les falla hoy a refugios y adoptantes]. Público que imagino: refugios que quieren promocionarse y facilitar el proceso y seguimiento de adopción; personas que quieren adoptar de un refugio; personas que regalan perros por una camada o una mudanza. Estado actual: app ya construida (Node/Express y base de datos en Supabase), desplegada en Render [completar: si hay usuarios o refugios reales].

Correr fuera del Project de Claude, para que la línea base y los documentos no contaminen el resultado: una vez sin la skill y otra, en chat nuevo, con ella.

## Qué comparar

| Criterio | Sin skill | Con skill |
|---|---|---|
| Dictamen claro | | |
| Perfiles fuera de la línea base | | |
| Enlaces que sí respaldan lo dicho (abrirlos) | | |
| Detecta el choque entre públicos 2 y 3 | | |
| Búsquedas usadas y longitud | | |

Los demás casos (entrada incompleta, descarte, reevaluación, etc.) están en [`tests/casos.md`](../tests/casos.md).

La skill incluye una revisión genérica de si los públicos se necesitan o estorban. Se añadió después de conocer la línea base, así que ese criterio favorece a la skill y no basta por sí solo.

## Referencias usadas

Texto propio. Ideas tomadas de startup-idea-validator (mohitagw15856/pm-claude-skills, MIT) y de idea-validator (buildgreatproducts/builder-os, MIT según la ficha de claudeskills.info).
