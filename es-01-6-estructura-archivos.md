# Estructura de archivos

Paquete `gnomilestone` en `src/gnomilestone/`, con la interfaz en `ui/`.

## Núcleo

| Módulo | Qué hace |
| --- | --- |
| `app.py` | Punto de entrada (`gnomilestone.app:main`) y arranque de `Gtk.Application`; añade `assets/icons` a la ruta de búsqueda de iconos y registra `kill -USR1 <pid>` para volcar la pila de Python de todos los hilos (diagnóstico de cuelgues); con `GNOMILESTONE_DEBUG=1` imprime cada aviso de GTK con la pila de Python. |
| `models.py` | Modelos de datos: proyectos, tareas, subtareas (con prioridad, archivo y porcentaje previo), dependencias, columnas de tablero (`EstadoTablero`, con la marca de columna de completadas), recursos (`Recurso`, con categoría, dueño `persona_id`, cargo, teléfono, usuario de GitHub y `detalles` de su categoría) y asignaciones (`Asignacion`), hitos (`Hito`), usuarios de gestión (`Usuario`), historial (`HistorialTarea`), comentarios (`Comentario`), etiquetas (`Etiqueta`) y la documentación (`SubseccionDocumentacion`, `NotaDocumentacion`, `DiagramaDocumentacion` y `VersionDocumentacion`). |
| `store.py` | Persistencia en SQLite, con migraciones por `PRAGMA user_version` (versión 48): proyectos, tareas, dependencias (con `CicloDependenciaError` si se crearía un ciclo), columnas, recursos (`listar_recursos_de_persona`, `fijar_recursos_de_persona`), comentarios, etiquetas (con `EtiquetaDuplicadaError`), archivo de tareas (`archivar_tarea`, `desarchivar_tarea`, `archivar_completadas`), el orden de las tareas (`reordenar_tareas`), el vínculo con el issue de GitHub sin tocar el resto de la fila (`vincular_issue_github`), el historial de cambios de cada tarea (`historial_tarea`) el registro de issues eliminados a propósito (`github_descartado`) y la documentación (subsecciones, notas con jerarquía y estado, diagramas y sus versiones anteriores, hasta 50 por elemento). |
| `ganttcalc.py` | Cálculo de fechas del Gantt: duración, fin planificado, estado de vencimiento y marcas de la regla de fechas (`marcas_regla` y los dos niveles de `niveles_regla`, compartidos con Uso) y la cobertura de seis meses alrededor de hoy. |
| `filtros.py` | Filtros de tareas reutilizados entre vistas (p. ej. "Mostrar completadas"). |
| `settings.py` | Lectura/escritura de `~/.config/gnomilestone/settings.json` (idioma, tema, días de alerta de vencimiento). |
| `theme.py` | Aplicación del tema Sistema/Claro/Oscuro. |
| `resource_usage.py` | Cálculo de ocupación de recursos en el tiempo (vista Uso): suma el `porcentaje_dedicacion` por persona y día, sin contar dos veces a quien ya está asignado en un ancestro; además agrupa por nombre entre proyectos (Uso global) y resume la sobrecarga del equipo. |
| `github.py` | Cliente de la API REST y GraphQL de GitHub (`GitHubClient`): issues, comentarios, etiquetas y Project v2 (incluido el reemplazo de las opciones del Status); errores propios (`GitHubError`, `GitHubAuthError`, `GitHubNotFoundError`), y el perfil público de un usuario. Reintenta una vez las lecturas ante un fallo de red. |
| `sync.py` | `GitHubSyncManager`: sincronización bidireccional de un proyecto con su repositorio/Project vinculado (`pull_proyecto`, `push_tarea`), de sus comentarios y etiquetas, el borrado remoto de tareas y comentarios, y el envío de las columnas al Status (`push_columnas`). Un cerrojo evita que se solapen sincronizaciones y envíos. |
| `prioridad.py` | Niveles de prioridad (0 ninguna a 3 alta), su correspondencia con las opciones del campo «Priority» de un Project v2 (`nivel_desde_opcion`, `opcion_para_nivel`) y los nombres de GitHub que se muestran (Low, Medium, High, Urgent). |
| `proveedores.py` | Proveedores de sincronización como datos (hoy GitHub): nombre, icono, flujo de estados y etiquetas por defecto; una sola conexión por proyecto. |
| `etiquetas.py` | Utilidades de color de las etiquetas: color automático estable por nombre, color de texto legible y marcado Pango de un «chip». |
| `completado.py` | Regla de la columna de completadas: entrar en ella lleva la tarea al 100 % (recordando el anterior) y salir lo deshace; también pone o borra la fecha de fin real según el porcentaje (`fecha_fin_real_para`) y busca las dependencias sin terminar de una tarea (`dependencias_sin_terminar`). |
| `ordenacion.py` | Reordenación de tareas por arrastre sin interfaz: `mover_tarea` coloca una tarea antes o después de otra en la secuencia de ids. |
| `markdown_pango.py` | Conversor ligero de Markdown a marcado Pango para la vista previa de descripciones y comentarios; el código en línea usa la fuente monoespaciada del sistema (`familia_monoespaciada`). |
| `codigo.py` | Bloques de código de las notas: troceo del Markdown en texto, líneas horizontales y bloques ``` (con lenguaje y leyenda), recorte para las tarjetas y coloreado de sintaxis con Pygments (con caché de lexers; sin Pygments no se colorea). |
| `diagrama.py` | Modelo de los diagramas del editor propio (`Nodo`, `Arista`, `Diagrama`): serialización a JSON, conexión sin bucles ni duplicados y geometría (bordes de los elementos, detección de elementos y flechas bajo un punto). |
| `diagrama_layout.py` | Colocación automática por capas de un diagrama (sentidos TD/BT/LR/RL, ciclos, orden por baricentro); la usa el intérprete de Mermaid. |
| `documentacion.py` | Datos derivados de las tareas para Blueprint (historial, hitos y eventos del Roadmap), búsqueda en notas y diagramas, trozos de una nota por títulos (índice de la vista completa) y utilidades de la jerarquía de páginas. |
| `enlaces.py` | Enlaces internos de las notas (`[[Título]]`, `#27`): resolución a notas, diagramas y tareas, conversión a enlaces `gnomilestone://` y enlaces entrantes. |
| `mermaid.py` | Intérprete de diagramas de flujo de Mermaid (`graph`/`flowchart`) a `Diagrama`; los demás tipos lanzan `MermaidNoSoportado`. |
| `plantillas.py` | Plantillas con las que empezar una nota según la sección (en blanco, decisión técnica ADR, especificación y componente). |
| `report_metrics.py` | Métricas de Informes independientes de GTK: desviaciones de planificación, ruta crítica, reparto por persona, estado de GitHub y resumen multiproyecto. |
| `versiones.py` | Comparación de versiones de notas y diagramas: diferencias por líneas, resumen de cambios de un diagrama y formato de fecha. |
| `contexto_github.py` | Rellena las notas de «Contexto del proyecto» con los ficheros del repositorio de GitHub (README, código de conducta, contribución, licencia y seguridad); sin GTK, el cliente se pasa como parámetro. |
| `historial.py` | Texto legible de los eventos del historial de una tarea. |
| `hitos.py` | Avance y estado de un Hito a partir de las tareas que contribuyen a él (lógica pura). |
| `html_markdown.py` | Convierte el HTML de los README (cabeceras centradas, badges, imágenes) a Markdown y las rutas relativas del repositorio a direcciones absolutas. |
| `imagenes_remotas.py` | Descarga de imágenes remotas (badges, logotipos, avatar de GitHub) con caché en disco: solo HTTPS, con tope de tamaño y de tiempo; usa la copia caducada si la red falla. |
| `markdown_imagenes.py` | Separa de un texto Markdown los párrafos formados solo por imágenes (la fila de badges de un README) para dibujarlos como imágenes. |
| `plegado.py` | Plegado de tareas padre en la vista Lista: filas ocultas y número de descendientes (lógica pura). |
| `recurso_campos.py` | Campos propios de cada categoría de recurso (Equipos, Medios y Lugares), el formulario de cada tipología y el resumen que muestra la tarjeta; se guardan en `Recurso.detalles`. |
| `tipos.py` | Tipo de una tarea (`trabajo`, `error`, `funcionalidad`) y su correspondencia con los tipos de issue de GitHub (Task, Bug, Feature), que son los nombres que se muestran. |
| `estado_issue.py` | Estados de issue de GitHub (Backlog, Todo, In progress, In review, Done, Not planned y Duplicate) con su categoría y descripción: el flujo que se puede aplicar a las columnas (`FLUJO_GITHUB`), la columna que corresponde a cada estado (`columna_para`) y el estado que se envía según la columna y el progreso de la tarea (`elegir_estado`). Sin GTK. |
| `usuarios.py` | Usuario de gestión activo: quien maneja la aplicación y firma los cambios del historial (global, en los ajustes). |
| `i18n/__init__.py` | Carga del catálogo `gettext` según el idioma elegido en Preferencias. |

