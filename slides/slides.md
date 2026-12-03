---
theme: default
title: "Evaluación de usabilidad del SAIE"
info: |
  Evaluación N° 2 — Prueba de usabilidad, análisis y reporte.
  Tópicos Emergentes en Ingeniería de Software.
layout: cover
class: cover-academic
highlighter: shiki
lineNumbers: false
drawings:
  persist: false
transition: none
mdc: true
---

<div class="cover-top">
  <img src="/img/uda.png" class="cover-logo" alt="Universidad de Atacama" />
</div>

<div class="cover-main">
  <div class="section-label">Evaluación N° 2 · Tópicos Emergentes en Ingeniería de Software</div>
  <h1>Evaluación de usabilidad del Sistema de Acompañamiento Integral al Estudiante (SAIE)</h1>
  <p class="cover-sub">Prueba de usabilidad, análisis y reporte</p>
  <div class="cover-rule"></div>
  <p class="cover-meta">Gaspar Araya · Francisco Parada · Alejandro Díaz<br/>Universidad de Atacama · 9 de diciembre de 2026</p>
</div>

<!--
La presentación expone la evaluación de usabilidad del SAIE realizada para la Evaluación N° 2. Se sigue el orden del informe: introducción, marco teórico, reporte de la prueba, análisis, conclusiones y referencias.
-->

---

<div class="section-label">Contenido</div>

# Estructura de la presentación

<div class="title-rule"></div>

La presentación sigue el orden y los contenidos del informe.

<ul class="agenda">
  <li>Introducción</li>
  <li>Marco teórico</li>
  <li>Reporte de la prueba de usabilidad</li>
  <li>Análisis de la prueba</li>
  <li>Conclusiones</li>
  <li>Referencias</li>
</ul>

<DeckFooter />

<!--
La exposición se organiza en las mismas secciones del informe. Primero se presenta el contexto y los objetivos; luego el marco conceptual y el diseño de la prueba; después los resultados y su análisis; finalmente las conclusiones y las referencias.
-->

---

<div class="section-label">Introducción</div>

# Contexto del sistema evaluado

<div class="title-rule"></div>

<div class="two-col wide-left">
  <div>
    <p>El Sistema de Acompañamiento Integral al Estudiante (SAIE) de la Universidad de Atacama reúne los servicios de bienestar, salud, género, inclusión y deportes. Los estudiantes utilizan el sitio público para informarse y el portal para gestionar atenciones, reservas y seguros.</p>
    <p>La evaluación se centró en el primer contacto con ambos entornos: si el estudiante encuentra la información y si comprende los controles sin asistencia.</p>
  </div>
  <figure>
    <img src="/img/portada.png" alt="Portada del sitio público del SAIE" />
    <figcaption>Figura 1. Portada del sitio público del SAIE.</figcaption>
  </figure>
</div>

<DeckFooter />

<!--
El SAIE no es una plataforma académica: es el canal de información y atención de las unidades de apoyo. La prueba se concentró en el primer contacto, porque es el momento en que el estudiante decide si la plataforma le sirve o lo abandona.
-->

---

<div class="section-label">Introducción</div>

# Objetivos de la evaluación

<div class="title-rule"></div>

<p>El objetivo general fue evaluar el nivel de usabilidad del SAIE mediante una prueba basada en tareas, la medición de errores por paso y la aplicación del Cuestionario de Usabilidad del Sistema (SUS).</p>

<p>Los objetivos específicos fueron diseñar el protocolo de evaluación, medir el desempeño del usuario, calcular el puntaje SUS y consolidar un listado de problemas con recomendaciones de mejora.</p>

<DeckFooter />

<!--
El objetivo no fue auditar el código ni la infraestructura, sino observar cómo un estudiante real usa la interfaz. Los objetivos específicos cubren el diseño del protocolo, la medición del desempeño, el cálculo del SUS y la formulación de recomendaciones.
-->

---

<div class="section-label">Marco teórico</div>

# Usabilidad y calidad de uso

<div class="title-rule"></div>

<p>ISO 9241-11 define la usabilidad como el grado en que un producto permite a usuarios específicos alcanzar objetivos concretos con eficacia, eficiencia y satisfacción en un contexto de uso determinado. La usabilidad no es una propiedad aislada del software: depende de las tareas, los usuarios y las condiciones de uso.</p>

