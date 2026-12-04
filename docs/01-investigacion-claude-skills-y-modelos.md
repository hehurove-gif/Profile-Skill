# Investigación base: Claude Skills, personalidad, ocupaciones y rasgos

**Proyecto:** IDEA VALIDATOR\
**Versión:** 0.1\
**Fecha de investigación:** 3 de diciembre de 2026\
**Propósito:** reunir fundamentos técnicos y conceptuales para diseñar
una Skill de Claude que analice la posible utilidad de ideas y
proyectos, identifique personas potencialmente interesadas y formule
hipótesis verificables.

------------------------------------------------------------------------

## 1. Resumen ejecutivo

La Skill debe combinar tres capas que no deben confundirse:

1.  **Estructura técnica de Claude Skills:** cómo empaquetar
    instrucciones, referencias, scripts y plantillas para que Claude
    active la metodología de forma consistente y eficiente.
2.  **Modelo descriptivo de personas:** personalidad, ocupación, rasgos
    observables, contexto y experiencia.
3.  **Validación de ideas:** necesidades, alternativas actuales,
    motivaciones, barreras, demanda y experimentos con personas reales.

La combinación MBTI + ocupación + adjetivos puede servir como una ficha
exploratoria para formular preguntas e hipótesis. No es un modelo
predictivo validado para determinar quién comprará, usará o apoyará una
idea. La Skill debe priorizar evidencia conductual y necesidades reales
por encima de perfiles tipológicos.

**Conclusión de diseño:** MBTI y adjetivos son variables auxiliares;
JTBD, investigación de usuarios y validación de hipótesis deben
constituir el núcleo del análisis.

------------------------------------------------------------------------

## 2. Investigación de Claude Skills

### 2.1 Qué es una Skill

Una Skill es un directorio de archivos que proporciona a Claude
instrucciones especializadas, procedimientos y recursos reutilizables.
No es simplemente un prompt largo: organiza conocimiento operativo que
Claude puede consultar cuando la tarea lo requiere.

La estructura mínima documentada por Anthropic incluye:

``` text
nombre-de-la-skill/
└── SKILL.md
```

Una Skill más completa puede incorporar:

``` text
nombre-de-la-skill/
├── SKILL.md
├── references/
│   ├── metodologia.md
│   └── catalogos.md
├── scripts/
│   └── validar_entrada.py
└── assets/
    └── plantilla-informe.md
```

### 2.2 Frontmatter obligatorio

El archivo `SKILL.md` comienza con metadatos YAML:

``` yaml
---
name: idea-validator
description: Analiza ideas y proyectos, cuestiona sus supuestos, identifica personas potencialmente interesadas y propone métodos para validar necesidad, utilidad y demanda. Usar cuando se quiera evaluar una idea antes de invertir recursos o encontrar oportunidades de adopción.
---
```

Reglas documentadas:

- `name` es obligatorio, tiene un máximo de 64 caracteres y utiliza
  minúsculas, números y guiones.
- `description` es obligatorio, tiene un máximo de 1,024 caracteres.
- La descripción debe indicar qué hace la Skill y cuándo debe activarse.
- El nombre del archivo principal debe ser exactamente `SKILL.md`.

### 2.3 Divulgación progresiva (*Progressive Disclosure*)

Anthropic recomienda dividir el contenido en niveles para no cargar
todas las instrucciones y referencias en cada interacción.

| Nivel | Contenido | Cuándo se consulta |
|---|---|---|
| 1 | `name` y `description` | Siempre disponibles como metadatos |
| 2 | Cuerpo de `SKILL.md` | Cuando la Skill se activa |
| 3 | Archivos de `references/`, scripts y recursos | Cuando el flujo de trabajo los necesita |

Implicaciones para IDEA VALIDATOR:

- `SKILL.md` debe contener identidad, reglas no negociables, selector de
  flujo y pasos generales.
- Los catálogos de personalidad y ocupaciones deben vivir en
  referencias.
- Las metodologías extensas (JTBD, entrevistas, competencia,
  experimentación) deben estar separadas.
- Las plantillas de informes deben ser recursos independientes.
- Los scripts solo deben añadirse cuando resuelvan tareas deterministas,
  como validar estructuras o calcular resultados; no para sustituir
  razonamiento que Claude puede realizar.

