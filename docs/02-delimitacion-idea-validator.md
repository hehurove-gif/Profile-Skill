# Delimitación formal del proyecto: IDEA VALIDATOR

**Tipo de producto:** Claude Skill\
**Versión:** 0.1\
**Estado:** Delimitación inicial\
**Fecha:** 3 de diciembre de 2026

> Las secciones 5, 8, 12 y 13 fueron reemplazadas por [03-alcance.md](03-alcance.md).

------------------------------------------------------------------------

## 1. Resumen ejecutivo

IDEA VALIDATOR será una Skill de Claude orientada a evaluar críticamente
ideas y proyectos antes de que su creador invierta tiempo, dinero o
recursos significativos.

Su propósito es reducir el sesgo de confirmación del creador: la
tendencia a creer que una idea es útil para muchas personas simplemente
porque resulta atractiva desde su propia perspectiva.

La Skill analizará el problema que la idea intenta resolver, las
alternativas existentes, las necesidades de personas concretas y la
compatibilidad potencial entre esas personas y la propuesta. También
identificará oportunidades para despertar interés y participación, pero
sin confundir una hipótesis atractiva con demanda demostrada.

**Principio rector: la Skill no debe intentar demostrar que la idea es
buena; debe intentar descubrir bajo qué condiciones sería útil, para
quién, qué evidencia lo respalda y qué podría demostrar lo contrario.**

------------------------------------------------------------------------

## 2. Problema que busca resolver

Quien desarrolla una idea suele conocerla desde dentro y puede
sobreestimar:

- La cantidad de personas que experimentan el problema.
- La importancia que otras personas le atribuyen.
- La disposición de los usuarios a cambiar sus hábitos.
- La superioridad de su solución frente a las alternativas.
- La probabilidad de que las personas utilicen, recomienden o paguen por
  ella.

El problema central no es solamente la falta de información de mercado.
También es la dificultad de adoptar la perspectiva de personas con
circunstancias, ocupaciones, intereses, prioridades y comportamientos
diferentes a los del creador.

IDEA VALIDATOR busca ofrecer una evaluación externa, estructurada,
crítica y explícita respecto a la incertidumbre.

------------------------------------------------------------------------

## 3. Objetivo general

Diseñar una Skill de Claude capaz de analizar la utilidad y viabilidad
potencial de ideas y proyectos mediante la investigación de necesidades,
alternativas y comportamientos de personas concretas, combinando
contexto ocupacional, rasgos de personalidad y preferencias declaradas
para identificar públicos potenciales, oportunidades de interés y
participación, riesgos y experimentos de validación.

## 4. Objetivos específicos

1.  Descomponer una idea en problema, solución, usuarios, propuesta de
    valor y supuestos.
2.  Identificar si el problema existe y qué importancia tiene para
    personas concretas.
3.  Investigar cómo resuelven actualmente ese problema y qué
    alternativas compiten con la propuesta.
4.  Construir perfiles individuales a partir de información declarada,
    observada o documentada.
5.  Utilizar MBTI, ocupación y rasgos como variables complementarias
    para formular hipótesis de motivación, interés y resistencia.
6.  Identificar personas o perfiles que el creador no había considerado.
7.  Detectar sesgos, contradicciones, riesgos y supuestos sin evidencia.
8.  Distinguir entre interés declarado, utilidad percibida, uso real y
    disposición a pagar.
9.  Recomendar experimentos que permitan validar o refutar las hipótesis
    principales.
10. Emitir un dictamen razonado: continuar, modificar, investigar más o
    descartar.

------------------------------------------------------------------------

## 5. Alcance funcional

### 5.1 Incluido en el MVP

- Análisis crítico de una idea o proyecto.
- Análisis de personas individuales potencialmente interesadas.
- Construcción de perfiles con datos incompletos.
- Catálogo de 16 tipos MBTI.
- Catálogo inicial de 10 categorías ocupacionales.
- Catálogo inicial de 10 adjetivos positivos y 10 negativos.
- Registro de fuentes, contexto y nivel de confianza de los rasgos.
- Análisis de necesidades y progreso esperado mediante JTBD.
- Investigación de alternativas y competencia mediante búsqueda web
  cuando esté disponible.
- Identificación de motivadores, barreras y posibles objeciones.
- Identificación de nichos y oportunidades no contempladas.
- Diseño de entrevistas y experimentos de validación.
- Informe final estructurado en Markdown.

### 5.2 Fuera del MVP

- Predicción estadística real de ventas o éxito comercial.
- Clasificación automática y definitiva de personalidad a partir de
  textos breves.
