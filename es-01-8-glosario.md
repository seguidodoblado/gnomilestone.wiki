# Glosario

**Archivar**
: Quitar una tarea (con sus subtareas) de todas las vistas sin borrarla. Se recupera desde «Tareas archivadas…».

**Blueprint**
: Sección de la documentación cuyas subsecciones (Historial, Hitos y Roadmap) se calculan desde las tareas.

**Columna (de tablero)**
: Estado de una tarea en el Tablero (`estado_tablero`). Es configurable por proyecto y se sincroniza con el campo
«Status» de un GitHub Project.

**Columna de completadas**
: La columna marcada con ✓: entrar en ella lleva la tarea al 100 % y salir lo deshace.

**Conflicto de sincronización**
: Una tarea o comentario con cambios locales sin enviar al hacer un pull; no se pisa y se avisa.

**Dedicación**
: Porcentaje de su tiempo que una persona dedica a una tarea. La vista Uso suma la dedicación por día.

**Enlace interno**
: Enlace dentro de una nota a otra nota, a un diagrama o a una tarea: `[[Título]]` o `#27` (issue de GitHub).

**Etiqueta**
: Marca de color de un proyecto que se asigna a las tareas y se sincroniza con las etiquetas de GitHub.

**Historial (de una tarea)**
: Los cambios registrados de una tarea (columna, progreso, fechas…), con su fecha. Alimenta la pestaña «Historial» del diálogo y el Ritmo de trabajo.

**Hito**
: Punto de control con fecha objetivo (un Milestone de GitHub). No es una tarea: las tareas que contribuyen a él lo apuntan y su avance sale de ellas.

**Usuario de gestión**
: Quien maneja la aplicación (no confundir con un recurso); firma los cambios del historial.

**Límite**
: Fecha límite de una tarea; se señala con una bandera en el Gantt y en Uso.

**Mermaid**
: Lenguaje de texto para describir diagramas. Se dibujan los de flujo (`graph`/`flowchart`) de un bloque
```` ```mermaid ````.

**Nota**
: Página de documentación de un proyecto, en Markdown. Puede tener estado, versiones anteriores y subpáginas.

**Peso (de un evento)**
: Lo que aporta un cambio del historial a la actividad de su día en el Ritmo de trabajo: 3 columna y fin real, 2 progreso y planificación, 1 creación, inicio y límite.

**Planificado**
: Final planificado de una tarea, el último día inclusive.

**Plantilla**
: Texto con el que se empieza una nota: en blanco o, según la sección, decisión técnica (ADR), especificación o
componente.

**Prioridad**
: Nivel de una tarea: sin prioridad, baja, media, alta o urgente.

**Project v2 / Status / Priority**
: El proyecto de GitHub, su campo de columnas y su campo de prioridad, con los que se sincronizan el tablero y la
prioridad.

**Pull / Push**
: Traer cambios de GitHub a GnoMilestone y enviar cambios de GnoMilestone a GitHub.

**Recurso**
: Persona, equipo, medio o lugar. Las personas se asignan a las tareas; los equipos (hardware), medios (licencias y accesos) y lugares pertenecen a una persona.

**Tarjeta de visita**
: Tarjeta de una persona en Recursos, con sus datos de contacto y las tablas de sus equipos, medios y lugares.

**Ritmo de trabajo**
: Panel de Informes con un mapa de calor de la actividad de cada día, calculada con los pesos de los cambios del historial.

**Subpágina**
: Nota que cuelga de otra de su misma subsección.

**Subsección**
: Apartado de una sección de la documentación (por ejemplo, «Flujos» en Arquitectura). Es de notas o de diagramas.

**Vencimiento**
: Estado de una tarea sin completar cuya fecha límite está cerca o pasada (rojo) o cuyo final planificado ya
pasó (naranja).

**Versión (de una nota)**
: Estado anterior de una nota o un diagrama, que se guarda al sobrescribirlo con «Guardar» (hasta 50).
