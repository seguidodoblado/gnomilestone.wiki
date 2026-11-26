# Guía de uso

## Empezar un proyecto

1. Crea un proyecto con el botón **+** del panel lateral y elígelo en la lista.
2. Pulsa **Nueva tarea**, rellena título, fechas y, si quieres, columna, prioridad, etiquetas y personas
   asignadas, y guarda. Con «Guardar y crear otra» puedes dar de alta varias seguidas.
3. Cambia entre Lista, Tablero, Gantt, Recursos, Uso, Informes y Documentación con el rail de iconos de la izquierda.

## Trabajar con el Gantt

- Arrastra una barra para moverla y su borde derecho para cambiar la duración; las subtareas y las tareas
  dependientes se ajustan en cascada.
- Con los botones de zoom, Ctrl+rueda o los botones de escala (Diario, Semanal, Mensual, Trimestral, Anual)
  cambias la escala; Trimestral y Anual marcan meses.
- Doble clic en una barra o en una fila, o clic derecho, para editar, archivar o eliminar la tarea.

## Lista

El botón `⋯` junto al filtro elige las columnas visibles (la elección se recuerda); activa «Issue» para tener un
enlace al issue de GitHub de cada tarea, y arrastra el borde de una cabecera para cambiar el ancho de la columna.

## Tablero y columna de completadas

Arrastra las tarjetas entre columnas, o dentro de una columna para ordenarlas: una línea de color marca dónde
caerá la tarjeta. En el engranaje del Tablero puedes crear, renombrar, ordenar y borrar
columnas, y marcar con ✓ la que sea «de completadas»: las tareas que entren en ella pasarán al 100 %. Si el tablero tiene más columnas de las que caben, arrastra el fondo (sin ninguna tarea cogida) para moverte en horizontal.

Si completas una tarea que depende de otras sin terminar (al 100 %, desde el diálogo o arrastrándola a la columna de
completadas), un aviso te las muestra y te deja cancelar o completar de todos modos.

## Etiquetas y prioridad

Añade etiquetas escribiendo en el campo del diálogo de tarea; el botón de etiqueta de la barra del proyecto
abre la gestión de etiquetas (renombrar, cambiar el color y la descripción, borrar). La prioridad se elige en el diálogo de
tarea y se ve en el Tablero, la Lista y el Gantt.

## Archivar y recuperar

Archiva una tarea desde su menú contextual, la tarjeta del Tablero o el diálogo; «Archivar completadas…» (menú
de archivo de la barra) archiva de golpe las ramas completas al 100 %. Para recuperarlas, abre «Tareas
archivadas…» y pulsa **Desarchivar**.

## Gestionar recursos

1. En **Recursos** abre el filtro Personas y da de alta a una persona con el campo de arriba; su tarjeta es su tarjeta de visita.
2. Con el lápiz de la tarjeta rellena cargo, email y teléfono. Con el avatar puedes elegir color o imagen, o pulsar **Traer datos de GitHub** para rellenar nombre, email público y avatar de su usuario de GitHub.
3. En las secciones Equipos, Medios y Lugares de la tarjeta, el **+** añade uno existente o crea uno nuevo y abre su formulario; el lápiz de cada fila lo edita y la papelera lo elimina (pide confirmación).
4. Pliega las tarjetas con la flecha de su cabecera o todas a la vez con el botón junto a los filtros.

## Ver el ritmo de trabajo

Abre **Informes** y mira el panel «Ritmo de trabajo» (abajo a la derecha): un mapa de calor de la actividad de cada
día, con el selector Anual/Mensual; cuanto más caliente el color, más actividad. Lo que cuenta como actividad y
cuánto pesa cada tipo de cambio está en [Especificaciones técnicas](es-01-3-especificaciones-tecnicas).

## Hitos

1. Pulsa **Nuevo hito** (en Gantt o en Blueprint › Hitos), pon título y fecha objetivo y guarda.
2. Asigna tareas: «Hito» en la pestaña General del diálogo de tarea, «Asignar a hito» en el menú contextual de la Lista y
   del Gantt, o «Añadir tareas…» en la tarjeta del hito.
3. El hito se da por conseguido al completar todas sus tareas, o si lo marcas a mano. Con un repositorio vinculado, se
   sincroniza con su Milestone de GitHub.

## Documentar un proyecto

1. Abre **Documentación** en el rail y elige una subsección en el árbol de la izquierda (por ejemplo,
   Arquitectura › Diseño y estructura).
2. Pulsa **Nueva nota**, elige una nota en blanco o una plantilla, escribe el título y el contenido en Markdown y
   guarda con **Guardar**. Doble clic en una tarjeta para editarla; el botón de ampliar de su esquina abre la nota
   entera.
3. Enlaza notas, diagramas y tareas con `[[Título]]` y `#27`, y pon código entre vallas con su lenguaje
   (```` ```python ````). Un diagrama de flujo puede escribirse como ```` ```mermaid ```` o dibujarse en una
   subsección de **Diagramas** (por ejemplo, Flujos).
4. Para ordenar, usa **Subpáginas** en una tarjeta o cambia la «Página padre» de una nota; para recuperar un
   texto anterior, **Versiones** en la ventana de edición.
5. **Blueprint** (Historial, Hitos y Roadmap) se rellena a partir de las tareas y los Hitos: crea un Hito con «Nuevo hito»
   (o tráelo como Milestone de GitHub) y asígnale tareas con el desplegable «Hito» del diálogo de tarea o el menú contextual
   para ver su avance en Hitos y Roadmap.

## Sincronizar con GitHub

1. Configura el token (ver [Instalación y configuración](es-01-4-instalacion-configuracion)).
2. Vincula el proyecto con un repositorio y, si quieres, un GitHub Project desde el botón de GitHub (ventana «Sincronización»). Allí puedes además usar el flujo de estados y las
   etiquetas por defecto de GitHub.
3. Pulsa **Sincronizar**. Primero envía lo que tengas pendiente en local y después trae los datos de GitHub. Al terminar,
   un diálogo avisa de los errores, de las tareas que no se pudieron enviar, de los campos que cambiaron a la vez en local y
   en GitHub (se mantiene tu versión) y de las tareas archivadas porque su issue se borró en GitHub.

Si el proyecto era local, el tablero de GitHub sustituye al tuyo, pero tus tareas no pierden su columna: pasan a la
columna de GitHub de la misma opción o nombre y, si una columna tuya con tareas no existe allí, una ventana te pregunta a
qué columna de GitHub se mueven. Para que GitHub te asigne las tareas, la persona necesita su «Usuario de GitHub».

Los cambios que haces después en una tarea vinculada (incluidas etiquetas y comentarios) se envían en
segundo plano al guardarlos (también al mover una barra en el Gantt de proyecto o en el global). Si uno falla, aparece un
aviso flotante y la tarea queda pendiente: se reenvía al pulsar **Sincronizar**.