- Diagnóstico psicológico o clínico.
- Evaluación de idoneidad laboral o selección de candidatos.
- Segmentación masiva de poblaciones con representatividad estadística.
- Encuestas automatizadas a grandes muestras.
- CRM o base de datos persistente de personas.
- Seguimiento automático de clientes.
- Integraciones obligatorias con APIs, bases de datos o servicios
  externos.
- Ejecución automática de campañas de persuasión.

Estas funciones podrían estudiarse en versiones posteriores, pero no son
necesarias para comprobar el valor de la Skill.

------------------------------------------------------------------------

## 6. Usuario objetivo y unidad de análisis

### Usuario principal

Persona que tiene una idea, producto, servicio, aplicación, iniciativa o
proyecto y desea evaluar si resuelve una necesidad real, quién podría
interesarse y qué debería validar antes de desarrollarlo.

Puede tratarse de:

- Estudiantes.
- Emprendedores.
- Desarrolladores.
- Profesionales.
- Creadores independientes.
- Equipos de proyectos.
- Personas con una idea todavía poco definida.

### Unidad de análisis

El MVP prioriza individuos concretos. Puede analizar a una persona con
nombre ficticio o descripción anónima, siempre que el usuario
proporcione información suficiente.

La Skill no debe generalizar automáticamente las conclusiones de una
persona a toda su profesión, generación o grupo social. Para inferir
patrones poblacionales se requiere una muestra y un proceso de
investigación adecuados.

------------------------------------------------------------------------

## 7. Modelo de análisis de personas

El perfil individual se compone de cuatro dimensiones principales y dos
dimensiones contextuales.

### 7.1 Personalidad: MBTI

Se contemplan los 16 tipos:

- INTJ, INTP, ENTJ, ENTP.
- INFJ, INFP, ENFJ, ENFP.
- ISTJ, ISFJ, ESTJ, ESFJ.
- ISTP, ISFP, ESTP, ESFP.

El MBTI será complementario y exploratorio. No podrá utilizarse como
predictor determinista de interés, compra, adopción o comportamiento.

Si no se conoce el tipo, se registra como desconocido. No debe inferirse
sin un procedimiento explícito.

### 7.2 Ocupación: diez categorías

1.  Salud y bienestar.
2.  Tecnología e informática.
3.  Educación y formación.
4.  Negocios y emprendimiento.
5.  Arte, diseño y creatividad.
6.  Ciencias e investigación.
7.  Oficios y trabajo técnico.
8.  Administración, finanzas y legal.
9.  Servicios y atención al público.
10. Público general y situaciones no clasificadas.

La categoría diez permite incluir a estudiantes, jubilados, cuidadores
no remunerados, personas desempleadas o personas sin una ocupación
especializada. No se presupone que toda persona tenga una profesión.

Se permiten múltiples ocupaciones, roles y situaciones laborales.

### 7.3 Rasgos positivos

1.  Ambicioso.
2.  Creativo.
3.  Disciplinado.
4.  Curioso.
5.  Empático.
6.  Analítico.
7.  Perseverante.
8.  Sociable.
9.  Autónomo.
10. Colaborativo.

### 7.4 Rasgos negativos

1.  Soberbio.
2.  Impaciente.
3.  Pesimista.
4.  Indeciso.
5.  Impulsivo.
6.  Desconfiado.
7.  Terco.
8.  Apático.
9.  Inseguro.
10. Desorganizado.

Los catálogos son iniciales y ampliables. Los adjetivos no se tratarán
como etiquetas permanentes ni como juicios morales. Se deberá registrar
quién aportó la descripción, en qué contexto se observó y qué evidencia
existe.

### 7.5 Contexto

Circunstancias actuales de la persona que pueden modificar sus
decisiones:

- Situación y responsabilidades.
- Restricciones de tiempo y dinero.
- Entorno de uso.
- Prioridades actuales.
- Acceso a herramientas.
- Urgencia del problema.

### 7.6 Experiencia y comportamiento

- Conocimiento del tema.
- Experiencia con soluciones existentes.
- Hábitos actuales.
- Historial de adopción o abandono de herramientas, si se conoce.
- Conductas observables relacionadas con el problema.

------------------------------------------------------------------------

## 8. Arquitectura funcional: cinco motores

### Motor 1. Necesidad y mercado

Responsabilidad: determinar qué problema se intenta resolver y qué
evidencia existe de que sea importante.

Analiza:

- Existencia del problema.
- Frecuencia.
- Intensidad.
- Consecuencias de no resolverlo.
- Alternativas actuales.
- Competidores directos e indirectos.
- Disposición a cambiar.
- Posible disposición a pagar, cuando aplique.
- Accesibilidad del público.

No debe confundir tamaño de mercado con utilidad individual. Una idea
puede ser valiosa para un nicho pequeño.

### Motor 2. Perfil individual

Responsabilidad: organizar la información de una persona sin inventar
características.

Clasifica:

- Personalidad declarada, si existe.
- Ocupación y roles.
- Rasgos positivos y negativos.
- Contexto.
- Experiencia.
- Necesidades y restricciones.

Cada dato debe identificarse como hecho, declaración, observación o
inferencia.

### Motor 3. Compatibilidad persona-proyecto

Responsabilidad: analizar por qué una persona podría encontrar útil una
idea.

Evalúa:

- Relación entre el problema de la persona y la solución.
- Progreso que desea conseguir.
- Beneficios funcionales, emocionales y sociales.
- Motivaciones potenciales.
- Objeciones.
- Costos y fricciones de adopción.
- Alternativas que ya utiliza.

El resultado es una hipótesis razonada de compatibilidad, no una
predicción garantizada.

### Motor 4. Análisis crítico

Responsabilidad: cuestionar la idea y las premisas del creador.

Preguntas obligatorias:

- ¿Qué supuestos no están demostrados?
- ¿Qué evidencia contradice la idea?
- ¿Qué razones tendría alguien para no utilizarla?
- ¿Qué alternativas hacen innecesaria la solución?
- ¿El problema es suficientemente importante?
- ¿El público objetivo está definido por evidencia o por intuición?
- ¿Qué tendría que ser cierto para que el proyecto funcione?
- ¿Qué resultado demostraría que la hipótesis es incorrecta?

Este motor debe poder recomendar modificar o descartar la idea.

### Motor 5. Estrategia y validación

Responsabilidad: convertir las conclusiones en acciones comprobables.

Puede proponer:

- Entrevistas exploratorias.
- Prototipos de baja fidelidad.
- Pruebas de uso.
- Landing pages o pruebas de interés.
- Pilotos.
- Experimentos de precio o compromiso.
- Comparación con alternativas.

Cada experimento debe incluir:

- Hipótesis.
- Público o persona objetivo.
- Procedimiento.
- Evidencia que se recogerá.
- Criterio de éxito.
- Criterio de fracaso.
- Limitaciones de interpretación.

La Skill no debe recomendar manipular a las personas. Las estrategias de
acercamiento deben comunicar valor real, reducir fricciones y permitir
decisiones informadas.

------------------------------------------------------------------------

## 9. Metodología de análisis

El flujo general será secuencial.

### Fase 1. Recepción

Recibir:

- Descripción de la idea.
- Problema supuesto.
- Solución propuesta.
- Objetivo.
- Público que el creador imagina.
- Estado de desarrollo.

Si faltan datos esenciales, preguntar antes de emitir conclusiones.

### Fase 2. Descomposición

Separar:

- Hechos conocidos.
- Supuestos del creador.
- Hipótesis de mercado.
- Hipótesis de comportamiento.
- Información desconocida.

### Fase 3. Investigación

Investigar, cuando sea posible:

- Alternativas existentes.
- Competidores.
- Tendencias relevantes.
- Necesidades documentadas.
- Evidencia de uso y demanda.

Citar fuentes y distinguir datos actuales de información general. No
inventar estadísticas ni atribuir conclusiones a fuentes que no se
consultaron.

### Fase 4. Análisis individual

Construir perfiles de personas relevantes. Utilizar únicamente
información disponible y marcar los datos desconocidos.

### Fase 5. Compatibilidad y objeciones

Analizar por separado:

- Interés potencial.
- Utilidad potencial.
- Fricciones.
- Alternativas.
- Razones de rechazo.
- Oportunidades de participación.

### Fase 6. Validación

Diseñar experimentos priorizados según:

- Impacto de la incertidumbre.
- Costo de comprobarla.
- Tiempo necesario.
- Capacidad del experimento para refutar la hipótesis.

### Fase 7. Dictamen

Entregar una recomendación razonada:

- **Continuar:** existe evidencia suficiente para avanzar a la siguiente
  prueba o etapa.
- **Modificar:** la idea necesita cambios en problema, solución o
  público.
- **Investigar más:** las incertidumbres críticas impiden una conclusión.
- **Descartar:** la evidencia disponible hace poco razonable continuar en
  la forma actual.

