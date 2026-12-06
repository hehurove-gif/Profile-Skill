# IDEA VALIDATOR: análisis de skills públicas similares

**Fecha:** 6 de diciembre de 2026
**Método:** búsqueda web en registros de skills (skills.sh, claudeskills.info, tessl) y lectura del contenido visible de cada SKILL.md. Varias páginas salían truncadas: lo que no pude confirmar está marcado.

## Familias encontradas

| Familia | Ejemplos | Qué hacen |
|---|---|---|
| Validadores de ideas | pm-claude-skills (startup-idea-validator), builder-os (idea-validator), luongnv89, ferdinandobons (startup-design), shipshitdev, ailabs-393 | Evalúan la idea con scorecard, riesgos y veredicto |
| Críticos | premortem (vishalsachdev, PabloNAX), devil-advocate, the-fool | Buscan por qué falla un plan |
| Descubrimiento con clientes | Mom Test (wondelai, getagentseal, otros), customer-discovery (clawfu) | Guion de entrevistas y experimentos |
| Supuestos | assumption-mapping (deanpeters), identify-assumptions (borghei), assumption-mapper | Importancia contra evidencia |
| Personas y segmentos | user-personas y market-segments (phuryn), persona generator (alirezarezvani), synthetic-user (Great Question) | Construyen perfiles a partir de datos de investigación |

## Qué funciona (y ya tenemos)

- Una sola prueba barata con resultado verde y rojo definidos (pm-claude-skills, builder-os, customer-discovery).
- La conducta actual cuenta como competencia; "sin competencia" se trata como falso hasta probar (builder-os).
- No inventar datos de mercado y marcar lo desconocido (builder-os).
- Importancia por evidencia para elegir qué probar (assumption-mapping).

## Qué funciona (y no tenemos todavía)

1. **Marco "ya murió, explica cómo murió"** en lugar de "qué podría fallar": da fallos más específicos (premortem).
2. **Lista de antipatrones**: animar sin criterio, crítica genérica, proponer como prueba una construcción de meses (pm-claude-skills). Una crítica que sirve para cualquier idea no sirve (devil-advocate).
3. **Revisión de precedentes fallidos**: ¿alguien lo intentó y cerró? (startup-design).
4. **Honestidad de cobertura**: "encontrarás algunos, no todos" (customer-discovery de majestic).
5. **Nota de fuerza por perfil**: cuántas fuentes lo respaldan y qué tan recientes; lista de huecos para el siguiente estudio (synthetic-user).
6. **Retomar trabajo**: builder-os y startup-design guardan archivos de estado. Aquí no conviene escribir archivos; basta una ficha corta que el usuario pega en otra conversación.

## Qué no funciona (evitar)

- **Scorecards sin rúbrica** (1 a 5 o rojo/amarillo/verde): dos corridas pueden puntuar distinto la misma idea (pm-claude-skills, builder-os).
- **Sin búsqueda web**: los dos validadores más conocidos que pude leer dependen del conocimiento del modelo o del autor.
- **Flujos pesados**: 12 pasos (builder-os), 8 fases con compuertas (startup-design) o escribir y subir a un repo (luongnv89, con advertencias de seguridad).
- **Ambigüedad de entrada**: pedir datos y a la vez entregar todo desde una línea (pm-claude-skills).
- **Personas sintéticas que "hablan"**: suenan autoritarias aunque la evidencia sea delgada y no sustituyen entrevistas (synthetic-user lo advierte).
- **Duplicar el Mom Test completo**: ya hay muchas skills de eso. Mantener una versión corta y apuntar a ellas.

## Hueco que ocupamos (diferenciador, por confirmar)

Las skills de personas y segmentos que encontré parten de datos de investigación que el usuario ya tiene; los validadores centran el análisis en la idea. En lo que pude ver, ninguna hace esto:

1. **Descubrir perfiles no previstos respecto a lo que el autor ya imagina** (línea base), incluyendo quien rechaza y quien influye sin usar.
2. **Etiquetar cada perfil por evidencia** (Web con enlace, Autor, Hipótesis) y no inventar personas.
3. **Terminar en una decisión con confianza y una prueba** dirigida al supuesto más riesgoso, sin puntuaciones.
4. Ser **ligera**: menos de 600 palabras, referencias solo con disparador.

Es una hipótesis: solo se sostiene si en `tests/casos.md` (2, 8, 10, 11) la skill supera a un prompt simple.

## Qué implementar (orden de costo)

| # | Cambio | Costo |
|---|---|---|
| A | Paso 4: pedir "ya murió, explica cómo murió" para cada supuesto | 1 línea |
| B | Antipatrones: no animar, no críticas genéricas, no pruebas de meses | 2 líneas |
| C | Búsqueda 1: incluir intentos que cerraron | 0 (mismo presupuesto) |
| D | Evidencia: indicar fuentes y fecha; decir qué no se pudo cubrir | 2 líneas |
| E | Ficha final para retomar (dictamen, criterios, fecha) | 4 líneas de salida |

No implementar: scorecard, flujos largos, escritura de archivos, personas sintéticas, tamaño de mercado.

## Fuentes

- https://raw.githubusercontent.com/mohitagw15856/pm-claude-skills/main/skills/startup-idea-validator/SKILL.md
- https://claudeskills.info/skills/buildgreatproducts/builder-os/idea-validator/
- https://skills.sh/luongnv89/skills/idea-validator
- https://skills.sh/ferdinandobons/startup-skill/startup-design
- https://www.skills.sh/vishalsachdev/claude-code-skills/premortem
- https://greatquestion.co/resources/claude-skills-library/synthetic-user
- https://claudemarketplaces.com/plugins/deanpeters-product-manager-skills/assumption-mapping
- https://skills.sh/majesticlabs-dev/majestic-marketplace/customer-discovery
- https://skills.sh/guia-matthieu/clawfu-skills/customer-discovery
- https://www.skills.sh/phuryn/pm-skills/user-personas
- https://claudeskills.info/skills/jeremylongshore/claude-code-plugins-plus-skills/devil-advocate/

No pude leer completos: ailabs-393 (startup-validator), shipshitdev (cálculo del PCV) y la skill Mom Test de getagentseal (la descarga falló).
