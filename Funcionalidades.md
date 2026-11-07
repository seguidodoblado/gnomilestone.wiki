# Funcionalidades

## Proyectos y tareas

Alta y baja de proyectos. Dentro de cada uno, alta/edición/borrado de tareas y
subtareas con:

- Jerarquía (padre/hija, a cualquier profundidad).
- Columna del tablero (`estado_tablero`), configurable por proyecto.
- Fechas de inicio y fin, duración y fecha límite (`fecha_limite`).
- Porcentaje completado e hitos (una tarea marcada como hito exige fecha).
- Dependencias entre tareas, con detección de ciclos.
- Asignación de personas (recursos), con autocompletado y alta al vuelo si el nombre
  no existía.

## Vistas de un proyecto

Un rail de iconos vertical (al estilo GNOME Planner) da acceso a las vistas de un
proyecto; ese mismo panel centraliza la creación/edición/borrado de tareas y la
propagación de jerarquía y dependencias al arrastrar en el Gantt.

- **Lista**: listado plano con indentación de jerarquía (líneas conectoras estilo
  `tree`), búsqueda por texto y filtro por columna del tablero.
- **Tablero (Kanban)**: una columna por cada columna del tablero, cada una con su
  propio color, con tarjetas arrastrables entre ellas. Alta, renombrado, reordenación
  y borrado de columnas desde un botón de ajustes propio de esta vista (con migración
  de las tareas que queden sin columna).
- **Gantt**: árbol de tareas sincronizado en scroll con las barras (reparto en un
  `Gtk.Paned` arrastrable, columnas del árbol redimensionables por separado). Incluye:
  - Barras con relleno de progreso, hitos y flechas de dependencia (curva bézier).
  - Arrastrar una barra mueve su inicio; arrastrar su borde derecho cambia la
    duración, siempre encajado al día, con vista previa en vivo.
  - Al mover o redimensionar una tarea con subtareas, estas la siguen o se recortan en
    cascada a cualquier profundidad; una subtarea nunca se sale del rango de su padre.
  - Las tareas dependientes se desplazan en cascada para no solaparse.
  - Línea vertical del día actual, zoom con los botones o Ctrl+rueda del ratón.
  - Fecha límite señalada con una línea discontinua de holgura y una bandera cuyo
    color indica la urgencia (vencida, planificación superada o con margen).
  - Doble clic o menú contextual (botón derecho) para editar/eliminar una tarea,
    también disponible en Lista y Tablero.
- **Recursos**: alta/edición de personas, con avatar (color o imagen local; preparado
  para el avatar de GitHub al vincular) y carga por persona.
- **Uso de recursos**: ocupación en el tiempo por persona; los días con más del 100 %
  de dedicación se marcan en rojo. Si una persona ya está asignada en un ancestro, la
  tarea hija no vuelve a sumar su carga.
- **Informes**: panel visual con progreso global, tareas por estado (barras), avance
  por bloques (sin empezar/en curso/completadas, en un gráfico circular) y alertas de
  fechas (tareas vencidas, con planificación superada, próximas a 7 días, y número de
  recursos activos).

## Gantt global

Una vista aparte superpone los proyectos que se marquen con checks en un único
diagrama, para detectar solapes entre ellos sin entrar en cada uno por separado.

## Vencimientos

El nombre de una tarea se pinta en **naranja** cuando ya pasó su final planificado y
en **rojo** cuando ya pasó su fecha límite (con un margen configurable en días); las
tareas completadas o sin fechas no se marcan, y el tooltip explica el aviso. El filtro
"Mostrar completadas" (en la barra del proyecto y en el Gantt global) oculta las
tareas al 100 %; una tarea resumen solo se oculta si toda su rama está completada.

## Integración con GitHub

Un proyecto se puede vincular, de forma opcional, a un repositorio de GitHub y a un
GitHub Project (v2). La sincronización es bidireccional:

- **Traer (pull)**: importa los issues del repositorio y los campos del Project como
  tareas, actualizando las que ya estén vinculadas por número de issue y creando las
  que falten.
- **Enviar (push)**: al cambiar una tarea vinculada, actualiza su issue en GitHub
  (incluido su estado abierto/cerrado según el % completado); si una tarea no tiene
  issue asociado pero el proyecto sí tiene repositorio, crea uno nuevo.