<p>Nielsen (1993) descompone la usabilidad en cinco atributos: facilidad de aprendizaje, eficiencia, memorabilidad, tasa de errores y satisfacción. Una prueba breve con usuarios noveles observa principalmente aprendizaje, eficiencia y errores; la satisfacción se recoge con un cuestionario.</p>

<DeckFooter />

<!--
La definición de ISO 9241-11 es relevante porque obliga a fijar el contexto: qué usuarios, qué tareas y qué condiciones. Los cinco atributos de Nielsen permiten operacionalizar esa definición. En esta prueba se abordan aprendizaje, eficiencia, errores y satisfacción; la memorabilidad queda fuera por el alcance de una sesión única.
-->

---

<div class="section-label">Marco teórico</div>

# Métodos de evaluación y test de usabilidad

<div class="title-rule"></div>

<p>La evaluación de usabilidad se organiza en tres familias: inspección por expertos, pruebas con usuarios y estudios de seguimiento. La inspección heurística y el recorrido cognitivo permiten anticipar problemas; las pruebas con usuarios observan conducta real.</p>

<p>Se eligió una prueba con usuarios porque el objetivo era observar el primer contacto de un estudiante con el SAIE, no predecir problemas desde la opinión de los evaluadores. La sesión se estructuró en preparación, introducción, ejecución y reporte.</p>

<DeckFooter />

<!--
La inspección por expertos es útil para detectar problemas antes de la prueba, pero no reemplaza la observación de usuarios reales. La prueba con usuarios permite registrar tiempos, errores y decisiones concretas. La sesión siguió las cuatro etapas habituales: preparación, introducción, ejecución y reporte.
-->

---

<div class="section-label">Marco teórico</div>

# Métricas e instrumentos

<div class="title-rule"></div>

<p>Se midió la Tasa de Éxito en el Primer Intento por Paso (TEP), la Tasa de Éxito Final (TEF) y el índice de errores por paso (IE). La TEP exige completar el paso sin correcciones, retrocesos ni ayuda; la TEF admite recuperación. Los errores se clasificaron en E1 (navegación), E2 (reconocimiento), E3 (entrada de datos), E4 (confirmación) y E5 (defecto del sistema).</p>

<p>La satisfacción se midió con el SUS: diez afirmaciones, escala Likert de cinco puntos y un índice de 0 a 100. El cálculo corrige los ítems impares (R−1) y los pares (5−R), suma las diez contribuciones y multiplica por 2,5.</p>

<p class="formula">SUS = 2,5 × [Σ(R<sub>i</sub> − 1) + Σ(5 − R<sub>i</sub>)]</p>

<DeckFooter />

<!--
La TEP es más exigente que la TEF porque exige resolver el paso al primer intento. Esa diferencia permite distinguir entre “lo logró” y “lo logró sin fricción”. Los errores se clasificaron en cinco tipos para separar problemas de navegación, reconocimiento, entrada de datos, confirmación y fallos del sistema. El SUS entrega una medida global de la satisfacción percibida.
-->

---

<div class="section-label">Reporte de la prueba</div>

# Diseño de la prueba

<div class="title-rule"></div>

<p>La sesión se realizó el 30 de noviembre de 2026 en el laboratorio del DIICC, con un PC de escritorio y sistema Windows. Participaron un examinador, un observador y un usuario con experiencia básica en el SAIE.</p>

<p>Se definieron dos tareas de diez pasos: S1, búsqueda de información y revisión de datos personales; S2, consulta del seguro y opciones de accesibilidad. Cada tarea tuvo un tiempo de referencia de 15 minutos y una regla de corte de 3 minutos ante bloqueo.</p>

<table class="data">
  <thead>
    <tr><th>Tarea</th><th>Objetivo</th><th class="num">Pasos</th><th class="num">Tiempo</th></tr>
  </thead>
  <tbody>
    <tr><td>S1</td><td>Información de unidades y datos personales</td><td class="num">10</td><td class="num">15 min</td></tr>
    <tr><td>S2</td><td>Seguro y accesibilidad</td><td class="num">10</td><td class="num">15 min</td></tr>
  </tbody>
</table>
<p class="table-caption">Cuadro 1. Tareas definidas para la prueba.</p>

<DeckFooter />

<!--
La prueba se hizo en el laboratorio para controlar el equipo y registrar la pantalla. Los roles se separaron para que el examinador no influyera en la ejecución y para que el observador pudiera registrar tiempos y errores. Las dos tareas cubren el sitio público y el portal autenticado.
-->