El dictamen no representa una garantía de éxito o fracaso.

------------------------------------------------------------------------

## 10. Sistema de evaluación

No se utilizará un porcentaje de probabilidad de éxito inventado.

Se evaluarán seis dimensiones:

| Dimensión | Qué analiza |
|---|---|
| Necesidad | Importancia y existencia del problema |
| Demanda | Evidencia de interés y compromiso |
| Compatibilidad | Ajuste con las personas estudiadas |
| Diferenciación | Ventaja frente a alternativas |
| Viabilidad | Posibilidad técnica, operativa y económica |
| Accesibilidad | Capacidad de llegar al público |

Cada dimensión incluirá:

- Valoración cualitativa.
- Evidencia disponible.
- Nivel de confianza: bajo, medio o alto.
- Información faltante.
- Riesgos y objeciones.

La confianza de una conclusión será independiente de lo favorable que
resulte la evaluación.

------------------------------------------------------------------------

## 11. Gestión de evidencia e incertidumbre

Toda afirmación relevante se clasificará como:

| Clase | Definición |
|---|---|
| Hecho verificado | Información respaldada por una fuente o evidencia comprobable |
| Declaración | Información comunicada por una persona |
| Observación | Conducta registrada en una situación concreta |
| Inferencia | Interpretación derivada de datos disponibles |
| Hipótesis | Proposición que requiere comprobación |
| Desconocido | Información que no se posee |

Reglas:

1. No completar perfiles con suposiciones silenciosas.
2. No presentar una inferencia como hecho.
3. No utilizar MBTI para deducir rasgos que no se observaron.
4. No equiparar elogios con intención de uso.
5. No equiparar intención declarada con comportamiento real.
6. Explicar qué evidencia podría cambiar una conclusión.
7. Indicar el tamaño y límites de cualquier muestra utilizada.

------------------------------------------------------------------------

## 12. Entregable estándar

Cada análisis completo producirá un informe Markdown con esta
estructura:

1.  **Resumen ejecutivo**
    - Idea evaluada.
    - Problema y solución.
    - Dictamen preliminar.
2.  **Descomposición de la idea**
    - Hechos.
    - Supuestos.
    - Hipótesis.
    - Desconocidos.
3.  **Problema y necesidad**
    - Personas afectadas.
    - Frecuencia e intensidad.
    - Alternativas actuales.
4.  **Público potencial**
    - Personas individuales analizadas.
    - Ocupaciones y contexto.
    - Necesidades y circunstancias.
5.  **Compatibilidad**
    - Posibles motivaciones.
    - Beneficios esperados.
    - Objeciones y barreras.
6.  **Oportunidades**
    - Nichos alternativos.
    - Diferenciación.
    - Mejoras de la propuesta.
7.  **Análisis adversarial**
    - Razones por las que podría fracasar.
    - Evidencia contradictoria.
    - Supuestos más peligrosos.
8.  **Plan de validación**
    - Hipótesis prioritarias.
    - Experimentos.
    - Métricas y criterios.
9.  **Dictamen final**
    - Continuar, modificar, investigar más o descartar.
    - Justificación.
    - Nivel de confianza.
    - Próximo paso recomendado.

------------------------------------------------------------------------

## 13. Arquitectura técnica de la Skill

La implementación será modular y seguirá las recomendaciones de Claude
Skills.

``` text
idea-validator/
├── SKILL.md
├── references/
│   ├── research-methodology.md
│   ├── mbti-catalog.md
│   ├── occupation-catalog.md
│   ├── traits-catalog.md
│   ├── jobs-to-be-done.md
│   ├── customer-discovery.md
│   ├── evidence-and-biases.md
│   └── evaluation-framework.md
├── workflows/
│   ├── analyze-project.md
│   ├── analyze-person.md
│   ├── person-project-fit.md
│   ├── challenge-idea.md
│   └── validation-plan.md
└── templates/
    ├── project-report.md
    ├── individual-profile.md
    └── experiment-card.md
```

### Responsabilidad de cada nivel

- `SKILL.md`: identidad, activación, principios, selector de flujo y
  reglas generales.
- `references/`: conocimiento metodológico y catálogos.
- `workflows/`: procedimientos especializados.
- `templates/`: formatos de salida reutilizables.

No se requiere una base de datos ni backend para el MVP. La búsqueda web
se utilizará cuando esté disponible y sea pertinente. Los scripts serán
opcionales y se incorporarán únicamente para tareas deterministas.

------------------------------------------------------------------------

## 14. Requisitos no funcionales

