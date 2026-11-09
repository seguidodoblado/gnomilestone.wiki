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
  recursos activos). Debajo, el reparto por persona (tareas y progreso medio) y la ruta
  crítica: las tareas con alerta roja sobre una línea de tiempo de 7 días.
- **Documentación**: la documentación propia del proyecto (ver
  [Documentación del proyecto](#documentación-del-proyecto)).

## Gantt global

Una vista aparte superpone los proyectos que se marquen con checks en un único
diagrama, para detectar solapes entre ellos sin entrar en cada uno por separado.

## Documentación del proyecto

Cada proyecto tiene su propia documentación, escrita y editada dentro de la aplicación (no lee ficheros
externos ni rutas locales). Se organiza en cuatro secciones, cada una con su icono:

- **Arquitectura**, **Especificaciones** y **Decisiones técnicas**: tienen subsecciones editables. Al crear un
  proyecto vienen estas: Arquitectura (Visión general, Componentes y Flujos, esta última de diagramas),
  Especificaciones (Modelo de datos, Datos de usuario, Interfaz, Integraciones y Funcionalidades) y
  Decisiones técnicas (General). El botón «+» de la sección añade una subsección, a elegir entre **Notas** y
  **Diagramas**; una subsección se renombra y se elimina (con todo su contenido) desde su cabecera.
- **Blueprint**: tiene tres subsecciones fijas, calculadas desde las tareas del proyecto (ver
  [Blueprint](#blueprint)).

### Panel de navegación y búsqueda

A la izquierda hay un árbol: cada sección se pliega y despliega pulsando su cabecera; cada subsección tiene una
flecha que muestra sus notas (anidadas según su jerarquía) o sus diagramas. Pulsar una nota la abre en su vista
completa y deja visible su nivel; pulsar un diagrama abre su ventana. El borde entre el árbol y el contenido se
arrastra para cambiar su ancho. Encima del árbol, el campo de búsqueda encuentra notas y diagramas (título,
contenido y textos de los diagramas) sin distinguir mayúsculas ni acentos y exigiendo todas las palabras; cada
resultado muestra su ruta y un extracto con la coincidencia resaltada, y al elegirlo abre el elemento.

### Notas

Una subsección de notas muestra **tarjetas** de altura fija con un degradado gris discreto que sigue al tema.
Cada tarjeta lleva el título, un resumen con el formato ya aplicado (incluidos los bloques de código y los
diagramas Mermaid, en versión compacta), la fecha de la última modificación con un icono, la versión
actual (`v3`) si hay versiones anteriores, el estado y el botón **Subpáginas**. Un doble clic abre la ventana de
edición; el botón de ampliar de la esquina abre la vista completa.

- **Nueva nota** es un botón desplegable: nota en blanco o una plantilla según la sección (decisión técnica
  ADR en Decisiones técnicas, especificación en Especificaciones y componente en Arquitectura).
- **Ventana de edición** (independiente): título, estado (Sin estado, Borrador, Vigente u Obsoleta), página
  padre y el editor Markdown con barra de formato y vista previa. **Guardar** aplica los cambios y **Cancelar**
  (o cerrar la ventana) los descarta, avisando antes si hay cambios sin guardar. **Eliminar** y **Versiones**
  solo aparecen en notas ya guardadas; una nota nueva no existe hasta que se guarda.
- **Vista completa**: la nota entera en una página de lectura, con su estado, la ruta de páginas padre, un
  índice lateral de títulos (si tiene al menos dos; el borde se arrastra para ensanchar el índice y el título
  completo sale en el tooltip), sus subpáginas, las notas que la enlazan («Enlazada desde») y su historial de
  versiones. Esc la cierra y «Editar» pasa a la edición.
- **Subpáginas**: una nota puede colgar de otra de su misma subsección. «Subpáginas» en la tarjeta entra en su
  nivel, con una ruta de migas para volver; «Nueva nota» dentro de un nivel crea una subpágina de ese nivel. Al
  borrar una nota, sus subpáginas suben a colgar de su abuela.
- **Enlaces internos** en el Markdown: `[[Título]]` o `[[Título|texto]]` enlaza con la nota, el diagrama o la
  tarea con ese título (en ese orden de prioridad, sin distinguir mayúsculas ni acentos) y `#27` con la tarea
  vinculada al issue 27. Los que no se resuelven se ven tal cual (`[[Texto]]`). Un clic en un enlace abre la nota,
  el diagrama o la tarea.
- **Bloques de código**: una valla ```` ```lenguaje "leyenda" ```` se muestra con cabecera (lenguaje y leyenda),
  botón de copiar, botón de plegar, numeración de líneas, coloreado de sintaxis y la fuente monoespaciada del
  sistema. Una línea `---` se dibuja como una línea que ocupa todo el ancho.
- **Mermaid**: un bloque ```` ```mermaid ```` con un diagrama de flujo (`graph` o `flowchart`) se dibuja como
  diagrama, con un botón para ver y copiar su código. Admite formas de nodo (`A[…]`, `A(…)`, `A{…}`, `A([…])`,
  `A((…))`), flechas continuas, discontinuas y gruesas con o sin punta, etiquetas, cadenas y grupos (`A & B --> C`);
  los demás tipos de Mermaid (secuencia, clases…) se muestran como código con un aviso.
- **Versiones**: cada «Guardar» sobre una nota ya existente guarda su versión anterior (hasta 50). El botón
  **Versiones** de la ventana de edición lista las versiones, muestra su contenido o lo que cambia hasta el
  contenido actual y permite restaurar una; restaurar la devuelve al editor y no se aplica hasta guardar.

### Diagramas

Una subsección de diagramas muestra tarjetas con la miniatura de cada diagrama. La ventana de edición (con
Guardar, Cancelar, Eliminar y Versiones, igual que las notas) trae un lienzo con rejilla:

- Los botones **Inicio**, **Paso**, **Decisión** y **Fin** añaden un elemento (cada uno con el icono de su forma).
- Con **Seleccionar**, un clic marca un elemento o una flecha, arrastrar un elemento lo mueve, arrastrar el fondo
  desplaza la vista, doble clic edita su texto (o la etiqueta de una flecha) y **Supr** borra lo marcado.
- Con **Conectar**, arrastrar de un elemento a otro crea una flecha (no admite bucles ni duplicados).
- Zoom con los botones, **Ajustar a la vista** o Ctrl+rueda sobre el puntero; la rueda sola desplaza.

### Blueprint

Sus tres subsecciones se calculan desde las tareas y se pueden ampliar con el zoom (botones, Ctrl+rueda bajo el
puntero y «Ajustar a la vista», que es lo que se ve al abrir):

- **Historial**: línea de tiempo vertical con una tarjeta por día y las tareas completadas ese día (también las
  archivadas), de lo más antiguo a lo más reciente. La fecha es la de la última modificación de la tarea.
- **Hitos**: una tarjeta por hito, con su fecha, estado (Pendiente, Vencido o Completado), avance medio de las
  tareas de las que depende y una barra de progreso. Al pulsarla se despliegan esas tareas y sus subtareas.
- **Roadmap**: línea de tiempo en espina de pescado: el nombre del proyecto a la izquierda y, alternando arriba y
  abajo, los hitos (en ámbar) y las tareas de primer nivel con fecha, en orden cronológico; las completadas se ven
  atenuadas.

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