---

<div class="section-label">Reporte de la prueba</div>

# Tiempos registrados

<div class="title-rule"></div>

<p>La Tarea S1 duró 17:24, por encima del tiempo de referencia de 15 minutos. La Tarea S2 duró 10:15. El paso S1-4, búsqueda del correo de Bienestar, concentró 8:24 minutos, el 48% del tiempo de S1.</p>

<table class="data">
  <thead>
    <tr><th>Tarea</th><th class="num">Tiempo</th><th class="num">Referencia</th><th>Paso crítico</th></tr>
  </thead>
  <tbody>
    <tr><td>S1</td><td class="num">17:24</td><td class="num">15:00</td><td>S1-4: 8:24</td></tr>
    <tr><td>S2</td><td class="num">10:15</td><td class="num">15:00</td><td>—</td></tr>
  </tbody>
</table>
<p class="table-caption">Cuadro 2. Tiempo total por tarea.</p>

<p>Sin el paso S1-4, la Tarea S1 habría durado cerca de 9 minutos.</p>

<DeckFooter />

<!--
El tiempo total de S1 supera la referencia, pero el dato más relevante es la concentración: casi la mitad de la tarea se fue en un solo paso. Eso indica que el problema no es la duración general, sino un punto específico de la interfaz.
-->

---

<div class="section-label">Reporte de la prueba</div>

# Problemas observados durante la sesión

<div class="title-rule"></div>

<p>Se registraron cinco errores: cuatro de reconocimiento (E2) y uno de navegación (E1). No hubo errores de entrada de datos ni fallos del sistema.</p>

<table class="data">
  <thead>
    <tr><th>Paso</th><th>Tipo</th><th>Descripción</th></tr>
  </thead>
  <tbody>
    <tr><td>S1-2</td><td>E1</td><td>No encontró la unidad en el menú.</td></tr>
    <tr><td>S1-4</td><td>E2</td><td>Buscó el correo en el pie de página.</td></tr>
    <tr><td>S1-8</td><td>E2</td><td>No entendió el botón del código.</td></tr>
    <tr><td>S1-9</td><td>E2</td><td>No distinguió el campo editable.</td></tr>
    <tr><td>S2-10</td><td>E2</td><td>No encontró “Acerca de”.</td></tr>
  </tbody>
</table>
<p class="table-caption">Cuadro 3. Errores registrados por paso.</p>

<DeckFooter />

<!--
Los cinco errores se concentran en la interpretación de la interfaz, no en la estabilidad del sistema. El único error de navegación ocurrió al inicio, en el menú de unidades. Los otros cuatro son de reconocimiento: el usuario no identificó el dato, el control o el estado que el paso exigía.
-->

---

<div class="section-label">Reporte de la prueba</div>

# Respuestas y cálculo del SUS

<div class="title-rule"></div>

<p>El participante respondió el SUS al cierre. El ítem 9 se registró con valor 2 (En desacuerdo), no con 1; el ítem 7 fue el único con valor mínimo. La suma de contribuciones fue 12 y el puntaje 30,0.</p>

<table class="data">
  <thead>
    <tr><th>Grupo</th><th class="num">Contribución</th></tr>
  </thead>
  <tbody>
    <tr><td>Ítems impares (1, 3, 5, 7, 9)</td><td class="num">4</td></tr>
    <tr><td>Ítems pares (2, 4, 6, 8, 10)</td><td class="num">8</td></tr>
    <tr><td>Total</td><td class="num">12</td></tr>
    <tr><td>SUS = 12 × 2,5</td><td class="num">30,0</td></tr>
  </tbody>
</table>
<p class="table-caption">Cuadro 4. Contribuciones al puntaje SUS.</p>

<p>El puntaje se ubica en el rango no aceptable (0–50) y 38 puntos por debajo del promedio de referencia de 68. La percepción es coherente con las respuestas: confianza 2/5, aprendizaje rápido 1/5, contradicciones y tedio 4/5.</p>

<DeckFooter />

<!--
El cálculo del SUS se corrigió respecto de la primera versión: el ítem 9 tenía valor 2, no 1. Con eso, la suma de contribuciones es 12 y el puntaje es 30,0. El resultado sigue siendo no aceptable y muy inferior al promedio de referencia de 68.
-->

---