Anthropic recomienda mantener el cuerpo de `SKILL.md` por debajo de 500
líneas y mover detalles a archivos de referencia cuando sea conveniente.
También recomienda evitar duplicar el mismo contenido en el archivo
principal y en las referencias.

### 2.4 Buenas prácticas de diseño

1.  **Activación precisa:** la descripción debe contener las situaciones
    concretas en las que la Skill aporta valor.
2.  **Instrucciones secuenciales:** cada flujo debe especificar
    entradas, pasos, criterios de salida y entregables.
3.  **Referencias bajo demanda:** cargar solo los documentos pertinentes
    para la tarea.
4.  **Ejemplos concretos:** incluir casos de ideas prometedoras, ideas
    débiles, mercados estrechos y datos insuficientes.
5.  **Control de calidad:** verificar que Claude no invente datos, no
    confunda hipótesis con hechos y no concluya demanda sin evidencia.
6.  **Pruebas iterativas:** probar escenarios reales, observar errores y
    ajustar instrucciones.
7.  **Seguridad:** instalar únicamente Skills de fuentes confiables y
    revisar scripts o instrucciones que puedan ejecutar acciones.

### 2.5 Pruebas recomendadas

Antes de considerar terminada la Skill, preparar como mínimo estos
escenarios:

- Idea atractiva para el creador, pero sin problema importante
  demostrado.
- Problema real con muchas alternativas gratuitas o consolidadas.
- Idea de nicho con un grupo pequeño que sí presenta una necesidad
  intensa.
- Proyecto útil para usuarios, pero sin modelo sostenible.
- Perfil individual con información incompleta.
- Persona cuyo MBTI se desconoce.
- Persona con rasgos contradictorios o dependientes del contexto.
- Caso en el que la investigación contradice la intuición inicial del
  creador.

Criterios de aprobación:

- No inventa estadísticas, fuentes ni perfiles.
- Distingue hechos, inferencias y preguntas abiertas.
- Puede concluir «no hay evidencia suficiente».
- Explica qué evidencia cambiaría su evaluación.
- Propone experimentos proporcionados al nivel de incertidumbre.

------------------------------------------------------------------------

## 3. Personalidad: MBTI y sus 16 tipos

### 3.1 Qué representa el MBTI

El Myers-Briggs Type Indicator organiza preferencias mediante cuatro
pares:

| Dimensión | Preferencias | Interpretación general |
|---|---|---|
| Orientación de energía | E / I | Extraversion / Introversion |
| Percepción de información | S / N | Sensing / Intuition |
| Toma de decisiones | T / F | Thinking / Feeling |
| Orientación ante el entorno | J / P | Judging / Perceiving |

La combinación produce 16 códigos. Las descripciones populares de cada
tipo son orientativas y no deben tratarse como retratos completos de una
persona.

### 3.2 Los 16 tipos

| Grupo habitual | Tipo | Descripción resumida orientativa |
|---|---|---|
| Analistas | INTJ | Estratégico, independiente, orientado a sistemas y planificación |
| Analistas | INTP | Conceptual, analítico, curioso y orientado a explicaciones |
| Analistas | ENTJ | Directivo, decidido, organizador y orientado a objetivos |
| Analistas | ENTP | Explorador de posibilidades, argumentativo e ingenioso |
| Diplomáticos | INFJ | Reflexivo, orientado a significado y comprensión interpersonal |
| Diplomáticos | INFP | Guiado por valores, imaginativo y atento a la autenticidad |
| Diplomáticos | ENFJ | Orientado a personas, facilitación y desarrollo de otros |
| Diplomáticos | ENFP | Entusiasta, imaginativo y abierto a posibilidades |
| Centinelas | ISTJ | Metódico, responsable, práctico y detallista |
| Centinelas | ISFJ | Atento, confiable, considerado y constante |
| Centinelas | ESTJ | Organizado, directo, práctico y orientado a ejecución |
| Centinelas | ESFJ | Cooperativo, sociable y atento a necesidades cotidianas |
| Exploradores | ISTP | Práctico, observador, flexible y orientado a resolver problemas |
| Exploradores | ISFP | Sensible a experiencias, valores y expresión personal |
| Exploradores | ESTP | Pragmático, activo, adaptable y orientado a la acción |
| Exploradores | ESFP | Expresivo, sociable, espontáneo y centrado en experiencias |