## Interfaz (`ui/`)

| Módulo | Qué hace |
| --- | --- |
| `window.py` | Ventana principal: menú de cabecera, panel lateral de proyectos (colapsable) y conmutación entre el estado vacío y el detalle de un proyecto. |
| `project_list_view.py` | Panel lateral con la lista de proyectos; el campo «Nombre» la filtra al escribir y, con Intro, abre el proyecto de ese nombre o lo crea (`coincide_proyecto`, `buscar_por_nombre`). |
| `project_dialog.py` | Edición de los metadatos generales de un proyecto. |
| `project_detail_view.py` | Detalle de un proyecto: rail de vistas (Lista/Tablero/Gantt/Recursos/Uso/Informes/Documentación) al estilo Planner y barra con el menú de archivo y el botón de etiquetas; centraliza alta/edición/borrado/archivo de tareas y la propagación de jerarquía/dependencias al arrastrar en el Gantt. |
| `table_view.py` | Vista Lista: listado plano con indentación de jerarquía, búsqueda por texto y filtro por columna del tablero; las mismas columnas que el árbol (incluida «Issue»), con menú de columnas visibles y la selección conservada al refrescar. |
| `kanban_view.py` | Vista Tablero: una columna por `estado_tablero`, con tarjetas arrastrables (prioridad, etiquetas, avatares, relación padre-hijo, archivar y eliminar); al arrastrar, la tarjeta es el icono y una línea marca el destino; ordena por arrastre y aplica la regla de la columna de completadas al soltar, con aviso si hay dependencias sin terminar. Define los colores de columna (`colores_de_estados`). |
| `board_settings_dialog.py` | Alta/renombrado/orden/borrado de las columnas del tablero, con migración de tareas, marca de columna de completadas y envío de los cambios al Status de GitHub al cerrar. |
| `elegir_original.py` | Ventana «Duplicado de…»: al llevar una tarea a una columna de «Duplicate», pide el issue original que exige GitHub (`candidatas_a_original`, `pedir_original`). |
| `task_tree_view.py` | Árbol de tareas compartido por Lista y Gantt (fábricas de celda de columna con su color, prioridad, etiquetas e issue con enlace, y la definición de las columnas, `COLUMNAS_INFO`; menú contextual con archivar); también soporta un proyecto como nodo raíz en la vista global. |
| `gantt_view.py` | Vista Gantt de un proyecto: árbol de tareas sincronizado en scroll con el lienzo. |
| `columnas_menu.py` | Menú «Columnas visibles» (botón `⋯`) que comparten la Lista y el Gantt, con la elección guardada en los ajustes. |
| `envoltura.py` | Contenedor que coloca sus hijos en línea y salta de renglón al llegar al borde (lo usan los chips de etiquetas del diálogo de tarea, en vez de un `Gtk.FlowBox`, que los separaba en columnas iguales). |
| `aviso_dependencias.py` | Aviso «Hay dependencias sin terminar» al completar una tarea; lo usan el diálogo de tarea y el Tablero. |
| `gantt_drawing_area.py` | Lienzo del Gantt: dibujo de barras (con etiqueta fuera si son pequeñas), hitos, dependencias, regla de fechas, interacción de arrastre/zoom y tooltip de barras. |
| `limite_dibujo.py` | Dibujo de la fecha límite (línea de holgura y bandera) con las reglas de color de vencimiento y su tooltip; lo comparten el Gantt y Uso. |
| `regla_dibujo.py` | Dibujo común de la regla de fechas de dos niveles (etiquetas pegajosas, bandas de meses alternos y pastilla «Hoy»); lo comparten el Gantt y Uso. |
| `arrastre_desplazamiento.py` | Arrastrar el fondo (o la regla) con el ratón para desplazar el calendario; lo comparten el Gantt y Uso. |
| `global_gantt_view.py` | Gantt que superpone varios proyectos elegidos con checks, para ver solapes entre ellos. |
| `global_usage_view.py` | Uso global: suma la ocupación de cada persona (agrupada por nombre) en los proyectos elegidos con checks. |
| `task_dialog.py` | Ventana de alta/edición de una tarea con pestañas (General, Fechas y progreso, Asignaciones, Dependencias, Comentarios e Historial): descripción con el editor Markdown (`markdown_editor.py`) y su vista previa, sugerencias de asignación y etiquetas, selector de fecha con atajos, aviso de cambios sin guardar, guardar y crear otra, archivar y eliminar. |
| `markdown_edicion.py` | Acciones de la barra de formato Markdown sobre un `Gtk.TextBuffer` (envolver la selección, prefijar líneas como interruptor, continuar listas al pulsar Enter), sin interfaz y con tests. |
| `labels_dialog.py` | Gestión de las etiquetas del proyecto: alta, renombrado, color (selector de GTK en un popover) y borrado, propagados a GitHub. |
| `mapeo_columnas_dialog.py` | Ventana que pregunta a qué columna del tablero de GitHub migrar las tareas de cada columna local que GitHub no reconoce, antes de que el pull sustituya el tablero local por el remoto. |
| `archived_dialog.py` | Lista de tareas archivadas de un proyecto, con búsqueda y desarchivado por tarea o todas. |
| `prioridad_icono.py` | Icono de prioridad (alta, media, baja) con su color; lo usan Tablero, Lista, Gantt y el selector del diálogo. |
| `vencimiento.py` | Color del nombre de una tarea según su estado de vencimiento. |
| `resource_dialog.py` | Vista de Recursos: tarjetas de visita de las personas (con tablas de Equipos, Medios y Lugares, plegables), tablas por categoría, formularios propios de cada tipología, avatar y «Traer datos de GitHub». |
| `resource_usage_view.py` | Vista de Uso de recursos: ocupación por persona con cabecera plegable, escala de carga verde/azul/rojo, buscador, resumen de sobrecarga y la fecha límite de cada tarea. |
| `avatar_widget.py` | Avatar circular de un recurso: imagen local (escalada una sola vez y guardada en caché) o iniciales sobre su color. |
| `report_view.py` | Vista Informes: panel con progreso global, tareas por estado, ritmo de avance (burndown/burnup), avance por bloques, riesgo temporal, reparto por persona, ruta crítica y ritmo de trabajo (mapa de calor de la actividad diaria), dibujado con Cairo (sin dependencias externas de gráficos). |
| `code_block.py` | Bloque de código con cabecera (lenguaje, leyenda, copiar y plegar), numeración de líneas y coloreado de sintaxis con la fuente monoespaciada del sistema; también en versión compacta para las tarjetas. |
| `diagram_canvas.py` | Dibujo de diagramas (nodos, flechas con estilo y etiquetas), miniatura de las tarjetas, lienzo editable (mover, conectar, doble clic para editar, zoom bajo el puntero) e icono de forma de los botones. |
| `diagram_window.py` | Ventana de edición de un diagrama: barra de herramientas (Seleccionar/Conectar, elementos y zoom), Guardar/Cancelar, Eliminar y Versiones. |
| `dialogos.py` | Utilidades de diálogo: ventana modal para pedir un texto, botón con icono y texto, y dato corto con icono (fecha, versión). |
| `documentation_view.py` | Vista Documentación: árbol de navegación plegable con búsqueda, subsecciones de notas (tarjetas, plantillas, jerarquía de subpáginas, enlaces) y de diagramas, y las subsecciones de Blueprint. |
| `history_view.py` | Historial de Blueprint: línea de tiempo vertical con una tarjeta por día y las tareas completadas ese día, con zoom y ajuste a la vista. |
| `markdown_editor.py` | Editor Markdown con barra de formato y alternancia Editar/Vista previa; lo usan la descripción de tarea y las notas de documentación. |
| `markdown_view.py` | Muestra Markdown formateado: el texto como etiquetas Pango, cada bloque de código como `BloqueCodigo`, los ```` ```mermaid ```` como diagrama y las líneas horizontales como separador. |
| `mermaid_view.py` | Bloque Mermaid dibujado como diagrama, con botones para ver y copiar su código (miniatura en las tarjetas). |
| `milestones_view.py` | Hitos de Blueprint: tarjetas con fecha, estado y avance, que al pulsarlas muestran las tareas de las que depende el hito. |
| `note_preview_window.py` | Vista completa de lectura de una nota: índice lateral de ancho ajustable, ruta de páginas padre, subpáginas, enlaces entrantes y versiones. |
| `note_window.py` | Ventana de edición de una nota: título, estado, página padre y editor Markdown, con Guardar/Cancelar, Eliminar y Versiones. |
| `recortado.py` | Contenedor de altura fija que recorta lo que no cabe, para que las tarjetas de nota midan lo mismo. |
| `roadmap_view.py` | Roadmap de Blueprint: línea de tiempo en espina de pescado con el proyecto a la izquierda y los hitos y las tareas de primer nivel con fecha. |
| `versiones_window.py` | Versiones anteriores de una nota o un diagrama: lista, contenido o cambios respecto al actual y restauración al editor. |
| `zoom.py` | Zoom continuo (botones, Ctrl+rueda bajo el puntero y ajuste a la vista) y centrado del scroll para las líneas de tiempo. |
| `asignar_hito.py` | Asignar tareas a un Hito (menú contextual, diálogo de tarea y vista Hitos). |
| `auditoria_view.py` | Pestaña Auditoría: qué usuario de gestión hizo cada cambio y el registro cronológico. |
| `capsula_progreso.py` | Cápsula de progreso: barra redondeada rellena según el avance, con el texto que cambia de color donde cruza el relleno. |
| `fila_imagenes.py` | Fila de imágenes remotas de una nota (badges, logotipo), cargadas en segundo plano. |
| `hito_dialog.py` | Diálogo de un Hito (título, fecha objetivo, descripción y estado) y selección de las tareas que contribuyen a él. |
| `hoja.py` | Aspecto de «suite ofimática» de las notas: página tipo A4 centrada, con sombra, sobre un escritorio gris. |
| `selector_icono.py` | Selector de icono simbólico: un botón con una cuadrícula de iconos del tema. |
| `tipo_icono.py` | Icono del tipo de una tarea, con forma y color propios. |
| `sync_window.py` | Ventana «Sincronización»: una página por proveedor con el vínculo del proyecto (repositorio y/o Project v2 de GitHub) y sus plantillas (flujo de estados y etiquetas por defecto). |
| `preferences.py` | Diálogo de Preferencias: selector de idioma y de tema. |
| `about.py` | Diálogo "Acerca de" (`Gtk.AboutDialog`), con licencia predefinida GPL-3.0 y crédito a la API de GitHub. |

## Datos

La base de datos SQLite está en `~/.local/share/gnomilestone/gnomilestone.db`. Tablas:
`proyecto`, `estado_tablero`, `tarea`, `dependencia`, `recurso`, `asignacion`,
`comentario`, `etiqueta`, `tarea_etiqueta`, `historial_tarea`, `hito`, `usuario`, `github_descartado` y, para la documentación,
`subseccion_documentacion`, `nota_documentacion`, `diagrama_documentacion` y `version_documentacion`. El
esquema se migra al abrir la base de datos según `PRAGMA user_version` (versión actual: 48).

## Empaquetado y herramientas

- `debian/`: `control`, `rules`, `copyright`, `postinst`, `gnomilestone-launcher`, icono y páginas de manual (es/en).
- `src/gnomilestone/assets/icons/hicolor/scalable/actions/`: iconos simbólicos propios (etiqueta, archivo y prioridad alta/media/baja), con la estructura de un tema para que GTK los recolore.
- `build-deb.sh`: construye el `.deb` y lo valida con `lintian`.
- `i18n-extract.sh` / `i18n-compile.sh`: extracción y compilación de catálogos `gettext` (`po/`).
- `tests/`: un módulo de pytest por área (`test_models.py`, `test_store.py`, `test_ganttcalc.py`, `test_filtros.py`, `test_github.py`, `test_sync.py`, `test_resource_usage.py`, `test_settings.py`, `test_theme.py`, `test_i18n.py`, `test_table_view.py`, `test_task_tree_view.py`, `test_completado.py`, `test_etiquetas.py`, `test_markdown_edicion.py`, `test_markdown_pango.py`, `test_ordenacion.py`, `test_project_list_filter.py`, `test_prioridad.py`, `test_codigo.py`, `test_diagrama.py`, `test_documentacion.py`, `test_enlaces.py`, `test_mermaid.py`, `test_plantillas.py`, `test_report_metrics.py`, `test_versiones.py`, `test_capsula_progreso.py`, `test_contexto_github.py`, `test_hitos.py`, `test_html_markdown.py`, `test_imagenes_markdown.py`, `test_plantillas_categorias.py`, `test_plantillas_vision_general.py`, `test_plegado.py`, `test_report_view_desviacion.py`, `test_tipos.py`, `test_estado_issue.py`, `test_etiquetas_descripcion.py`, `test_migracion_columnas.py`). Las pruebas de interfaz son `tests/test_gui.py`, que lanza en un proceso aislado `tests/gui/` (`conftest.py`: andamiaje; `fakes.py`: dobles; `test_flows.py`: flujos sobre la ventana real).

Ver también: [Instalación y configuración](es-01-4-instalacion-configuracion) para ejecutar pruebas y
empaquetar, y [Interfaz de usuario](es-01-2-interfaz-usuario) para el comportamiento de cada vista.