<div class="section-label">Análisis</div>

# Métricas de desempeño por tarea

<div class="title-rule"></div>

<p>La TEF fue 95,0% y la TEP 75,0%. La diferencia de 20 puntos porcentuales indica que el sistema permite completar las tareas, pero no sin fricción.</p>

<table class="data">
  <thead>
    <tr><th>Tarea</th><th class="num">PS</th><th class="num">TEP</th><th class="num">PF</th><th class="num">TEF</th><th class="num">Tiempo</th><th>Errores</th></tr>
  </thead>
  <tbody>
    <tr><td>S1</td><td class="num">6/10</td><td class="num">60,0%</td><td class="num">10/10</td><td class="num">100,0%</td><td class="num">17:24</td><td>4 (E1: 1; E2: 3)</td></tr>
    <tr><td>S2</td><td class="num">9/10</td><td class="num">90,0%</td><td class="num">9/10</td><td class="num">90,0%</td><td class="num">10:15</td><td>1 (E2: 1)</td></tr>
    <tr><td>Total</td><td class="num">15/20</td><td class="num">75,0%</td><td class="num">19/20</td><td class="num">95,0%</td><td class="num">27:39</td><td>5 (E1: 1; E2: 4)</td></tr>
  </tbody>
</table>
<p class="table-caption">Cuadro 5. Resumen de métricas por tarea.</p>

<DeckFooter />

<!--
La tabla resume el desempeño. La TEF de 95,0% indica que casi todos los pasos se completaron; la TEP de 75,0% indica que una cuarta parte exigió corrección o recuperación. S1 concentró cuatro de los cinco errores y una TEP de 60,0%; S2 mejoró a 90,0%.
-->

---

<div class="section-label">Análisis</div>

# Interpretación de tiempos y errores

<div class="title-rule"></div>

<p>S1 concentró cuatro de los cinco errores y una TEP de 60,0%; S2 tuvo una TEP de 90,0% y un solo error. La mejora puede explicarse por la familiarización con el portal y porque S2 era una tarea más guiada; no se atribuye solo al aprendizaje.</p>

<p>El problema no está en la estabilidad técnica ni en la digitación: no hubo E3 ni E5. Los errores se concentran en la visibilidad, el etiquetado y la interpretación de la interfaz.</p>

<p>El paso S1-4 no activó la regla de corte porque el usuario estaba explorando activamente; por eso se registró su costo real.</p>

<DeckFooter />

<!--
La comparación entre S1 y S2 debe leerse con cautela: las tareas no son equivalentes. Parte de la mejora se explica por la familiarización con el portal y parte porque S2 era más guiada. Lo que sí es claro es que los errores son de interfaz, no de estabilidad ni de digitación.
-->

---

<div class="section-label">Análisis</div>

# Problemas de descubrimiento: P1 y P2

<div class="title-rule"></div>

<div class="two-col problems">
  <div>
    <h2>P1. Visibilidad de las tarjetas de acceso</h2>
    <p>El usuario buscó el correo de Bienestar en el pie de página y dentro del portal. La tarjeta “Correos de contacto” estaba en la portada, pero no se reconocía como enlace. El paso S1-4 concentró 8:24 minutos.</p>
    <figure>
      <img src="/img/portada-cards.png" alt="Portada con las tarjetas de acceso resaltadas" />
      <figcaption>Figura 2. Tarjetas de acceso en la portada.</figcaption>
    </figure>
    <p><strong class="accent">Recomendación.</strong> Enlaces directos en la barra y el pie, y un botón “Ver directorio” en las tarjetas.</p>
  </div>
  <div>
    <h2>P2. Acceso a “Acerca de”</h2>
    <p>El único disparador del modal era el logo institucional. No había botón, enlace ni etiqueta. El usuario buscó en los menús y no completó el paso S2-10.</p>
    <figure>
      <img src="/img/acerca-de-annotated.png" alt="Modal Acerca de con el logo institucional resaltado" />
      <figcaption>Figura 3. Modal “Acerca de” y logo institucional.</figcaption>
    </figure>
    <p><strong class="accent">Recomendación.</strong> Enlace explícito en el pie o en el menú del perfil; el logo vuelve al inicio.</p>
  </div>
</div>

<DeckFooter />

<!--
P1 y P2 comparten la misma causa: la interfaz no muestra que la acción existe. En P1, el dato estaba en la portada, pero el usuario lo buscó en el pie de página. En P2, el modal existía, pero el único disparador era el logo, sin etiqueta visible. P2 es el único problema que impidió completar un paso.
-->