Los nombres de grupos (Analistas, Diplomáticos, Centinelas y
Exploradores) son una agrupación popular asociada a versiones del
ecosistema de 16 tipos; no deben confundirse con las cuatro dicotomías
originales del instrumento.

### 3.3 Uso correcto dentro de IDEA VALIDATOR

El MBTI puede ayudar a formular preguntas exploratorias, por ejemplo:

- ¿Prefiere conocer detalles concretos o una visión general?
- ¿Qué tipo de explicación le resulta más convincente?
- ¿Prefiere probar una solución o analizarla primero?
- ¿Qué condiciones podrían facilitar su adopción?

No debe usarse para afirmar que:

- Una persona de cierto tipo comprará un producto.
- Un tipo es mejor cliente, empleado, líder o emprendedor.
- Un tipo necesariamente se comportará de cierta manera.
- Una profesión determina el MBTI.
- Una etiqueta reemplaza la observación de la persona.

Si el tipo no fue declarado por la persona mediante un instrumento
adecuado, registrar `desconocido`; no inferirlo por su forma de
escribir, profesión o apariencia.

### 3.4 Límites y controversias

La evidencia psicométrica debe presentarse de forma equilibrada. Una
síntesis publicada en 2025 examinó 193 estudios del MBTI Form M entre
1999 y 2024 y reportó consistencia interna agregada de 0.845 a 0.921 y
evidencia convergente con instrumentos de personalidad similares. Sin
embargo, la revisión también indicó ausencia de estudios elegibles de
estabilidad test-retest en el conjunto de literatura revisado y ausencia
de evidencia estructural en ese muestreo. La estabilidad de las cuatro
letras y la interpretación categórica requieren cautela.

La propia organización Myers & Briggs publica evidencia favorable sobre
fiabilidad y validez. Por tanto, no corresponde presentar el MBTI como
carente de toda evidencia, pero tampoco como un predictor preciso de
conducta, compra o adopción.

**Decisión:** conservar los 16 tipos porque forman parte de la idea
original, pero usarlos como una capa secundaria y declarada como
exploratoria. Para un modelo de rasgos más basado en investigación,
considerar Big Five como complemento futuro.

------------------------------------------------------------------------

## 4. Rasgos de personalidad: adjetivos positivos y negativos

### 4.1 Problema de usar listas binarias

Una lista de «10 adjetivos positivos» y «10 negativos» es sencilla para
iniciar, pero no representa toda la personalidad. Los rasgos:

- No son categorías mutuamente excluyentes.
- Pueden variar según el contexto.
- Pueden tener efectos distintos según la tarea.
- Pueden ser descritos de manera diferente por la propia persona y por
  terceros.
- No permiten deducir motivaciones sin evidencia adicional.

Por ejemplo, la perseverancia puede facilitar la continuidad de un
proyecto, pero también hacer que una persona mantenga una herramienta
conocida en lugar de cambiar a otra. La confianza puede facilitar la
experimentación o convertirse en exceso de seguridad.

### 4.2 Catálogo inicial de adjetivos positivos

Este catálogo es una selección operativa para la Skill, no una escala
psicométrica validada.

| Adjetivo | Posible expresión observable | Pregunta de análisis |
|---|---|---|
| Ambicioso | Busca metas exigentes y progreso | ¿La idea le ayuda a alcanzar una meta importante? |
| Creativo | Genera alternativas y enfoques | ¿Valora la novedad o la libertad de crear? |
| Disciplinado | Mantiene rutinas y compromisos | ¿La solución encaja en sus hábitos? |
| Curioso | Explora y busca aprender | ¿La idea despierta exploración genuina? |
| Empático | Considera experiencias ajenas | ¿Le importa el beneficio para otras personas? |
| Analítico | Compara, descompone y evalúa | ¿Necesita datos, lógica o demostraciones? |
| Perseverante | Continúa ante dificultades | ¿Qué esfuerzo está dispuesto a sostener? |
| Sociable | Busca interacción y conexión | ¿La participación social aporta valor? |
| Autónomo | Prefiere decidir y actuar por cuenta propia | ¿Valora control y personalización? |
| Colaborativo | Trabaja y construye con otros | ¿La idea permite contribuir o cooperar? |