- **Rigor:** no inventar fuentes, estadísticas ni evidencia.
- **Transparencia:** mostrar incertidumbre y límites.
- **Modularidad:** permitir ampliar catálogos y metodologías.
- **Consistencia:** mantener el mismo flujo y criterios entre análisis.
- **Eficiencia:** consultar referencias solo cuando sean necesarias.
- **Neutralidad:** no favorecer la idea por entusiasmo del creador.
- **Trazabilidad:** conectar conclusiones con evidencias o hipótesis.
- **Privacidad:** evitar recopilar datos personales innecesarios;
  utilizar perfiles anónimos cuando sea posible.
- **No manipulación:** identificar oportunidades de comunicación de valor
  sin explotar vulnerabilidades individuales.

------------------------------------------------------------------------

## 15. Criterios de aceptación del MVP

La Skill se considerará lista para pruebas cuando:

1.  Se active ante solicitudes de evaluación de ideas y proyectos.
2.  Solicite información esencial cuando la idea no esté suficientemente
    definida.
3.  Separe problema, solución, público y supuestos.
4.  Utilice los cinco motores de análisis.
5.  Pueda analizar perfiles incompletos sin inventar datos.
6.  Incluya los 16 tipos MBTI y los catálogos iniciales de ocupaciones y
    rasgos.
7.  Trate MBTI y adjetivos como variables auxiliares.
8.  Identifique alternativas directas e indirectas.
9.  Presente objeciones relevantes aunque contradigan al creador.
10. Proponga experimentos con criterios de éxito y fracaso.
11. Genere el informe estándar.
12. Distinga hechos, declaraciones, observaciones, inferencias e
    hipótesis.

### Casos mínimos de prueba

- Proyecto que el creador considera excelente, pero no tiene evidencia de
  necesidad.
- Problema real con competencia fuerte.
- Nicho pequeño con problema intenso.
- Idea útil sin viabilidad económica clara.
- Persona individual con MBTI desconocido.
- Persona con información contradictoria.
- Perfil cuya ocupación parece relevante, pero no demuestra interés.
- Idea que debe cambiar de público objetivo.
- Proyecto que debería descartarse.

------------------------------------------------------------------------

## 16. Riesgos del diseño y mitigaciones

| Riesgo | Mitigación |
|---|---|
| Estereotipos por MBTI | Tratarlo como dato complementario, nunca como predictor determinista |
| Etiquetas injustas por adjetivos | Exigir contexto, fuente y evidencia |
| Falsa precisión | No generar porcentajes de éxito sin modelo y datos válidos |
| Sesgo de confirmación del creador | Motor adversarial obligatorio |
| Investigación superficial | Priorizar fuentes primarias y señalar vacíos |
| Confundir interés con demanda | Separar opinión, intención, uso y pago |
| Generalizar desde un individuo | Limitar conclusiones a la persona o muestra observada |
| Informe demasiado largo | Resumen ejecutivo y referencias bajo demanda |

------------------------------------------------------------------------

## 17. Hoja de ruta

### Etapa 1 --- Investigación metodológica

Consolidar fuentes y reglas sobre Claude Skills, personalidad,
ocupaciones, JTBD, Customer Discovery y sesgos.

### Etapa 2 --- Especificación de motores

Definir entradas, pasos, preguntas, criterios de salida y ejemplos de
cada motor.

### Etapa 3 --- Construcción

Crear `SKILL.md`, referencias, workflows y plantillas.

### Etapa 4 --- Pruebas

Ejecutar escenarios positivos, negativos, ambiguos y contradictorios.
Revisar consistencia y tendencia a complacer al usuario.

### Etapa 5 --- Ajustes

Corregir instrucciones, mejorar criterios y documentar limitaciones
detectadas.

------------------------------------------------------------------------

## 18. Definición final del producto

IDEA VALIDATOR es una Skill de Claude que ayuda a cuestionar y validar
ideas antes de desarrollarlas. Analiza necesidades, alternativas y
personas concretas; utiliza personalidad, ocupación y rasgos como
contexto complementario; identifica oportunidades y barreras; y propone
experimentos para comprobar si una idea realmente aporta valor.

Su éxito no se medirá por cuántas ideas aprueba, sino por su capacidad
para detectar errores de planteamiento, revelar oportunidades que el
creador no había visto y reducir decisiones basadas únicamente en
intuición.

**La Skill debe estar dispuesta a decir «esta idea no parece resolver un
problema suficientemente importante» y también debe poder explicar qué
tendría que cambiar para que sí lo hiciera.**