---

<div class="section-label">Análisis</div>

# Problemas de lenguaje y estado: P3 y P4

<div class="title-rule"></div>

<div class="two-col problems">
  <div>
    <h2>P3. Etiquetado del código seguro</h2>
    <p>El botón “Ingresar con código de acceso” sugería que el código ya existía. En realidad, enviaba el código al correo institucional. El usuario dudó antes de continuar.</p>
    <figure>
      <img src="/img/login-button.png" alt="Pantalla de acceso con el botón resaltado" />
      <figcaption>Figura 4. Botón de acceso al portal.</figcaption>
    </figure>
    <p><strong class="accent">Recomendación.</strong> Separar “Solicitar código” y “Verificar código”.</p>
  </div>
  <div>
    <h2>P4. Diferenciación de campos en Mis Datos</h2>
    <p>Los campos de solo lectura y el campo editable compartían el mismo estilo visual. El sistema mostraba “Su información ha sido actualizada” al abrir la vista, sin guardar cambios.</p>
    <figure>
      <img src="/img/mis-datos-annotated.png" alt="Vista Mis Datos con campos de solo lectura y campo editable resaltados" />
      <figcaption>Figura 5. Campos de solo lectura y campo editable.</figcaption>
    </figure>
    <p><strong class="accent">Recomendación.</strong> Estilos diferenciados y confirmación solo después de guardar.</p>
  </div>
</div>

<DeckFooter />

<!--
P3 es un problema de redacción: el botón describe una acción distinta de la que ejecuta. P4 es un problema de estado y de diferenciación visual: el usuario no distingue qué campo puede modificar y el sistema confirma una actualización que no ocurrió. Ambos afectan la confianza en la plataforma.
-->

---

<div class="section-label">Análisis</div>

# Problema de orientación y prioridades de mejora

<div class="title-rule"></div>

<div class="two-col wide-left">
  <div>
    <h2>P5. Orientación en el menú de unidades</h2>
    <p>El menú de Unidades SAIE presentaba nombres largos sin descripciones ni siglas. El usuario se equivocó de entrada antes de encontrar el Centro Universitario Promotor en Salud (S1-2).</p>
    <figure class="menu-figure">
      <img src="/img/menu-target-crop.png" alt="Menú de unidades con el Centro Universitario Promotor en Salud resaltado" />
      <figcaption>Figura 6. Menú de unidades.</figcaption>
    </figure>
    <p><strong class="accent">Recomendación.</strong> Descripciones breves o siglas junto al nombre de cada unidad.</p>
  </div>
  <div>
    <h2>Prioridades de mejora</h2>
    <ol>
      <li>Hacer visibles los contactos (P1).</li>
      <li>Clarificar el flujo del código seguro (P3).</li>
      <li>Mostrar “Acerca de” donde se busca (P2).</li>
    </ol>
    <p>Las tres acciones son de bajo costo y alto impacto. P2 es el único problema que impide completar un paso; P1 es el que más tiempo consume. P4 y P5 se resuelven con las mismas intervenciones de estilo y señalización.</p>
  </div>
</div>

<DeckFooter />

<!--
P5 es una fricción inicial, no un bloqueo. Se resuelve con señalización: descripciones breves o siglas junto al nombre de cada unidad. Las tres prioridades concentran el mayor impacto: visibilidad de contactos, claridad del código seguro y acceso visible a “Acerca de”.
-->

---

<div class="section-label">Conclusiones</div>

# Conclusiones

<div class="title-rule"></div>

<p>El SAIE es eficaz: se completó el 95,0% de los pasos. No es eficiente en el primer contacto (TEP 75,0%) ni satisfactorio (SUS 30,0/100). La brecha de 20 puntos entre TEF y TEP es el hallazgo central: el sistema se puede usar, pero obliga a ensayo y error.</p>

<p>Los problemas se concentran en la visibilidad de las tarjetas, el etiquetado del código, la diferenciación de campos, el acceso a “Acerca de” y la orientación en el menú. Son problemas de diseño de interfaz, no de estabilidad técnica.</p>

<DeckFooter />