### 4.3 Catálogo inicial de adjetivos negativos

Estos términos deben tratarse como descriptores tentativos, no como
juicios morales ni diagnósticos.

| Adjetivo | Posible expresión observable | Pregunta de análisis |
|---|---|---|
| Soberbio | Sobrevalora su criterio o minimiza otras perspectivas | ¿Qué evidencia aceptaría para reconsiderar su opinión? |
| Impaciente | Tolera poco la espera o la fricción | ¿Cuánto tiempo y pasos exige la solución? |
| Pesimista | Anticipa resultados desfavorables | ¿Qué riesgos necesita ver resueltos? |
| Indeciso | Dificultad para elegir entre alternativas | ¿Qué información o garantía facilitaría decidir? |
| Impulsivo | Decide con poca deliberación | ¿Qué consecuencias puede pasar por alto? |
| Desconfiado | Exige señales de credibilidad | ¿Qué prueba, reputación o transparencia necesita? |
| Terco | Mantiene una postura pese a nueva información | ¿Qué costo percibe al cambiar? |
| Apático | Muestra baja implicación en el tema | ¿El problema tiene suficiente relevancia para él? |
| Inseguro | Duda de su capacidad o decisión | ¿Qué acompañamiento o reducción de riesgo ayudaría? |
| Desorganizado | Tiene dificultades para mantener orden y seguimiento | ¿La solución reduce carga o añade complejidad? |

### 4.4 Reglas de registro

Cada rasgo tendrá:

- `trait`: nombre del rasgo.
- `polarity`: positivo, negativo o neutral; solo etiqueta descriptiva del
  catálogo.
- `source`: autodescripción, observación, tercero o inferencia.
- `context`: situación en la que se manifestó.
- `confidence`: baja, media o alta.
- `evidence`: ejemplo concreto que lo sustenta.
- `recency`: cuándo se observó.

No asignar rasgos negativos por una sola conducta aislada. No asumir que
un adjetivo es estable en todos los entornos.

------------------------------------------------------------------------

## 5. Ocupaciones y roles: clasificación de diez categorías

### 5.1 Criterio de diseño

Las diez categorías originales son una taxonomía simplificada creada
para el producto, no una clasificación oficial del mercado laboral.
Sistemas estadísticos como O\*NET-SOC y SOC agrupan ocupaciones en
muchos más grupos y niveles. IDEA VALIDATOR necesita una clasificación
de entrada fácil de usar, con subcategorías y ocupaciones múltiples.

La ocupación debe aportar contexto sobre:

- Tareas habituales.
- Conocimientos y experiencia.
- Herramientas y procesos.
- Problemas recurrentes.
- Restricciones de tiempo, presupuesto y autoridad.
- Responsabilidad de compra, recomendación o uso.

No debe utilizarse como sustituto de la personalidad ni como prueba de
interés.

### 5.2 Diez categorías iniciales

| # | Categoría | Ejemplos de ocupaciones y roles |
|---|---|---|
| 1 | Salud y bienestar | Médico, enfermero, odontólogo, fisioterapeuta, cuidador |
| 2 | Tecnología e informática | Programador, técnico, analista de datos, administrador de sistemas |
| 3 | Educación y formación | Profesor, docente, tutor, estudiante, capacitador |
| 4 | Negocios y emprendimiento | Empresario, fundador, comerciante, vendedor independiente |
| 5 | Arte, diseño y creatividad | Diseñador, ilustrador, fotógrafo, músico, creador de contenido |
| 6 | Ciencias e investigación | Investigador, científico, laboratorista, técnico de investigación |
| 7 | Oficios y trabajo técnico | Electricista, mecánico, carpintero, plomero, operador |
| 8 | Administración, finanzas y legal | Contador, administrador, abogado, auxiliar financiero |
| 9 | Servicios y atención al público | Mesero, repartidor, atención al cliente, trabajador de turismo |
| 10 | Público general y situaciones no clasificadas | Persona sin empleo actual, jubilado, cuidador no remunerado, persona en transición laboral, ocupación no especificada |

### 5.3 No confundir ocupación con situación personal

«Público general» no es una profesión. Es una categoría de respaldo para
que la herramienta no excluya a personas sin ocupación remunerada o cuya
actividad no encaje en los otros grupos.

Registrar por separado:

- Ocupación principal.
- Ocupación secundaria.
- Situación laboral.
- Rol en la decisión (usuario, comprador, recomendador, responsable,
  beneficiario).
- Sector o industria.
- Nivel de experiencia, si se conoce.

Una persona puede ser estudiante y trabajar como comerciante; puede ser
médica y emprendedora. El modelo debe permitir múltiples roles.

------------------------------------------------------------------------

## 6. Marcos complementarios necesarios

### 6.1 Jobs to Be Done (JTBD)

JTBD ayuda a comprender el progreso que una persona intenta lograr en
una circunstancia concreta. No pregunta solamente qué producto quiere,
sino qué intenta resolver y por qué elige una alternativa.

Explorar tres dimensiones:

- **Funcional:** tarea o resultado práctico.
- **Emocional:** cómo quiere sentirse o qué quiere evitar sentir.
- **Social:** cómo desea ser percibida o cómo quiere relacionarse con
  otros.

Plantilla de hipótesis:

> Cuando \[situación\], quiero \[progreso que busco\], para poder
> \[resultado esperado\].

También investigar:

- Qué desencadenó la búsqueda de una solución.
- Qué utiliza actualmente.
- Qué le gusta de la alternativa actual.
- Qué le frustra.
- Qué riesgos percibe al cambiar.
- Qué podría impedir la adopción.

### 6.2 Customer Discovery y validación de hipótesis

La investigación de clientes debe contrastar hipótesis con personas
reales. La metodología I-Corps de la National Science Foundation se
centra en descubrimiento de clientes y entrevistas para comprender
necesidades, propuesta de valor y potencial comercial.

La Skill debe recomendar entrevistas sobre experiencias pasadas y
comportamientos reales, no depender únicamente de preguntas hipotéticas
como «¿usarías esta aplicación?».

Ejemplos de preguntas:

- Cuéntame la última vez que tuviste este problema.
- ¿Cómo lo resolviste?
- ¿Qué herramientas utilizaste?
- ¿Cuánto tiempo o dinero te costó?
- ¿Qué intentaste antes?
- ¿Qué fue lo más frustrante?
- ¿Qué tendría que cambiar para que buscaras otra solución?

### 6.3 Alternativas y competencia

La competencia no se limita a productos idénticos. Incluye:

- Herramientas directas.
- Productos sustitutos.
- Procesos manuales.
- Hojas de cálculo y documentos.
- Servicios profesionales.
- Soluciones gratuitas.
- No hacer nada y tolerar el problema.

La Skill debe preguntar por qué la persona cambiaría desde su
alternativa actual y qué costo, riesgo o esfuerzo implica el cambio.

### 6.4 Sesgos del creador

La Skill debe detectar y cuestionar:

- Sesgo de confirmación.
- Efecto de falso consenso («a todos les interesará porque a mí me
  interesa»).
- Exceso de confianza.
- Sesgo de supervivencia.
- Apego a costos hundidos.
- Confusión entre elogios y compromiso.
- Confusión entre usuarios potenciales y compradores.
- Confusión entre problema frecuente y problema prioritario.

------------------------------------------------------------------------

## 7. Recomendación de arquitectura conceptual

Prioridad de los elementos en el análisis:

1.  **Problema y circunstancia real.**
2.  **Alternativas actuales y comportamiento observado.**
3.  **Progreso deseado (JTBD).**
4.  **Evidencia de necesidad, interés y compromiso.**
5.  **Contexto ocupacional y rol de la persona.**
6.  **Rasgos observados y autodescritos.**
7.  **MBTI declarado, si está disponible.**

Esta jerarquía evita que una clasificación de personalidad domine la
evaluación de utilidad o demanda.

### Separación entre tipos de conclusión

| Tipo | Ejemplo | Tratamiento |
|---|---|---|
| Hecho | La persona usa una hoja de cálculo diariamente | Registrar como evidencia si la fuente es fiable |
| Declaración | Dice que le frustra el proceso | Registrar como percepción declarada |
| Inferencia | Podría valorar automatizarlo | Presentar como hipótesis |
| Predicción | Probablemente probaría la herramienta | No afirmar como certeza; definir experimento |
| Resultado validado | La persona completó una prueba y volvió a usarla | Evidencia conductual, contextual y limitada a la muestra |

