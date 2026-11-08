# Interfaz de usuario

## Ventana principal

Un panel lateral colapsable lista los proyectos (alta, baja, y los botones de editar y eliminar de cada
uno); al elegir uno se muestra su detalle. La cabecera da acceso a **Preferencias** y a **Acerca de**. La
barra del proyecto tiene el botón «Nueva tarea», el filtro «Mostrar completadas», el menú de archivo, el
botón de etiquetas del proyecto y los botones para vincular y sincronizar con GitHub.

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
  - Doble clic o menú contextual (botón derecho) para editar, archivar o eliminar una tarea,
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

## Comentarios

Cada tarea tiene una pestaña de comentarios (texto en Markdown, con autor y fecha) en la
que se puede añadir, editar y eliminar. Si la tarea está vinculada a un issue, se
sincronizan con los comentarios del issue (ver «Integración con GitHub» en [Especificaciones técnicas](es-01-3-especificaciones-tecnicas)).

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

## Vencimientos

El nombre de una tarea se pinta en **naranja** cuando ya pasó su final planificado y
en **rojo** cuando ya pasó su fecha límite (con un margen configurable en días); las
tareas completadas o sin fechas no se marcan, y el tooltip explica el aviso. El filtro
"Mostrar completadas" (en la barra del proyecto y en el Gantt global) viene activado
por defecto; al desactivarlo oculta las tareas al 100 %, y una tarea resumen solo se
oculta si toda su rama está completada.

## Preferencias

Idioma (Sistema/Español/English), tema (Sistema/Claro/Oscuro), días de aviso rojo antes de la fecha límite,
estilo de la barra de las tareas resumen del Gantt y Personal Access Token de GitHub. Los ajustes se
guardan en `~/.config/gnomilestone/settings.json`; el idioma y el tema se aplican al reiniciar.