<!--
La conclusión principal es la brecha entre eficacia y experiencia: el sistema permite terminar, pero no sin fricción. Los problemas identificados son de diseño de interfaz y tienen recomendaciones concretas. La experiencia de la sesión confirma que los detalles de señalización importan tanto como la funcionalidad.
-->

---

<div class="section-label">Conclusiones</div>

# Limitaciones

<div class="title-rule"></div>

<p>La prueba se realizó con un único participante de 23 años y experiencia básica, en un PC de escritorio del laboratorio. Los resultados son indicativos y no permiten generalizar a todo el estudiantado.</p>

<p>No se aplicó Pensar en Voz Alta de forma sistemática; parte de las intenciones se infirieron de la observación. Tampoco se evaluó el comportamiento en dispositivos móviles.</p>

<p>El puntaje SUS de 30,0 corresponde a un solo participante y no debe interpretarse como una estimación poblacional.</p>

<DeckFooter />

<!--
Las limitaciones son metodológicas y de alcance. Un solo usuario permite detectar problemas concretos, pero no estimar prevalencia. La ausencia de Pensar en Voz Alta obligó a inferir algunas intenciones. El laboratorio no representa el uso móvil ni el contexto doméstico.
-->

---

<div class="section-label">Conclusiones</div>

# Comentarios sobre la experiencia

<div class="title-rule"></div>

<p>La combinación de métricas objetivas y observación directa permitió documentar no solo qué pasos fallaron, sino cuánto costaron. El contraste entre 19 de 20 pasos completados y 30,0 puntos en el SUS mostró que la eficacia técnica no garantiza una buena experiencia.</p>

<p>El registro en video y la planilla por paso facilitaron la discusión posterior. La principal dificultad fue separar el tiempo de exploración del tiempo de bloqueo, sobre todo en S1-4.</p>

<DeckFooter />

<!--
La experiencia del equipo confirma el valor de combinar métricas con observación. Las métricas dicen qué pasó; la observación ayuda a explicar por qué. La principal dificultad metodológica fue distinguir exploración de bloqueo en el paso S1-4.
-->

---

<div class="section-label">Referencias</div>

# Referencias

<div class="title-rule"></div>

<div class="refs-2col">
  <p>Bangor, A., Kortum, P. T., &amp; Miller, J. T. (2008). An empirical evaluation of the System Usability Scale. <em>International Journal of Human–Computer Interaction, 24</em>(6), 574–594.</p>
  <p>Bangor, A., Kortum, P. T., &amp; Miller, J. T. (2009). Determining what individual SUS scores mean: Adding an adjective rating scale. <em>Journal of Usability Studies, 4</em>(3), 114–123.</p>
  <p>Brooke, J. (1996). SUS: A “quick and dirty” usability scale. In P. W. Jordan et al. (Eds.), <em>Usability evaluation in industry</em> (pp. 189–194). Taylor &amp; Francis.</p>
  <p>Ericsson, K. A., &amp; Simon, H. A. (1993). <em>Protocol analysis: Verbal reports as data</em> (Rev. ed.). MIT Press.</p>
  <p>ISO. (2018). <em>ISO 9241-11:2018. Ergonomics of human-system interaction — Part 11: Usability: Definitions and concepts</em>.</p>
  <p>Nielsen, J. (1993). <em>Usability engineering</em>. Academic Press.</p>
  <p>Nielsen, J., &amp; Mack, R. L. (Eds.). (1994). <em>Usability inspection methods</em>. Wiley.</p>
  <p>Rubin, J., &amp; Chisnell, D. (2008). <em>Handbook of usability testing</em> (2nd ed.). Wiley.</p>
  <p>Sauro, J., &amp; Lewis, J. R. (2016). <em>Quantifying the user experience</em> (2nd ed.). Morgan Kaufmann.</p>
</div>

<p class="note">La lista completa, en APA 7, está en el informe.</p>

<DeckFooter />

<!--
Se presentan las fuentes principales. La lista completa, con las 19 referencias en APA 7, está en el informe.
-->

---

<div class="section-label">Cierre</div>

# Preguntas

<div class="title-rule"></div>

<p>Evaluación N° 2 · Tópicos Emergentes en Ingeniería de Software</p>

<p class="small">Gaspar Araya · Francisco Parada · Alejandro Díaz</p>

<img src="/img/uda.png" class="cover-logo" style="width:170px; margin-top:1.4rem;" alt="Universidad de Atacama" />

<DeckFooter />

<!--
La presentación termina con las preguntas del público.
-->
