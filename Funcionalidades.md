# Funcionalidades

## Proyectos y tareas

Alta y baja de proyectos. Dentro de cada uno, alta/edición/borrado de tareas y
subtareas con:

- Jerarquía (padre/hija, a cualquier profundidad).
- Columna del tablero (`estado_tablero`), configurable por proyecto.
- Fechas de inicio y fin, duración y fecha límite (`fecha_limite`).
- Porcentaje completado e hitos (una tarea marcada como hito exige fecha).
- Dependencias entre tareas, con detección de ciclos.
- Asignación de personas (recursos), con sugerencias bajo el campo (un clic asigna) y
  alta al vuelo si el nombre no existía, y un porcentaje de dedicación por persona.
- Prioridad (sin prioridad, baja, media o alta) y etiquetas de colores (ver
  [Etiquetas y prioridad](#etiquetas-y-prioridad)).
- Comentarios por tarea (ver [Comentarios](#comentarios)) y archivo de las tareas que
  ya no interesan (ver [Archivo de tareas](#archivo-de-tareas)).

## Diálogo de tarea

El alta y la edición de una tarea se hacen en una ventana normal (ni modal ni
dependiente de la principal, para poder maximizarla) con pestañas:

- **General**: título, descripción, tarea padre, columna, prioridad y etiquetas. La
  descripción se escribe en Markdown con una barra de formato (negrita, cursiva,
  tachado, código, enlace, título, listas, lista de tareas y cita) y se puede alternar
  con una vista previa renderizada. La tarea padre se elige en una lista con búsqueda
  que muestra la jerarquía con los mismos conectores que la Lista.
- **Fechas y progreso**: inicio, final planificado («Planificado»), fecha límite
  («Límite»), duración en días y porcentaje completado. Cada fecha se elige en un
  calendario con atajos (Hoy, Mañana, Próxima semana —el lunes siguiente— y Sin fecha),
  que aplican y cierran al momento; el día marcado en el calendario se confirma con
  «Aplicar». Duración, inicio y final se mantienen coherentes: cambiar la duración
  mueve el final, cambiar el final recalcula la duración y cambiar el inicio desplaza el
  final conservando la duración. El porcentaje se ajusta con un deslizador y botones
  de 0/25/50/75/100 %. Un hito oculta el final y la duración y exige fecha de inicio.
- **Asignaciones**: personas asignadas con su dedicación (deslizador y botones de
  0/25/50/75/100 %).
- **Dependencias**: lista con búsqueda y jerarquía; una dependencia que crearía un
  ciclo se rechaza.
- **Comentarios** (solo al editar una tarea ya guardada).

Los errores de validación marcan en rojo el campo concreto y llevan a su pestaña. Cerrar
con cambios sin guardar pide confirmación. Al crear hay un botón «Guardar y crear otra»
y al editar, «Archivar» y «Eliminar» (con confirmación).

## Etiquetas y prioridad

- **Prioridad**: sin prioridad, baja, media o alta, con un icono propio por nivel
  (doble chevron rojo, dos barras naranjas y chevron azul). Se muestra en las tarjetas
  del Tablero, en el selector del diálogo y en una columna de la Lista y del Gantt.
- **Etiquetas**: por proyecto, con nombre (sin distinguir mayúsculas) y color. En el
  diálogo se añaden con un campo con sugerencias; si no existen se crean con un color
  estable según su nombre. Se ven como «chips» de color en el Tablero y en una columna
  de la Lista y del Gantt.
- **Etiquetas del proyecto** (botón de la barra del proyecto): alta, renombrado, cambio
  de color (selector de color de GTK) y borrado de las etiquetas, con el número de
  tareas que usa cada una.

## Vistas de un proyecto

Un rail de iconos vertical (al estilo GNOME Planner) da acceso a las vistas de un
proyecto; ese mismo panel centraliza la creación/edición/borrado de tareas y la
propagación de jerarquía y dependencias al arrastrar en el Gantt.

- **Lista**: listado plano con indentación de jerarquía (líneas conectoras estilo
  `tree`), búsqueda por texto y filtro por columna del tablero. Columnas: título,
  asignado, columna, prioridad, etiquetas, inicio, planificado, límite, duración y
  % completado (con el símbolo %).
- **Tablero (Kanban)**: una columna por cada columna del tablero, cada una con su
  propio color, con tarjetas arrastrables entre ellas. Alta, renombrado, reordenación
  y borrado de columnas desde un botón de ajustes propio de esta vista (con migración
  de las tareas que queden sin columna). Cada tarjeta muestra el icono de prioridad, el
  título, los avatares, las etiquetas y botones para archivar y eliminar la tarea.
  Una de las columnas se puede marcar como «de completadas» (ver
  [Columna de completadas](#columna-de-completadas)).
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
  - Las columnas Prioridad y Etiquetas del árbol están ocultas por defecto y se
    activan desde el menú de columnas visibles, junto a las demás.
  - Regla de fechas según la escala: Diario marca días; Semanal y Mensual, semanas;
    Trimestral y Anual, meses (con el año en enero). Es la misma regla que usa Uso.
  - Doble clic o menú contextual (botón derecho) para editar/eliminar una tarea,
    también disponible en Lista y Tablero.
- **Recursos**: alta/edición de personas, con avatar (color o imagen local; preparado
  para el avatar de GitHub al vincular) y carga por persona.
- **Uso de recursos**: ocupación en el tiempo por persona; los días con más del 100 %
  de dedicación se marcan en rojo. Si una persona ya está asignada en un ancestro, la
  tarea hija no vuelve a sumar su carga. Las barras llevan también la línea de holgura y
  la bandera de la fecha límite, con los mismos colores y el mismo tooltip que en el
  Gantt, y la regla de fechas es la misma que la del Gantt.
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
"Mostrar completadas" (en la barra del proyecto y en el Gantt global) viene activado
por defecto; al desactivarlo oculta las tareas al 100 %, y una tarea resumen solo se
oculta si toda su rama está completada.

## Columna de completadas

En el diálogo de columnas del tablero, el botón ✓ de una fila la marca como columna «de
completadas» (solo una por proyecto; pulsarlo de nuevo la desmarca). Mientras no haya
ninguna marcada, no cambia nada. Con una marcada:

- Una tarea que **entra** en ella (arrastrándola en el Tablero, cambiando su columna en
  el diálogo de tarea o al sincronizar con GitHub) pasa al 100 %, y recuerda el
  porcentaje que tenía.
- Al **salir** de ella estando al 100 %, recupera ese porcentaje (0 % si no lo había).
  Si el porcentaje ya se había bajado a mano, no se toca.
- Una tarea nueva creada directamente en esa columna sale al 100 %.
- Marcar la columna no completa retroactivamente las tareas que ya estén en ella.

## Archivo de tareas

Para quitar de en medio lo que ya no interesa sin borrarlo, una tarea se puede
**archivar**: desaparece de todas las vistas (Lista, Tablero, Gantt, Gantt global, Uso e
Informes) y de las candidatas a tarea padre o dependencia.

- Se archiva desde el menú contextual de la Lista y del Gantt, el botón de las tarjetas
  del Tablero, el botón «Archivar» del diálogo de tarea, o en bloque con «Archivar
  completadas…» (menú de archivo de la barra del proyecto), que archiva las tareas
  completadas junto con su rama, solo si toda la rama está al 100 %.
- Archivar una tarea archiva también sus subtareas. El progreso de una tarea resumen
  sigue contando a sus subtareas archivadas.
- «Tareas archivadas…» (mismo menú) lista las archivadas con búsqueda y permite
  desarchivarlas por tarea o todas a la vez. Al desarchivar una tarea vuelve con sus
  subtareas y con sus ancestros archivados.
- Es solo local: archivar no cambia nada en GitHub, y la sincronización no resucita ni
  duplica las tareas archivadas.

## Comentarios

Cada tarea tiene una pestaña de comentarios (texto en Markdown, con autor y fecha) en la
que se puede añadir, editar y eliminar. Si la tarea está vinculada a un issue, se
sincronizan con los comentarios del issue (ver [Integración con GitHub](#integración-con-github)).

## Integración con GitHub

Un proyecto se puede vincular, de forma opcional, a un repositorio de GitHub y a un
GitHub Project (v2). La sincronización es bidireccional:

- **Traer (pull)**: importa los issues del repositorio y los campos del Project como
  tareas, actualizando las que ya estén vinculadas por número de issue y creando las
  que falten.
- **Enviar (push)**: al cambiar una tarea vinculada, actualiza su issue en GitHub
  (incluido su estado abierto/cerrado según el % completado); si una tarea no tiene
  issue asociado pero el proyecto sí tiene repositorio, crea uno nuevo.

También se sincronizan:

- **Etiquetas**: se traen con su color; al enviar, las del issue se fusionan a tres
  bandas (lo que GitHub tiene ahora, lo que tenía en el último sync y lo que hay en
  local) para no borrar las que otras personas hayan puesto en GitHub. Las etiquetas
  nuevas se crean en el repositorio. Renombrar, cambiar el color o borrar una etiqueta
  del proyecto se aplica también en el repositorio (borrarla la quita de todos sus
  issues); si la etiqueta aún no existe allí, no es un error.
- **Prioridad**: con el campo de selección «Priority» (o «Prioridad») del Project v2,
  si existe. Reconoce nombres como High/Medium/Low, Alta/Media/Baja y P0/P1/P2; una
  opción que no reconoce no se toca. Quitar la prioridad en local no la quita en GitHub.
- **Comentarios**: se traen los de los issues (nuevos, editados y borrados allí) y los
  escritos en local se publican en el issue; al borrar uno en local se borra también en
  GitHub. Una edición local pendiente de enviar no la pisa un pull: se avisa como
  conflicto y se envía la versión local.
- **Eliminar una tarea**: borra también el issue en GitHub, o lo cierra como «no
  planificado» si no hay permisos de administrador, y quita su item del Project. El
  siguiente pull no la vuelve a traer.
- **Columnas del tablero**: al cerrar el diálogo de columnas tras cambiarlas, sus
  nombres, orden, altas y bajas se envían al campo «Status» del Project v2. GitHub
  regenera los ids de las opciones, así que después se reasocian y se restituye el
  estado de cada item. Los renombrados hechos en GitHub no se traen a local.
- Una sincronización o un envío espera a que termine cualquier otro que esté en curso
  (así no se leen las tareas mientras se reemplazan las columnas), y las lecturas se
  reintentan una vez ante un fallo de red.

Un proyecto sin token de GitHub no sincroniza; ver [[Instalación y uso]].
