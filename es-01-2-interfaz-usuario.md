# Interfaz de usuario

## Ventana principal

Un panel lateral colapsable lista los proyectos (alta, baja, y los botones de editar y eliminar de cada
uno, con su avance medio y una barra de progreso); al elegir uno se muestra su detalle. El campo «Nombre» de arriba filtra la lista mientras se escribe (en
cualquier parte del nombre, sin distinguir mayúsculas). Intro abre el proyecto cuyo nombre sea exactamente el
escrito y, si no hay ninguno, crea uno nuevo con ese nombre; el botón «+» crea siempre, aunque el nombre se
repita. La cabecera da acceso a **Preferencias** y a **Acerca de**. La
barra del proyecto tiene el botón «Nueva tarea», el filtro «Mostrar completadas», el menú de archivo, el
botón de etiquetas del proyecto, el botón de GitHub (que abre la ventana de
[Sincronización](#ventana-de-sincronización)) y el de sincronizar. Con el panel de proyectos plegado, el título de la
ventana pasa a «GnoMilestone — nombre del proyecto».

## Ventana de sincronización

Tiene una página por proveedor (hoy solo GitHub; con más de uno aparece una barra lateral). Cada proyecto tiene una sola
conexión. La página de GitHub guarda el vínculo (propietario, repositorio y Project v2) y ofrece sus plantillas:
**Usar el flujo de estados de GitHub** (reutiliza o crea las columnas y las envía al Status del Project) y **Añadir las
etiquetas por defecto de GitHub**.

## Vistas de un proyecto

Un rail de iconos vertical (al estilo GNOME Planner) da acceso a las vistas de un
proyecto; ese mismo panel centraliza la creación/edición/borrado de tareas y la
propagación de jerarquía y dependencias al arrastrar en el Gantt.

- **Lista**: listado plano con indentación de jerarquía (líneas conectoras estilo
  `tree`), búsqueda por texto y filtro por estado (la columna del tablero). Columnas: título,
  asignado, columna (con un punto del color de esa columna del tablero), prioridad, tipo, etiquetas, issue, inicio,
  planificado, límite, real, duración y % completado (con el símbolo %). Las tareas padre se pliegan con ▾/▸ junto al título
  (con el número de subtareas al plegar, teclas ←/→ y el estado recordado entre sesiones; la búsqueda y el filtro de columna lo
  ignoran), y un icono de enlace indica, en su tooltip, de qué tareas depende. El botón `⋯` junto al filtro elige qué
  columnas se ven (todas salvo «Issue», que empieza oculta; «Título» no se puede ocultar) y la elección se
  recuerda entre sesiones. La columna «Issue» muestra `#N` como enlace que abre el issue de GitHub en el
  navegador; vacía si la tarea no tiene issue. Todas las columnas, «Título» incluida, se pueden estrechar y
  ensanchar arrastrando el borde derecho de su cabecera. Al guardar una tarea editada, la lista conserva la
  selección y su posición.
- **Tablero (Kanban)**: una columna por cada columna del tablero, cada una con su
  propio color, con tarjetas arrastrables entre ellas. Alta, renombrado, reordenación
  y borrado de columnas desde un botón de ajustes propio de esta vista (con migración
  de las tareas que queden sin columna). Cada tarjeta muestra el icono de prioridad, el
  título, los avatares, las etiquetas y botones para archivar y eliminar la tarea. Una subtarea muestra encima
  del título un chip con el nombre de su tarea padre (`↑ Padre`) y una tarea con subtareas muestra
  «Subtareas: x/y» y una cápsula por cada subtarea, rellena según su avance (el texto cambia de color donde cruza
  el relleno). Pulsar el chip del padre filtra el Tablero a esa tarea y sus subtareas (con «Quitar filtro»). Una tarea que
  contribuye a un Hito lo muestra con un rombo ámbar. Al arrastrar, lo que sigue al puntero es la propia
  tarjeta, y una línea de color marca dónde caerá: antes o después de la tarjeta sobre la que se suelta (según
  la mitad superior o inferior en que esté el puntero), o al final de la columna si se suelta en un hueco o en
  una columna vacía. La posición se conserva y es el mismo orden que usan la Lista y el Gantt (reordenar en el
  Tablero reordena también allí a las tareas hermanas).
  Todas las columnas miden lo mismo que la más ancha, también las vacías, y se muestra su descripción. Cerca del borde de una
  columna o del tablero, al arrastrar una tarjeta, estos se desplazan solos; sin ninguna tarjeta cogida, pulsar y arrastrar el
  fondo desplaza el tablero en horizontal. A la derecha de cada tarjeta, el avatar, archivar y eliminar van en una columna
  vertical, para dar todo el ancho al título. Una tarea en una columna de «Duplicate» pide el issue original al soltarla.
  Una de las columnas se puede marcar como «de completadas» (ver
  [Columna de completadas](#columna-de-completadas)).
- **Gantt**: árbol de tareas sincronizado en scroll con las barras (reparto en un
  `Gtk.Paned` arrastrable, columnas del árbol redimensionables por separado). Incluye:
  - Barras con relleno de progreso y flechas de dependencia (curva bézier). Los Hitos se ven «por conseguir»: un rombo ámbar
    hueco en la regla de fechas (relleno al cumplirse; el tooltip da título y estado) con una línea de meta discontinua que
    cruza todas las filas; doble clic en el rombo lo edita, y «Nuevo hito» crea otro.
  - Arrastrar una barra mueve su inicio; arrastrar su borde derecho cambia la
    duración, siempre encajado al día, con vista previa en vivo.
  - Al mover o redimensionar una tarea con subtareas, estas la siguen o se recortan en
    cascada a cualquier profundidad; una subtarea nunca se sale del rango de su padre. La misma regla se aplica al guardar el diálogo de tarea y al
    sincronizar con GitHub.
  - Al elegir una tarea en el árbol, si su barra no se ve entera, el calendario se desplaza hasta ella. Al recargar
    las filas se conserva la posición vertical.
  - Las tareas dependientes se desplazan en cascada para no solaparse.
  - Línea vertical del día actual, zoom con los botones o Ctrl+rueda del ratón.
  - Fecha límite señalada con una línea discontinua de holgura y una bandera cuyo
    color indica la urgencia (vencida, planificación superada o con margen).
  - Las columnas Prioridad y Etiquetas del árbol están ocultas por defecto y se
    activan desde el menú de columnas visibles, junto a las demás.
  - Regla de fechas de dos niveles según la escala: Diario, el mes arriba y cada día abajo («mar 24»);
    Semanal y Mensual, el mes arriba y cada lunes abajo; Trimestral y Anual, el año arriba y cada mes
    abajo. La etiqueta del mes o año sigue al borde izquierdo visible, los meses alternos llevan un tinte
    suave (también en el lienzo), las líneas de cuadrícula siguen el ritmo de la regla y el día actual se
    señala con una pastilla roja «Hoy». Es la misma regla que usa Uso.
  - El lienzo cubre al menos seis meses a cada lado de hoy, así que se puede recorrer el calendario hacia
    atrás y hacia delante aunque las tareas sean recientes. Al abrir un proyecto, y con el botón «Hoy», el
    eje se centra en el día actual. Además de la rueda y la barra horizontal, se puede **arrastrar el fondo
    o la regla con el ratón** para moverse entre fechas; si se empieza a arrastrar sobre una barra, lo que
    se mueve es la tarea.
  - En las escalas anchas (Semanal y más) las barras pequeñas, de 8 px como mínimo, llevan su título a la
    derecha, tras la bandera de la fecha límite si la hay. Al dejar el cursor sobre una barra, un tooltip
    da el título, las fechas con su duración, el porcentaje completado y los asignados.
  - Doble clic o menú contextual (botón derecho) para editar, archivar o eliminar una tarea,
    también disponible en Lista y Tablero.
- **Recursos**: cuatro categorías (Personas, Equipos, Medios y Lugares), cada una con su filtro; la vista abre en Personas.
  - Cada persona es una **tarjeta de visita** a todo el ancho, con el contorno degradado del color de su avatar:
    avatar, nombre, cargo, email y teléfono (si falta alguno, se lee «Sin cargo», «Sin email»…) y, debajo, tres
    tablas (Equipos, Medios y Lugares) con todos los datos de cada elemento. Cada fila tiene un lápiz para editarlo y
    una papelera para eliminarlo; el «+» de la sección añade uno existente (con sugerencias) o crea uno nuevo y abre
    su formulario. La cabecera lleva editar, eliminar y plegar; el botón junto a los filtros pliega o despliega todas
    las tarjetas (el estado se recuerda mientras la aplicación está abierta; plegada, la tarjeta deja el resumen
    «N equipos · N medios · N lugares»).
  - **Equipos** (hardware): tipo, marca, modelo, número de serie, fecha de compra, garantía hasta, estado y notas.
    **Medios** (licencias y accesos): tipo, proveedor, identificador, caducidad, coste y notas. **Lugares**: tipo
    (oficina, remoto, coworking…), dirección y notas. Cada uno se edita con su propio formulario, que incluye
    «Asignado a». Un equipo, un medio o un lugar pertenece como mucho a una persona; una persona puede tener varios.
    Los filtros Equipos, Medios y Lugares los muestran en una tabla con las columnas de su tipología.
  - Avatar: color, imagen local o **Traer datos de GitHub**, que rellena el nombre completo, el email público y el
    avatar del usuario de GitHub (el indicado en la persona o, si no, su nombre; usa la cuenta de GitHub conectada).
    El lápiz de la persona abre nombre, usuario de GitHub, cargo, email, teléfono y alcance global.
  - Eliminar un recurso pide confirmación y dice cuántas tareas deja sin asignar y, en una persona, cuántos equipos,
    medios y lugares quedan libres.
- **Uso de recursos**: ocupación en el tiempo por persona (los equipos, medios y lugares no cuentan); los días con más del 100 %
  de dedicación se marcan en rojo. Si una persona ya está asignada en un ancestro, la
  tarea hija no vuelve a sumar su carga. Las barras llevan también la línea de holgura y
  la bandera de la fecha límite, con los mismos colores y el mismo tooltip que en el
  Gantt, y la regla de fechas, el centrado en hoy («Hoy»), el arrastre del fondo, las
  etiquetas fuera de las barras pequeñas y el tooltip de la barra son los mismos que en el Gantt.
  - Cada persona tiene una **cabecera** con su nombre, su carga máxima y su carga de cada día, y una flecha
    para plegar o desplegar sus tareas (en la vista de un proyecto empiezan desplegadas; en el Uso global,
    plegadas). Las personas sin tareas con fecha no llevan flecha.
  - La carga usa una única escala de tres colores —verde poca (por debajo del 70 %), azul normal, rojo
    sobrecarga (más del 100 %)—, la misma en la franja superior del equipo y en el fondo de cada persona;
    la leyenda son cuadraditos de color con su etiqueta.
  - Una línea de resumen indica cuántas personas están sobrecargadas y cuántos días de sobrecarga tiene el
    equipo, en total y en el mes actual.
  - El buscador filtra las personas por nombre (la franja del equipo sigue contando a todos).
  - Pulsar una fila del panel izquierdo la deja resaltada y lleva el calendario a su barra (en una persona, a la
    primera). Los botones «Hoy», zoom y escalas quitan el resaltado. Funciona también en el Uso global.
  - Un clic en una barra abre directamente la tarea, como en el Gantt; la dedicación se edita en su diálogo.
  - El panel de personas se redimensiona arrastrando su divisor y recuerda su ancho; mientras no se haya
    ajustado, arranca lo bastante ancho para leer el nombre más largo.
- **Informes**: un resumen arriba (tareas, completadas y progreso medio), la casilla «Incluir archivadas» y cinco pestañas:
  - **Resumen**: Estado general (progreso global, sin empezar, en curso, completadas, vencidas y progreso medio) y Riesgo
    temporal (alertas rojas, planificación pasada, próximas 7 días, recursos activos y tareas sin asignar).
  - **Flujo de trabajo**: Tareas por estado (barras o circular, a elegir), **Ritmo de trabajo** (mapa de calor de la
    actividad diaria; ver [Ritmo de trabajo](#ritmo-de-trabajo)), Tiempo medio por columna y Acumulación por columna (CFD).
  - **Planificación**: Ritmo de avance (burndown o burnup, con su desviación respecto al ideal), Desviación de
    planificación, Fechas planificadas frente a reales y Ruta crítica (la cadena de dependencias y una línea de tiempo de
    7 días centrada en el primer evento crítico).
  - **Equipo**: Reparto por persona (tareas y progreso medio), Tareas por tipo y persona (hechas en 30 días o abiertas) y
    Resultados y riesgo por persona (hechas en 30 días, a tiempo, estancadas, urgentes y vencidas). Solo cuentan personas, y
    se nombran por su usuario de GitHub si lo tienen (si no, por su nombre).
  - **Auditoría**: qué usuario de gestión hizo cada cambio (ver [Usuarios y auditoría](#usuarios-y-auditoría)).
- **Documentación**: la documentación propia del proyecto (ver
  [Documentación del proyecto](#documentación-del-proyecto)).

## Ritmo de trabajo

Es el panel de Informes que muestra, como un mapa de calor, cuánto se ha trabajado cada día en el proyecto.
Cada casilla es un día; cuanto más caliente su color, más actividad registrada tuvo ese día respecto al día más
activo del historial del proyecto (verde, azul, amarillo, naranja y rojo; gris con borde si no hubo ninguna). El
selector de arriba a la derecha alterna entre dos vistas:

- **Anual**: una casilla por cada día del año en curso (24 columnas × 16 filas, de izquierda a derecha y de
  arriba abajo desde el 1 de enero).
- **Mensual**: una casilla por cada día del mes en curso (7 columnas × 5 filas, desde el día 1).

La actividad sale del historial de las tareas: cada cambio registrado suma un peso al día en que ocurrió, y los
cambios de lo más importante (columna, fecha de fin real) pesan más que los de menor entidad. Los pesos exactos,
qué cuenta y qué no están en [Especificaciones técnicas](es-01-3-especificaciones-tecnicas#ritmo-de-trabajo-actividad-y-pesos).
El panel se vuelve a calcular cada vez que la vista del proyecto se refresca (al guardar una tarea, arrastrar
en el Tablero o el Gantt, o sincronizar con GitHub). Al pie, una leyenda de la escala de color y el total de
actividad registrada.

## Usuarios y auditoría

Quien maneja la aplicación es un **usuario de gestión** (distinto de un recurso, que es quien trabaja en las tareas). Es
global, y el primero se crea solo con el nombre de la sesión del sistema. Cada cambio que se guarda en una tarea queda
firmado con el usuario activo en el historial. La pestaña **Auditoría** de Informes permite elegir el usuario activo, crear
(«Nuevo…»), renombrar y eliminar usuarios (sus cambios pasan a «Sin autor»), «Atribuir cambios sin autor» (firma con el
usuario activo los cambios anteriores del proyecto sin autor), y muestra los cambios por usuario y el **Registro de cambios**
(fecha, usuario, tarea, cambio y detalle), filtrable por usuario o por «Sin autor». Los cambios de columna muestran su nombre, también si la columna se eliminó
después («(columna eliminada)» en los eventos antiguos).

## Vista global

Una vista aparte, con un conmutador **Gantt | Uso**, trabaja con varios proyectos a la vez, elegidos con checks.

- **Gantt global**: superpone los proyectos marcados en un único diagrama, para detectar solapes entre ellos
  sin entrar en cada uno por separado.
- La lista «Proyectos a sumar» del Uso global tiene su propio scroll.
- **Uso global**: suma la ocupación de cada persona en todos los proyectos marcados, para ver su carga real
  aunque esté dada de alta por proyecto. Las personas se agrupan por nombre (sin distinguir mayúsculas) y, si
  coinciden en una misma tarea, cuenta una sola vez. Cada tarea indica su proyecto en el lateral, y las
  personas arrancan plegadas.

## Documentación del proyecto

Cada proyecto tiene su propia documentación, escrita y editada dentro de la aplicación (no lee ficheros
externos ni rutas locales). Se organiza en cinco secciones, cada una con su icono:

- **Visión general**: su subsección «Contexto del proyecto» se rellena sola con los ficheros del repositorio de GitHub
  (README, Código de conducta, Contribuyendo, Licencia y Seguridad) cada vez que se sincroniza; GitHub manda, así que si
  una nota difiere se sobrescribe y su versión anterior queda en «Versiones». El HTML de los README se convierte a Markdown
  y los badges y logotipos se muestran como imágenes (solo HTTPS, con caché en disco).
- **Arquitectura**, **Especificaciones** y **Decisiones técnicas**: tienen subsecciones editables. Al crear un proyecto
  vienen estas: Arquitectura (Diseño y estructura, Stack y empaquetado, Calidad y entrega, y Diagramas, esta última de
  diagramas), Especificaciones (Modelo de datos, Datos de usuario, Interfaz, Integraciones y Funcionalidades) y
  Decisiones técnicas (General). El botón «+» de la sección añade una subsección, a elegir entre **Notas** y
  **Diagramas**, con un selector de icono; una subsección se renombra, cambia de icono y se elimina (con todo su
  contenido) desde su cabecera. Cada subsección predefinida lleva su propio icono simbólico, distinto del de su sección
  y del de las demás; el selector ofrece una cuadrícula de iconos del tema y «Por defecto» devuelve el genérico de su
  tipo. En Visión general, las notas «Licencia», «License», «Licence» y «COPYING» se muestran con una balanza.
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
- **Hitos**: un **Hito** es un punto de control con fecha objetivo, un Milestone de GitHub; no es una tarea (no tiene
  columna, recursos, duración ni issue). Una tarjeta por hito, con su fecha, estado (Pendiente, Vencido o Completado), el
  avance medio de las tareas que contribuyen a él (ponderado por su duración) y una barra de progreso. Al pulsarla se
  despliegan esas tareas y sus subtareas; «Añadir tareas…» (casillas para marcar varias), ✕ para quitar y ▾/▸ para
  plegar. «Nuevo hito» y el lápiz de cada tarjeta abren el diálogo del hito (título, fecha objetivo, descripción y
  «Conseguido»: también se da por conseguido al completar todas sus tareas).
- **Roadmap**: línea de tiempo en espina de pescado: el nombre del proyecto a la izquierda y, alternando arriba y
  abajo, los hitos (en ámbar) y las tareas de primer nivel con fecha, en orden cronológico; las completadas se ven
  atenuadas. Una marca «Hoy» separa el pasado (más tenue) del futuro.

## Diálogo de tarea

El alta y la edición de una tarea se hacen en una ventana normal (ni modal ni
dependiente de la principal, para poder maximizarla) con pestañas:

- **General**: título, descripción, tarea padre, columna, prioridad, tipo (trabajo, error o funcionalidad, con icono),
  hito y etiquetas. La
  descripción se escribe en Markdown con una barra de formato (negrita, cursiva,
  tachado, código, enlace, título, listas, lista de tareas y cita) y se puede alternar
  con una vista previa renderizada. Al pulsar Enter en una línea de lista, lista numerada, lista de tareas o cita,
  la línea siguiente empieza con su prefijo (la numeración sigue y las casillas nacen sin marcar); pulsar Enter
  en un elemento vacío quita el prefijo y termina la lista, y Mayús+Enter salta de línea sin prefijo. Los
  botones de línea (título, listas, cita) son interruptores: pulsarlos de nuevo quita el prefijo, también el de
  la lista numerada. La tarea padre se elige en una lista con búsqueda
  que muestra la jerarquía con los mismos conectores que la Lista; la búsqueda mira en cualquier parte del
  título.
- **Fechas y progreso**: inicio, final planificado («Planificado»), fecha límite
  («Límite»), duración en días y porcentaje completado. Cada fecha se elige en un
  calendario con atajos (Hoy, Mañana, Próxima semana —el lunes siguiente— y Sin fecha),
  que aplican y cierran al momento; el día marcado en el calendario se confirma con
  «Aplicar». Duración, inicio y final se mantienen coherentes: cambiar la duración
  mueve el final, cambiar el final recalcula la duración y cambiar el inicio desplaza el
  final conservando la duración. El porcentaje se ajusta con un deslizador y botones
  de 0/25/50/75/100 %. El final planificado es el último
  día inclusive (del 11 al 15 son 5 días), como explica el tooltip de esos campos. «Planificado inicial» guarda
  la planificación base en la primera vez que se guarda y queda bloqueado hasta marcar «Desbloquear edición».
  «Final real» se rellena solo: al llegar al 100 % (con el deslizador, los botones o al pasar a la columna de
  completadas) toma la fecha de hoy si estaba vacío, y al bajar de 100 % se borra; una fecha puesta a mano se
  respeta mientras la tarea siga completa.
- **Asignaciones**: personas asignadas con su dedicación (deslizador y botones de
  0/25/50/75/100 %). El autocompletado solo ofrece personas, no equipos, medios ni lugares.
- **Dependencias**: lista con búsqueda y jerarquía; una dependencia que crearía un
  ciclo se rechaza. Completar una tarea (100 % o columna de completadas, en el diálogo o arrastrando en el
  Tablero) cuando alguna dependencia no está al 100 % abre un aviso que las nombra con su porcentaje y ofrece
  «Cancelar» o «Completar de todos modos».
- **Comentarios** (solo al editar una tarea ya guardada).
- **Historial** (solo al editar): los cambios registrados de la tarea, del más reciente al más antiguo, cada uno con
  su fecha y, si cambia un valor, «antes → después». Es la fuente del [Ritmo de trabajo](#ritmo-de-trabajo) de
  Informes.

Los errores de validación marcan en rojo el campo concreto y llevan a su pestaña. Cerrar
con cambios sin guardar pide confirmación. Al crear hay un botón «Guardar y crear otra»
y al editar, «Archivar» y «Eliminar» (con confirmación).

## Etiquetas y prioridad

- **Prioridad**: sin prioridad, baja, media, alta o urgente, con un icono propio por nivel
  (doble chevron rojo, dos barras naranjas y chevron azul). Se muestra en las tarjetas
  del Tablero, en el selector del diálogo y en una columna de la Lista y del Gantt.
- **Etiquetas**: por proyecto, con nombre (sin distinguir mayúsculas) y color. En el
  diálogo se añaden con un campo con sugerencias; si no existen se crean con un color
  estable según su nombre. Se ven como «chips» de color en el Tablero y en una columna
  de la Lista y del Gantt.
- **Etiquetas del proyecto** (botón de la barra del proyecto): alta, renombrado, cambio
  de color (selector de color de GTK), descripción (hasta 100 caracteres) y borrado de las etiquetas, con el número de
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

Idioma (Sistema/Español/English), tema (Sistema/Claro/Oscuro), días de aviso rojo antes de la fecha límite, días sin
cambios para considerar estancada una tarea (Informes), estilo de la barra de las tareas resumen del Gantt y Personal Access Token de GitHub. Los ajustes se
guardan en `~/.config/gnomilestone/settings.json`; el idioma y el tema se aplican al reiniciar.
