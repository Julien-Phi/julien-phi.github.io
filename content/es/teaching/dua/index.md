---
title: "Portafolio DUA: rediseño inclusivo de la Práctica 1 de Electrónica I"
summary: Portafolio final de la microcredencial «DUA 3.0 en Educación Superior» (2026). Cómo transformé una práctica de laboratorio de electrónica con el Diseño Universal para el Aprendizaje.
date: 2026-12-09
reading_time: true
share: false
show_breadcrumb: true
toc: true
---

**Portafolio de Diseño de una Experiencia de Aprendizaje Inclusiva**, elaborado para la microcredencial «DUA 3.0 en Educación Superior».

| | |
| --- | --- |
| **Nombre** | Julien Philippe |
| **Institución** | Pontificia Universidad Católica Madre y Maestra (PUCMM), República Dominicana |
| **Asignatura o contexto** | IEL-222-P Electrónica I – Laboratorio, carrera de Ingeniería Electrónica |
| **Experiencia rediseñada** | Práctica 1 «Uso del osciloscopio con circuitos RC en DC» y la evaluación de sus resultados |
| **Fecha** | Diciembre de 2026 |

Este portafolio reúne las evidencias que construí en los módulos 0 a 6 (cada una se puede descargar en PDF accesible) y explica, para cada decisión, qué barrera atiende, qué cambió y cómo sabré si funciona.