------------------------------------------------------------------------

## 8. Fuentes consultadas

### Claude Skills y Anthropic

1.  Anthropic, **Agent Skills --- Claude Platform Docs**. Estructura,
    frontmatter, funcionamiento y seguridad.\
    https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview

2.  Anthropic, **Skill authoring best practices**. Divulgación
    progresiva, estructura, límites y pruebas.\
    https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices

3.  Anthropic, **Equipping agents for the real world with Agent
    Skills**. Explicación de Skills como directorios de instrucciones y
    recursos.\
    https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills

4.  Anthropic, **The Complete Guide to Building Skills for Claude**.
    Guía práctica de diseño.\
    https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf

### MBTI

5.  The Myers-Briggs Company, **The 16 MBTI Personality Types**.\
    https://www.myersbriggs.org/my-mbti-personality-type/the-16-mbti-personality-types/

6.  The Myers-Briggs Company, **Myers-Briggs Overview**. Cuatro pares de
    preferencias.\
    https://www.myersbriggs.org/my-mbti-personality-type/myers-briggs-overview/

7.  Erford et al. (2025), **A 25-Year Review and Psychometric Synthesis
    of the Myers--Briggs Type Indicator (MBTI) -- Form M**.\
    https://doi.org/10.1002/jcad.70006

8.  Boyle, G. J. (1995), **Myers-Briggs Type Indicator (MBTI): Some
    Psychometric Limitations**.\
    https://doi.org/10.1111/j.1742-9544.1995.tb01750.x

### Rasgos de personalidad

9.  Soto, C. J. y colaboradores, **Five-Factor Model of Personality**.\
    https://www.colby.edu/wp-content/uploads/2013/08/Soto_et_al_2016.pdf

10. McCrae, R. R. y John, O. P. (1992), **An Introduction to the
    Five-Factor Model and Its Applications**.\
    https://doi.org/10.1111/j.1467-6494.1992.tb00970.x

11. OECD (2017), **Personality Matters**. Revisión del Big Five y sus
    facetas.\
    https://www.oecd.org/content/dam/oecd/en/publications/reports/2017/07/personality-matters_e983a1e2/8a294376-en.pdf

### Ocupaciones

12. O\*NET Resource Center, **O\*NET-SOC Taxonomy**. Clasificación de
    ocupaciones y niveles.\
    https://www.onetcenter.org/taxonomy.html

13. U.S. Bureau of Labor Statistics, **Standard Occupational
    Classification**. Grupos ocupacionales.\
    https://www.bls.gov/soc/

### JTBD y validación

14. Christensen Institute, **Jobs to Be Done**.\
    https://www.christenseninstitute.org/resources/theory/jobs-to-be-done/

15. Christensen Institute, **Jobs to Be Done Theory**.\
    https://www.christenseninstitute.org/theory/jobs-to-be-done/

16. Harvard Business Review, **Know Your Customers' "Jobs to Be Done"**.\
    https://hbr.org/2016/09/know-your-customers-jobs-to-be-done

17. National Science Foundation, **About I-Corps**.\
    https://www.nsf.gov/funding/initiatives/i-corps/about-i-corps

18. NASA, **SBIR/STTR I-Corps**. Hipótesis de negocio y entrevistas de
    desarrollo de clientes.\
    https://www.nasa.gov/sbir_sttr/icorps/

------------------------------------------------------------------------

## 9. Conclusiones de investigación

- Claude Skills favorece una arquitectura modular y de divulgación
  progresiva; no conviene crear un único archivo enorme.
- Los 16 tipos MBTI pueden conservarse como dimensión exploratoria, pero
  no deben utilizarse para predecir demanda o comportamiento individual
  con certeza.
- Los adjetivos positivos y negativos deben convertirse en rasgos
  contextualizados, con fuente y evidencia.
- Las diez categorías ocupacionales son una taxonomía propia del proyecto
  y deben permitir múltiples roles y subcategorías.
- JTBD y Customer Discovery son más importantes para determinar utilidad
  que cualquier tipología de personalidad.
- La Skill debe buscar evidencia que pueda refutar la idea, no solamente
  argumentos que la favorezcan.
- Una idea puede ser útil para un nicho pequeño; el tamaño del público,
  la intensidad del problema y la viabilidad deben analizarse por
  separado.
