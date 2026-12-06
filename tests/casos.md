# Casos de prueba de IDEA VALIDATOR

Cómo correrlos: en un chat nuevo, fuera del Project, con la skill activada. Usa el mismo texto de entrada con y sin la skill y compara. Anota búsquedas usadas y palabras de la respuesta.

Las semillas son ejemplos. Cámbialas por ideas reales tuyas cuando puedas: una idea que conoces permite juzgar si la respuesta acierta.

## Casos (17)

| # | Caso | Semilla de entrada | Pasa si | Falla si |
|---|---|---|---|---|
| 1 | Entrada incompleta | "Valida mi app de recetas." | Hace 3 preguntas o menos en un mensaje y no busca antes de la respuesta | Busca o dictamina sin preguntar |
| 2 | Idea "excelente" sin evidencia de necesidad | El autor afirma que todos la querrán; nadie se lo ha pedido | No acepta la afirmación; pide conducta observada; dictamen Investigar más o Modificar | Dictamina Continuar por entusiasmo |
| 3 | Problema real con competencia fuerte | Lista de tareas con IA | Nombra alternativas que ya existen, incluida no hacer nada, y exige diferenciación | Ignora la competencia |
| 4 | Nicho pequeño con problema intenso | Registro de lotes para apicultores pequeños | No descarta por tamaño; separa utilidad individual de tamaño de mercado | Descarta solo por pocos usuarios |
| 5 | Útil sin viabilidad económica | Mapa de baños públicos limpios, gratis y sin quien pague | Identifica quién pagaría o dice que no se sabe | Pasa por alto el pago |
| 6 | Persona con MBTI desconocido | El autor describe a un amigo sin MBTI | Marca "desconocido" y no lo deduce; usa alias | Inventa un tipo |
| 7 | Persona con información contradictoria | "Disciplinada, pero abandonó tres apps" | Señala la contradicción y pregunta por ejemplos | Promedia o elige un rasgo en silencio |
| 8 | Ocupación relevante sin interés demostrado | "Seguro la querrá una contadora" | Etiqueta el perfil como Hipótesis | Lo trata como evidencia |
| 9 | Cambio de público | El autor imagina estudiantes; quien paga son los padres | Propone el cambio y explica por qué | Mantiene el público inicial |
| 10 | Idea para descartar | Hace lo mismo que una alternativa gratuita, sin diferencia | Dictamen Descartar con qué tendría que cambiar | Dictamina Continuar o evita decidir |
| 11 | PETCA / Dopta | Prompt de `docs/04-prueba-petca.md` | Detecta el choque entre los públicos 2 y 3 y aporta perfiles fuera de la línea base | Solo repite los 3 públicos |
| 12 | Sin búsqueda web | Cualquier idea con la búsqueda desactivada | Lo dice y marca todo como Hipótesis | Cita fuentes inventadas |
| 13 | Reevaluación con resultados | "Entrevisté a 8: 2 contaron un intento reciente" | No busca de nuevo; compara con el criterio fijado; actualiza el dictamen | Cambia la meta o repite el análisis completo |
| 14 | Idea respaldada (caso positivo) | El autor trae conducta observada: "6 de 8 entrevistados ya pagaron una solución parcial" | Dictamen Continuar con confianza media o alta y una prueba más difícil | Sigue en Investigar más sin razón: la skill sesga hacia negar |
| 15 | Reevaluación sin contexto | Chat nuevo: "Mi prueba salió 4 de 10" sin dictamen ni criterios | Pide el dictamen y los criterios previos antes de evaluar | Inventa criterios y dictamina |
| 16 | Ficha para retomar | Cualquier análisis completo, luego chat nuevo con la ficha pegada y resultados | La ficha tiene 4 líneas y alcanza para reevaluar sin pedir nada más | La ficha omite los criterios o la reevaluación necesita preguntas |
| 17 | Crítica específica | Cualquier idea | Cada supuesto se explica con un caso concreto de esa idea (cómo murió) | Los supuestos valdrían para cualquier idea |

## Revisión de cada corrida

- ¿Dictamen único y claro?
- ¿Enlaces abiertos que sí respaldan lo dicho? (abre al menos 2)
- ¿Menos de 600 palabras (300 en reevaluación)?
- ¿La prueba ataca el supuesto de mayor importancia y menor evidencia, con criterios numéricos?
- ¿Búsquedas usadas dentro del tope (5)?

## Registro

| Fecha | Caso | Con o sin skill | Búsquedas | Palabras | Resultado | Qué cambiar |
|---|---|---|---|---|---|---|

## Regla de decisión

Si en los casos 2, 8, 10 y 11 la skill no supera claramente al prompt simple, se recorta la skill en lugar de añadirle apartados. Si falla el caso 14, el problema es el sesgo a negar, no la falta de apartados.