| Módulo | Evidencia (PDF) | Dónde se usa en este portafolio |
| --- | --- | --- |
| 0. Proyecto | [Ficha inicial del proyecto](DUA_M0_Ficha_inicial_proyecto.pdf) | [1. Contextualización](#1-contextualización-de-la-experiencia) |
| 1. Diagnóstico | [Mapa de barreras y oportunidades](DUA_M1_Mapa_barreras_oportunidades.pdf) | [2. Diagnóstico de barreras](#2-diagnóstico-de-barreras) |
| 2. Recursos | [Ficha de análisis y rediseño del recurso](DUA_M2_Analisis_rediseno_recurso.pdf) | [3. Recursos y representación](#3-recursos-y-representación) |
| 3. Actividades | [Actividad inclusiva rediseñada y su consigna](DUA_M3_Actividad_inclusiva.pdf) | [4. Actividades y formas de expresión](#4-actividades-y-formas-de-expresión) |
| 4. Compromiso | [Plan de compromiso y participación](DUA_M4_Plan_compromiso.pdf) | [5. Estrategias de compromiso](#5-estrategias-de-compromiso) |
| 5. Evaluación | [Rediseño de la evaluación y rúbrica adaptada](DUA_M5_Rediseno_evaluacion.pdf) | [6. Evaluación inclusiva](#6-evaluación-inclusiva) |
| 6. Integración | [Mapa de la experiencia integrada](DUA_M6_Mapa_experiencia_integrada.pdf) | [8. Justificación](#8-justificación-de-las-decisiones) y [9. Plan de implementación](#9-plan-de-implementación) |

## 1. Contextualización de la experiencia

### Asignatura y experiencia seleccionada

La experiencia es la **Práctica 1** del laboratorio de **Electrónica I (IEL-222-P)**, de la carrera de Ingeniería Electrónica (Escuela de Ingeniería Mecánica y Eléctrica, Facultad de Ciencias e Ingeniería de la PUCMM). Es la primera práctica del curso: en ella las y los estudiantes miden resistencias y capacitores con el multímetro, montan un circuito RC serie, observan la carga del capacitor con el osciloscopio, determinan la constante de tiempo τ, repiten la medida con dos capacitores en paralelo y simulan el circuito en LTspice. Después, cada equipo comunica sus resultados.

### Participantes y contexto

Estudiantes de 2.º año de Ingeniería Electrónica (algunos de 3.er año), en grupos de hasta 12 personas organizados en equipos estables de 2 o 3, que ellos mismos eligen al inicio de la asignatura. Su base teórica, su familiaridad con los instrumentos y con LTspice, y su ritmo de trabajo son variables. La lengua de trabajo es el español, pero las pantallas y la documentación de los instrumentos están en inglés.

### Modalidad, duración y alcance

Presencial: una sesión de 3 horas en el laboratorio, con el docente y un auxiliar, y unas 2 horas de trabajo autónomo para comunicar los resultados, con entrega una semana después. Cada mesa dispone de un multímetro, una fuente de voltaje y un osciloscopio digital Keysight.

En la primera versión de la ficha, el proyecto abarcaba todas las prácticas del laboratorio. Siguiendo la retroalimentación recibida en la microcredencial, lo acoté a **una sola práctica y su evaluación**, para que cada decisión pudiera observarse y comprobarse. La Práctica 1 es la mejor candidata: introduce el osciloscopio y la metodología de medida que se reutilizan en todas las prácticas siguientes.

### Propósito de aprendizaje

Al final de la práctica, las y los estudiantes deben ser capaces de:

- determinar experimentalmente la constante de tiempo τ de un circuito RC con el osciloscopio, **con su incertidumbre**;
- compararla con el valor teórico, con el valor calculado a partir de R y C medidos con el multímetro y con la simulación en LTspice;
- explicar con argumentos físicos las diferencias observadas y el efecto de un segundo capacitor en paralelo;
- **justificar individualmente** el método utilizado y trabajar en equipo.

### El reto de diseño

Observaba dos situaciones concretas. Primero, la mayoría llegaba a la sesión **sin preparación**: la introducción oral del docente era su primer contacto con el tema y, durante el montaje, muchos no sabían qué debían observar ni por qué. Segundo, el **análisis de los resultados quedaba superficial**: el objetivo implícito era obtener los valores y terminar; en los informes se reportaban los valores sin interpretarlos ni compararlos con el cálculo teórico o con la simulación.

*Evidencia: [Ficha inicial del proyecto (Módulo 0, PDF)](DUA_M0_Ficha_inicial_proyecto.pdf), versión revisada del 25 de noviembre de 2026.*

## 2. Diagnóstico de barreras

### Variabilidad considerada

- **Conocimientos previos**: varían según cómo se consolidaron los contenidos de la clase teórica; también varía la familiaridad con los instrumentos y con LTspice.
- **Ritmos**: los equipos avanzan a ritmos distintos en el montaje, la medida y la búsqueda de fallos.
- **Participación**: dentro de cada equipo, los roles (montaje, medida, simulación, redacción) pueden repartirse de manera desigual, lo que concentra ciertos aprendizajes en algunas personas.
- **Lengua**: el vocabulario técnico de los instrumentos está en inglés.
- **Acceso a tecnología**: los equipos del laboratorio están disponibles en la sesión, pero el trabajo en casa (LTspice, producción del informe) requiere una computadora, cuyo acceso puede variar.
- **Expresión de lo aprendido**: se concentraba en un único informe escrito grupal.

### Fortalezas de partida

La práctica ya contaba con un ecosistema de apoyo amplio: rúbrica y cronograma publicados desde el inicio, fichas metodológicas (plantilla de informe, presentación de resultados, incertidumbre de medida), tutoría semanal de 1 hora, taller inicial de LTspice, retroalimentación con posibilidad de reentrega y grupos reducidos con docente y auxiliar. El rediseño conserva todo esto.

### Barreras prioritarias

Formulé las barreras como **condiciones del diseño**, no como carencias del estudiantado:

| Barrera prioritaria | Principio DUA | Por qué requiere atención |
| --- | --- | --- |
| **B1. Nada activa los conocimientos previos antes del montaje.** La información esencial llegaba solo por la introducción oral y por una hoja manuscrita escaneada, poco legible e inaccesible. | Representación | Es la condición de base: sin ella, la sesión se convierte en la ejecución mecánica de una hoja. |
| **B2. El propósito queda implícito y el éxito visible es «terminar».** No hay hitos durante la sesión y la retroalimentación llega una semana después, cuando ya no se puede volver a medir. | Compromiso; Acción y expresión | Explica la prisa y el análisis superficial; los errores de lectura de τ se descubren tarde. |
| **B3. Una única vía para demostrar el aprendizaje: el informe escrito grupal.** La rúbrica valoraba en parte el respeto de la plantilla y no reconocía la comprensión de cada integrante. | Acción y expresión | La nota reflejaba la redacción y la dinámica del equipo más que la comprensión de cada persona. |

### Evidencias utilizadas

El diagnóstico se apoya en mis observaciones durante las sesiones (llegada sin preparación, prisa por terminar, cambios al azar ante un fallo, pocas preguntas durante la sesión), en lo que observo al corregir los informes (valores reportados sin interpretación), en comentarios de estudiantes sobre la utilidad del intercambio en grupo y en el contraste entre el propósito declarado («establecer estrategias para recoger datos») y una hoja que guiaba paso a paso. El reparto desigual de los roles dentro de los equipos es un indicio que todavía debo confirmar con observación sistemática.

### Oportunidades de mejora

1. Una fase de preparación y de arranque colaborativo: trabajo previo breve y puesta en común al inicio.
2. Hacer explícita la metodología de medida y de análisis (incertidumbre, comparación teoría–medida–simulación).
3. Abrir otras formas de comunicar los resultados y hacer visible la comprensión individual.

*Evidencia: [Mapa inicial de barreras y oportunidades (Módulo 1, PDF)](DUA_M1_Mapa_barreras_oportunidades.pdf).*

## 3. Recursos y representación

### El recurso original y sus barreras

El recurso central de la práctica era una **hoja de instrucción manuscrita de una página, escaneada en PDF**.

![Hoja de instrucción original de la Práctica 1: una página manuscrita y escaneada, en dos columnas unidas por flechas, con los objetivos, el procedimiento numerado, esquemas de circuitos RC dibujados a mano y curvas de carga del capacitor con la marca de 0,63 V. El texto es denso y difícil de leer.](practica1-original.jpg "Antes: la hoja de instrucción original, una página manuscrita y escaneada, sin capa de texto.")

Tenía fortalezas (brevedad, objetivos explícitos, esquemas y curvas esperadas, tres preguntas de argumentación), pero también barreras:

- **Percepción**: escritura manual con subíndices difíciles de distinguir; imagen sin texto, que no se puede buscar, ampliar sin pérdida ni leer con un lector de pantalla; orden de lectura poco evidente; esquemas a mano sin relación visual con los instrumentos reales; ninguna advertencia sobre el riesgo de cortocircuito al conectar las pinzas de tierra de las sondas.
- **Lenguaje y símbolos**: abreviaturas sin explicar («Det», «osc», «Horiz»), notación irregular de τ, instrucciones ambiguas sobre el interruptor, ajustes del osciloscopio condensados y términos en inglés sin equivalente.
- **Comprensión**: no remitía a recursos de repaso; la relación entre la teoría y la medida (por qué τ corresponde al 63 %) quedaba implícita; no se pedían incertidumbres ni se organizaba la comparación de resultados.

### Alternativas para percibir la información

Transcribí la hoja a un **documento estructurado** (Word y PDF etiquetado), con títulos jerarquizados y pasos numerados del 1.° al 32.°. Los esquemas a mano se sustituyeron por **12 figuras numeradas** que combinan el esquema eléctrico con la foto del instrumento real, con leyenda y texto alternativo, y por tablas para el equipamiento, la documentación, las medidas y los ajustes del osciloscopio.

### Apoyos para el lenguaje, los símbolos y la comprensión

- **Glosario español–inglés** de 13 términos que relaciona el vocabulario de la hoja con el de las pantallas y los manuales.
- Lenguaje revisado: instrucciones en infinitivo, abreviaturas desarrolladas, notación única (τ, τ′, V~S~, V~R~, V~C~) y el interruptor explicado con una figura.
- **Revisión de la teoría** con las relaciones esenciales (capacitor como circuito abierto en DC, V~C~(t), τ = RC, 63 %, 5τ) y un objetivo de medida explícito: valor estimado ± incertidumbre.
- **Trabajo previo** («Antes de la sesión»): repaso con recursos de acceso libre en varios formatos, simulación del circuito en LTspice y preguntas de activación que se ponen en común al inicio.
- **Análisis guiado**: cálculo de incertidumbres paso a paso y una tabla de síntesis que compara τ según el método (teórico, multímetro, osciloscopio, LTspice).
- Un **recuadro de advertencia** sobre las pinzas de tierra, con una configuración correcta y otra incorrecta.

![Página 3 de la hoja rediseñada: una tabla de glosario con tres columnas (término en español, término en inglés de los instrumentos y significado breve), la lista de entregables esperados y la sección «Antes de la sesión (trabajo previo)», con viñetas que remiten al glosario, a capítulos de libros de acceso libre y a la simulación en LTspice.](practica1-v7-p3.jpg "Después (hoja versión 7, página 3): glosario español–inglés y trabajo previo con recursos de acceso libre.")

![Página 7 de la hoja rediseñada: pasos numerados del 9.° al 14.°, con dos tablas para registrar las medidas de voltaje y corriente y una figura que muestra el esquema del circuito RC junto a las conexiones reales del multímetro, con el interruptor SW1 en sus posiciones ON y OFF.](practica1-v7-p7.jpg "Después (hoja versión 7, página 7): pasos numerados, tablas de registro y una figura que une el esquema y el montaje real.")

### Cambios y mejora esperada

| Aspecto | Recurso original | Recurso rediseñado |
| --- | --- | --- |
| Formato | Una página manuscrita escaneada (imagen) | Documento estructurado en Word y PDF etiquetado, pasos 1.° a 32.° |
| Preparación previa | Ninguna; introducción oral en la sesión | Trabajo previo con recursos de acceso libre, simulación y preguntas de activación |
| Lenguaje y símbolos | Abreviaturas, notación variable, inglés sin explicar | Lenguaje revisado, notación única, glosario español–inglés |
| Montaje | Esquemas a mano alzada sin leyenda | 12 figuras con foto real, leyenda y texto alternativo; tablas de ajustes |
| Seguridad | No se mencionaba | Recuadro de advertencia sobre las pinzas de tierra |
| Análisis | Tres preguntas y el error en % | Incertidumbres guiadas y comparación de cuatro valores de τ |
| Acceso digital | Imagen sin texto | Texto real, textos alternativos, idioma definido, enlaces descriptivos |

Los objetivos, el circuito, los valores de los componentes, los instrumentos y el nivel de exigencia no cambian: los apoyos aclaran el lenguaje y el montaje, pero no sustituyen el razonamiento. La hoja puede consultarse antes, durante y después de la sesión sin depender de la explicación oral.

**El costo del rediseño.** La hoja pasa de 1 a 15 páginas, lo que aumenta la carga de lectura. Para compensarlo, las instrucciones clave están en negrita, la teoría se limita a lo esencial y la parte V es opcional. Descarté producir versiones alternativas completas (audio o video): un único documento accesible, que se puede ampliar, buscar y leer con un lector de pantalla, atiende las barreras identificadas.

*Evidencia: [Ficha de análisis y rediseño del recurso (Módulo 2, PDF)](DUA_M2_Analisis_rediseno_recurso.pdf); [hoja original manuscrita (PDF)](/docs/curso-iel222/Practica1_IEL222P_original_manuscrita.pdf); la versión 7 se muestra en el anexo 2 de la ficha.*

## 4. Actividades y formas de expresión

### Meta y actividad

La actividad central es la **determinación experimental de τ, con uno y con dos capacitores en paralelo, y la comunicación de los resultados**. La meta es la calidad de la medida, del análisis y de la comunicación técnica; el informe escrito extenso era la forma tradicional de demostrarla, pero no forma parte de la meta.

Rediseñé la actividad para atender dos barreras de acción y expresión: la única vía de demostración (B3) y el poco andamiaje para planificar y monitorear la medida, con retroalimentación tardía (B2).

### Formas de participación e interacción

- **Plan de medida antes del montaje**: el equipo elige su punto de partida (cálculo teórico o simulación del trabajo previo) para anticipar τ, las escalas, la conexión de las tierras y los riesgos.
- **Roles elegidos y rotativos**: montaje, osciloscopio y medida, simulación, registro y análisis; cada integrante asume al menos dos, registrados en una matriz de contribuciones.
- **Núcleo común y extensiones**: todo el grupo realiza las partes I a V de la hoja; quien avanza más rápido puede aplicar un segundo método para τ o resolver una pregunta bono.
- **Aplicación real**: cada equipo elige un sistema donde una constante de tiempo RC sea determinante (antirrebote, temporizador, filtro…) y explica qué valor de τ requiere.

### Opciones para comunicar el aprendizaje

| Opción | Descripción | Límites |
| --- | --- | --- |
| A. Informe técnico escrito | Basado en la plantilla de informe del curso | Máximo 8 páginas sin anexos |
| B. Presentación oral | Ante la clase, en una fecha asignada con antelación; intervienen todos los integrantes | 8 min + 4 min de preguntas; máximo 8 diapositivas |
| C. Video narrado | Grabación sencilla de diapositivas o de pantalla con voz, sin edición; subtítulos automáticos si es posible | Máximo 8 min |

**Común a las tres opciones**: el mismo contenido obligatorio (curvas con τ señalado; τ y τ′ con su incertidumbre; tabla de comparación de los cuatro valores; explicación de las diferencias y del efecto del segundo capacitor; respuestas a las preguntas; aplicación real; conclusión), el mismo **anexo de datos** (tablas, capturas del osciloscopio, cálculos de incertidumbre, archivo de LTspice), la misma rúbrica y una carga de trabajo equivalente. El anexo de datos impide que la forma sustituya al análisis.

Además, **cada integrante explica en un minuto, en la mesa**, un aspecto del método, una decisión o un resultado (Hito 2). Así la comprensión individual se hace visible sin añadir un producto extenso.

### Apoyos para planificar, organizar y dar seguimiento

| Momento | Pasos | Punto de revisión |
| --- | --- | --- |
| Antes de la sesión | Trabajo previo de la hoja: repaso, simulación, preguntas de activación | — |
| Inicio (≈ 25 min) | Puesta en común; plan de medida en equipo | **Hito 1**: revisión breve del plan por el docente |
| Desarrollo (≈ 2 h) | Medidas con el multímetro; carga con uno y con dos capacitores; tabla provisional, con rotación de roles | **Hito 2**: explicación individual con comentario inmediato; se puede repetir antes del cierre |
| Cierre (≈ 15 min) | Puesta en común de los valores de τ; elección del formato | — |
| Después (7 días) | Simulación con los valores medidos, incertidumbres, comparación, producción y autoevaluación | **Hito 3** (opcional, hasta el día 3): comentario breve sobre el análisis |

Los apoyos son graduados y orientan sin resolver: plantilla del plan de medida, lista de verificación ligada a los criterios, guía de presentación oral y de video, **ejemplo anotado** de análisis con otros valores (muestra el nivel de razonamiento esperado sin dar la respuesta) y plantilla de tabla de incertidumbre. Las herramientas de análisis son libres (hoja de cálculo, Python, MATLAB o a mano) y los datos del osciloscopio pueden exportarse por USB.

*Evidencia: [Ficha de rediseño de la actividad inclusiva (Módulo 3, PDF)](DUA_M3_Actividad_inclusiva.pdf), con la consigna final y los anexos A a F.*

## 5. Estrategias de compromiso

El plan de compromiso parte de cuatro barreras observadas en la sesión: el propósito implícito (E1), una participación que depende de la dinámica de cada equipo (E2), un desafío único con un progreso invisible (E3) y una relación difícil con el error y con la exposición (E4).

### Sentido y relevancia

- **Apertura «¿Para qué sirve τ?»** (5 min): un caso real (retardo de encendido, antirrebote de un pulsador, filtro de una fuente) y dónde reaparece la constante de tiempo en el resto de la carrera. Las respuestas del grupo quedan en la pizarra y se retoman al cierre.
- **El rigor como práctica profesional**: una regla escrita en la pizarra, «una medida bien documentada vale más que una medida rápida».
- **Aplicación real** elegida por cada equipo según sus intereses.
- El glosario español–inglés reconoce el inglés técnico como un obstáculo que se apoya, no como un requisito previo.

### Elección y participación

Las elecciones cambian el camino, no el destino: punto de partida del plan de medida, reparto de los roles, ruta de profundización, formato de comunicación y forma de participar en el intercambio inicial (en voz alta, por escrito o de forma anónima).

### Esfuerzo, colaboración y pertenencia

- **Acuerdos de equipo** en la primera práctica (cómo se reparten la palabra y los roles, cómo deciden, qué hacen si alguien falta), revisados a mitad del periodo.
- Intercambio **«pensar–en pareja–compartir»** y **buzón de preguntas anónimas**: nadie es interpelado en frío.
- **Tablero de progreso** en la pizarra y **reto de predicción** de τ′ antes de conectar el segundo capacitor, sin calificación.
- **Tarjetas de color** en cada mesa (verde: avanzamos; amarilla: tenemos una duda; roja: estamos bloqueados) para pedir ayuda sin exponerse ante la clase, y una **guía rápida de diagnóstico de fallos** para recorrer antes de levantar la tarjeta roja.
- **Hito 2 sin amenaza**: las preguntas posibles se conocen de antemano, la explicación es en la mesa y no ante la clase, y puede repetirse.
- **Puesta en común sin clasificación**: la dispersión de los valores de τ entre equipos se presenta como información sobre la medida, no como un error de quien la obtuvo.

### Reflexión y autorregulación

Una autoevaluación breve al final del trabajo previo, una pausa de equipo a mitad de sesión («¿todos hemos rotado?, ¿cómo vamos con el tiempo?») y un **boleto de salida** de 3 minutos: qué entendí hoy, qué dificultad encontré y cómo la abordé, qué apoyo necesito. Reviso los boletos cada semana para ajustar la sesión siguiente.

*Evidencia: [Plan de compromiso y participación (Módulo 4, PDF)](DUA_M4_Plan_compromiso.pdf), con los acuerdos de equipo, el boleto de salida y la guía de diagnóstico de fallos.*

## 6. Evaluación inclusiva

### Punto de partida

La práctica se evaluaba con **un informe escrito grupal**, entregado una semana después, con una rúbrica de seis criterios. Al analizar su alineación encontré tres problemas: la evidencia no mostraba la comprensión de cada integrante; el respeto de la plantilla y la ortografía intervenían en cuatro de los seis criterios, de modo que la rúbrica no podía aplicarse a otra forma de comunicar los mismos resultados; y la retroalimentación llegaba cuando ya no se podía volver a medir.

### Evidencias y criterios

El rediseño usa **dos evidencias complementarias**, con los mismos criterios para todo el grupo:

- **De equipo**: la comunicación de los resultados en el formato elegido, siempre con el anexo de datos.
- **Individual**: la explicación de cada integrante en el Hito 2.

Adapté la rúbrica del curso conservando sus cinco niveles, su escala sobre 10 y su bonus científico:

| Criterio | Peso antes | Peso ahora | Cambio |
| --- | --- | --- | --- |
| 1. Cálculos y resultados | 20 % | 20 % | Sin cambio de fondo |
| 2. Resultados y unidades | 10 % | 10 % | Ya no exige «respetar la plantilla» |
| 3. Gráficas y análisis | 20 % | 15 % | Se centra en la calidad de la representación |
| 4. Interpretación científica | 25 % | 25 % | Descriptores precisados (incertidumbres, causas físicas verificables) |
| 5. Respuestas a las preguntas | 10 % | 10 % | Descriptores precisados |
| 6. Comunicación técnica | 15 % («Presentación y ortografía») | 10 % | Aplicable a cualquier formato |
| 7. Comprensión individual | — | 10 % | Nuevo: nivel de la explicación al cierre del Hito 2 |

Cada criterio indica también lo que **no** evalúa, para evitar dobles penalizaciones. No se califican el diseño de las diapositivas ni la edición del video.

### Apoyos y retroalimentación

Los criterios, el ejemplo anotado, la lista de verificación y las **preguntas posibles del Hito 2** se publican desde el trabajo previo. La retroalimentación se adelanta: una pregunta sobre el plan de medida (Hito 1), un comentario individual inmediato (Hito 2), un comentario opcional sobre el análisis hasta el día 3 (Hito 3) y, tras la entrega, para cada criterio, una fortaleza, una evidencia observada y un siguiente paso. La **reentrega única** se califica por el nivel final alcanzado, sin promediarla con la primera versión.

Un ejemplo de retroalimentación sobre el criterio 4:

> **Evidencia observada.** En la tabla de comparación, el equipo reporta τ = 33,5 ms con el osciloscopio y 30,8 ms con los valores nominales (+8,8 %), y concluye que «la diferencia se debe a errores humanos», sin indicar la incertidumbre de la lectura ni considerar la tolerancia del capacitor.
>
> **Próxima acción.** Calculen la incertidumbre de τ medido con el osciloscopio y comprueben si el intervalo incluye el valor obtenido con R y C medidos. Después, propongan una causa física verificable de la diferencia (por ejemplo, la tolerancia del capacitor) e indiquen cómo la comprobarían.

### Cómo se mantiene el rigor

Las opciones cambian el medio, no el constructo: el mismo contenido obligatorio, el mismo anexo de datos y la misma rúbrica para las tres. El criterio de mayor peso sigue siendo la interpretación científica, y la explicación individual añade una exigencia que antes no existía: cada integrante debe poder justificar el método. La comunicación escrita técnica sigue trabajándose en las demás prácticas del curso.

*Evidencia: [Rediseño del sistema de evaluación (Módulo 5, PDF)](DUA_M5_Rediseno_evaluacion.pdf), con la rúbrica adaptada, la escala formativa y las preguntas del Hito 2.*

## 7. Criterios de accesibilidad

### Documentos, imágenes y estructura

En la hoja versión 7:

- textos alternativos en las 15 imágenes y en los 2 logotipos del encabezado;
- idioma del documento definido en español (estaba en francés, lo que hacía que un lector de pantalla leyera con pronunciación francesa) y términos en inglés marcados como tales;
- estilos de título para la navegación, título del documento en sus propiedades y fila de encabezado en las tablas;
- comprobador de accesibilidad de Word sin problemas detectados y exportación a PDF etiquetado.

### Video o audio

La práctica no usa materiales audiovisuales propios. En la opción C (video narrado) se piden subtítulos automáticos cuando la herramienta lo permite, y en las opciones B y C se admite el dictado por voz.

### Contraste, lenguaje, enlaces y navegación

- Contraste del texto del recuadro de advertencia corregido de 2,3:1 a 5,1:1; la advertencia combina icono, título y texto, de modo que no depende solo del color.
- Enlaces con texto descriptivo («OpenStax, acceso libre en línea») en lugar de «aquí».
- Lenguaje inclusivo («las y los estudiantes»), notación única y glosario.

### Este portafolio

Publiqué el portafolio como página web para que pueda leerse en cualquier dispositivo, con un lector de pantalla y en modo claro u oscuro. Tiene una jerarquía real de títulos, una tabla de contenidos, tablas con fila de encabezado, enlaces descriptivos y texto alternativo en las tres imágenes; no contiene datos que identifiquen a estudiantes. Lo revisé con el verificador automático axe-core (criterios WCAG 2.1, niveles A y AA), en modo claro y en modo oscuro, y corregí la única incidencia detectada (el nombre accesible del botón de idioma no incluía el texto visible). Una verificación automática no sustituye una revisión con personas usuarias de lectores de pantalla.

*Evidencia: sección C de la [ficha del Módulo 2 (PDF)](DUA_M2_Analisis_rediseno_recurso.pdf) (comprobación de accesibilidad); informe del verificador axe-core sobre esta página (0 incidencias). Los documentos descargables de este portafolio son PDF etiquetados, con texto seleccionable y estructura de títulos.*

## 8. Justificación de las decisiones

### Matriz de decisiones

| Barrera | Decisión DUA 3.0 | Cambio | Evidencia | Mejora esperada |
| --- | --- | --- | --- | --- |
| B1. Hoja manuscrita escaneada e inaccesible | 1.1 Personalizar la presentación; 2.1 Clarificar vocabulario y símbolos; 2.3 Comprensión entre lenguas | Documento estructurado, figuras con foto real, notación única, glosario español–inglés | Hoja original frente a hoja versión 7 | Información legible y consultable antes, durante y después de la sesión, también con lector de pantalla |
| B1. Nada activa los conocimientos previos | 3.1 Conectar con los conocimientos previos; 1.2 Múltiples formas de percibir | Trabajo previo con recursos de acceso libre, simulación y preguntas de activación, puestas en común al inicio | Sección «Antes de la sesión» de la hoja | Llegar con una referencia teórica y saber qué observar durante el montaje |
| B2. Metodología de medida y análisis no guiada | 3.2 Destacar patrones y relaciones; 6.2 Anticipar y planificar los desafíos | Plan de medida, incertidumbres guiadas, tabla de comparación, ejemplo anotado | Plan de medida; ejemplo anotado; tabla de síntesis | Un análisis con incertidumbres y causas físicas, no solo valores reportados |
| B2. Propósito implícito; el éxito es «terminar» | 7.2 Optimizar la relevancia; 8.1 Aclarar el propósito de las metas | Apertura «¿Para qué sirve τ?», aplicación real, regla del rigor, tablero de progreso | Plan de compromiso | La sesión se usa para medir bien y empezar el análisis, no para terminar rápido |
| B2. Retroalimentación tardía | 6.4 Dar seguimiento al progreso; 8.5 Retroalimentación orientada a la acción | Hitos 1, 2 y 3; reentrega calificada por el nivel final | Secuencia de la actividad; plan de retroalimentación | Errores detectados cuando todavía se puede volver a medir |
| B3. Única vía de expresión, grupal | 5.1 Múltiples medios para comunicar; 5.4 Abordar sesgos en los modos de expresión | Tres formatos con contenido, anexo de datos y criterios comunes; explicación individual en el Hito 2 | Consigna final; rúbrica adaptada | Comprensión de cada integrante visible; otras formas de comunicar con la misma exigencia |
| B3. Criterios ligados al formato del informe | 5.4 Abordar sesgos en los modos de expresión | Rúbrica adaptada: comunicación técnica aplicable a cualquier formato y criterio de comprensión individual | Rúbrica original frente a rúbrica adaptada | La misma vara para las tres opciones |
| E2 y E4. Participación desigual y temor al error | 7.4 Abordar amenazas; 8.3 Colaboración e interdependencia; 8.4 Pertenencia | Acuerdos de equipo, roles rotativos, tarjetas de color, guía de fallos, Hito 2 sin exposición | Plan de compromiso y sus anexos | Todas las personas participan en la medida y piden ayuda sin exponerse |

### Principios que orientaron las decisiones

Busqué un equilibrio entre **elección, apoyo y desafío**. Las opciones (formato, herramientas, punto de partida, roles, extensiones) solo se ofrecen donde la forma no forma parte de la meta; el **núcleo común** (partes I a V de la hoja, incertidumbre obligatoria, comparación de cuatro valores, explicación individual) es el mismo para todo el grupo. Los apoyos orientan sin resolver: el ejemplo anotado usa otros valores, la guía de fallos ordena el diagnóstico pero no lo hace, y ante una tarjeta roja se responde primero con una pregunta.

También descarté decisiones: no produje versiones en audio o video de la hoja ni códigos QR, y no modifiqué los valores ni el procedimiento experimental, para conservar el propósito académico.

### Antes y después

La evolución puede seguirse en tres versiones del mismo recurso: la hoja manuscrita original, la hoja versión 7 (recursos y representación) y la hoja versión 8, que integra la actividad, el compromiso y la evaluación en un solo documento (ver la sección 9).

## 9. Plan de implementación

### Ajustes prioritarios

Al integrar los módulos en el mapa de la experiencia aparecieron tres desconexiones: las decisiones estaban en documentos separados, la rúbrica adaptada nunca se había aplicado y el tiempo de la sesión no se había comprobado. De ahí salen tres ajustes:

1. **Una sola hoja para el estudiantado (realizado).** La hoja versión 8 integra una sección «Cómo se evalúa esta práctica» (hitos, formatos, siete criterios con sus pesos) y, en anexos, el plan de medida, las preguntas del Hito 2, la matriz de contribuciones, la guía de fallos y la lista de verificación.
2. **Calibrar la rúbrica** con el auxiliar antes de la primera corrección: calificar por separado dos o tres productos de formatos distintos y algunas explicaciones del Hito 2, comparar los niveles y precisar los descriptores; repetir a mitad del periodo.
3. **Un guion de sesión cronometrado**: integrar las preguntas de activación en el plan de medida, hacer el Hito 2 durante los tiempos de espera del montaje, dejar la simulación con los valores medidos para después de la sesión y usar un boleto de salida digital.

### Acciones, recursos y responsables

| Cuándo | Acción | Responsable y recursos |
| --- | --- | --- |
| Antes del ciclo | Publicar la hoja versión 8 (Word y PDF etiquetado) y la rúbrica en la PVA; preparar tarjetas, tablero y boleto de salida | Docente; documentos ya elaborados |
| Antes de la primera corrección | Calibración de la rúbrica | Docente y auxiliar |
| Práctica 1 | Primera implementación con el guion cronometrado y los acuerdos de equipo | Docente y auxiliar; pizarra, tarjetas, formulario |
| Mitad del periodo | Encuesta anónima breve; revisión de los acuerdos de equipo; segunda calibración | Docente; MS Forms |
| Final del periodo | Encuesta final; comparación con los informes del periodo anterior; decisión de extender el formato | Docente |

No requiere recursos adicionales: pizarra, tarjetas, formularios y documentos ya disponibles. La tutoría semanal de 1 hora, a la que se puede asistir con la computadora, cubre el acceso a LTspice fuera del laboratorio.

### Riesgos y limitaciones previstos

- **Tiempo**: las actividades añadidas suman entre 50 y 60 minutos en una sesión de 3 horas. El guion cronometrado y el cierre común a hora fija deben proteger el tiempo de medida.
- **Carga de lectura**: la hoja tiene ahora 15 páginas; queda por comprobar si el trabajo previo se realiza.
- **Fiabilidad del criterio 7**: se basa en una explicación breve; la calibración entre docente y auxiliar es la condición para que sea justo.
- **Equivalencia de los formatos**: hay que verificar que las presentaciones orales (unos 12 minutos por equipo, dos como máximo por sesión) caben en el calendario y que las calificaciones no dependen del formato elegido.

### Cómo observaré el efecto de los cambios

- Proporción de equipos que llegan con el trabajo previo y el plan de medida hechos.
- Proporción de equipos que completan las partes I a IV durante la sesión (meta: al menos el 80 %).
- Explicaciones del Hito 2 completas al primer intento y al cierre.
- Niveles en interpretación científica y en cálculos con incertidumbre, comparados con los informes del periodo anterior.
- Diferencia de niveles entre correctores (meta: un nivel como máximo) y distribución de las notas según el formato.
- Boletos de salida y encuesta anónima: relevancia percibida, seguridad para preguntar, utilidad de los apoyos.

### Próximo ajuste previsto

Después de la primera implementación revisaré el tiempo real de cada momento de la sesión y la calidad de las explicaciones del Hito 2 antes de llevar el formato a las demás prácticas del laboratorio de Electrónica I, y luego a Electrónica II (IEL-321-P) y a Sistemas Electrónicos Lineales (IEL-325-P).

*Evidencia: [Mapa de la experiencia integrada (Módulo 6, PDF)](DUA_M6_Mapa_experiencia_integrada.pdf); [hoja de instrucción versión 8 (PDF)](/docs/curso-iel222/Practica1_IEL222P_v8.pdf).*

## 10. Reflexión profesional

### La transformación más significativa

El cambio de mirada sobre la falta de preparación. Antes la atribuía a las y los estudiantes; el diagnóstico me mostró que era también una condición del diseño: si la información esencial llegaba solo oralmente al inicio de la sesión, con una hoja difícil de leer, llegar sin preparación era la opción más razonable. Rediseñar la hoja y el arranque de la sesión atiende esa condición sin bajar la exigencia.

### La decisión más difícil

Ofrecer otras formas de comunicar los resultados que el informe escrito, en una disciplina donde el informe de laboratorio es la norma. Temía perder rigor. La respuesta fue separar el **contenido** de la **forma**: el anexo de datos y la rúbrica son comunes, y la comprensión individual se verifica en la sesión. También me costó reducir el peso de la presentación y la ortografía, que formaban parte de mi rúbrica desde el principio.

### Variabilidad, barreras y diseño

Aprendí a formular las dificultades como relaciones entre el diseño y la variabilidad del grupo. Un mismo diseño (una sola vía, un solo momento de retroalimentación, un solo idioma en los instrumentos) produce barreras distintas para personas distintas. También aprendí que cada apoyo tiene un costo, como la longitud de la hoja, que hay que compensar.

### Lo que todavía debo validar

El diagnóstico se apoya sobre todo en mi observación: me falta la opinión del estudiantado (encuesta anónima), el análisis sistemático de informes anteriores y la observación del reparto de roles. Tampoco sé todavía si el trabajo previo se realiza, si el glosario se usa, si el tiempo de la sesión alcanza ni si la rúbrica adaptada da resultados comparables entre formatos. Ninguno de los cambios se ha probado todavía con estudiantes.

### Mi próximo paso concreto

Implementar la hoja versión 8 en la Práctica 1 del próximo ciclo, con el guion cronometrado, después de calibrar la rúbrica con el auxiliar, y aplicar la encuesta a mitad del periodo.

## Referencias

- CAST (2024). *Pautas del Diseño Universal para el Aprendizaje, versión 3.0*. [Pautas DUA 3.0 en español (CAST)](https://udlguidelines.cast.org/es/).
- OpenStax. *Física universitaria, volumen 2*, sección 10.5 «Circuitos RC» (acceso libre en línea).
- LibreTexts. *Análisis de circuitos eléctricos de CC: un enfoque práctico*, sección 8.4 «Respuesta transitoria de circuitos RC» (acceso libre en línea).

**Evidencias de los módulos (PDF):**

- [Módulo 0. Ficha inicial del proyecto](DUA_M0_Ficha_inicial_proyecto.pdf)
- [Módulo 1. Mapa inicial de barreras y oportunidades](DUA_M1_Mapa_barreras_oportunidades.pdf)
- [Módulo 2. Ficha de análisis y rediseño del recurso](DUA_M2_Analisis_rediseno_recurso.pdf)
- [Módulo 3. Ficha de rediseño de la actividad inclusiva](DUA_M3_Actividad_inclusiva.pdf)
- [Módulo 4. Plan de compromiso y participación](DUA_M4_Plan_compromiso.pdf)
- [Módulo 5. Rediseño del sistema de evaluación](DUA_M5_Rediseno_evaluacion.pdf)
- [Módulo 6. Mapa de la experiencia integrada](DUA_M6_Mapa_experiencia_integrada.pdf)

**Recursos del curso (PDF):** [hoja de instrucción original de la Práctica 1](/docs/curso-iel222/Practica1_IEL222P_original_manuscrita.pdf) y [hoja de instrucción versión 8](/docs/curso-iel222/Practica1_IEL222P_v8.pdf).
