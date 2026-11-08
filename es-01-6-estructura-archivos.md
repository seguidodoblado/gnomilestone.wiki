# Estructura de archivos

Paquete `gnomilestone` en `src/gnomilestone/`, con la interfaz en `ui/`.

## Núcleo

| Módulo | Qué hace |
| --- | --- |
| `app.py` | Punto de entrada (`gnomilestone.app:main`) y arranque de `Gtk.Application`; añade `assets/icons` a la ruta de búsqueda de iconos y registra `kill -USR1 <pid>` para volcar la pila de Python de todos los hilos (diagnóstico de cuelgues). |
| `models.py` | Modelos de datos: proyectos, tareas, subtareas (con prioridad, archivo y porcentaje previo), dependencias, columnas de tablero (`EstadoTablero`, con la marca de columna de completadas), recursos/asignaciones (`Recurso`, `Asignacion`), comentarios (`Comentario`) y etiquetas (`Etiqueta`). |
| `store.py` | Persistencia en SQLite, con migraciones por `PRAGMA user_version` (versión 17): proyectos, tareas, dependencias (con `CicloDependenciaError` si se crearía un ciclo), columnas, recursos, comentarios, etiquetas (con `EtiquetaDuplicadaError`), archivo de tareas (`archivar_tarea`, `desarchivar_tarea`, `archivar_completadas`) y el registro de issues eliminados a propósito (`github_descartado`). |
| `ganttcalc.py` | Cálculo de fechas del Gantt: duración, fin planificado, estado de vencimiento y marcas de la regla de fechas (`marcas_regla`, compartida con Uso). |
| `filtros.py` | Filtros de tareas reutilizados entre vistas (p. ej. "Mostrar completadas"). |
| `settings.py` | Lectura/escritura de `~/.config/gnomilestone/settings.json` (idioma, tema, días de alerta de vencimiento). |
| `theme.py` | Aplicación del tema Sistema/Claro/Oscuro. |
| `resource_usage.py` | Cálculo de ocupación de recursos en el tiempo (vista Uso): suma el `porcentaje_dedicacion` por persona y día, sin contar dos veces a quien ya está asignado en un ancestro. |
| `github.py` | Cliente de la API REST y GraphQL de GitHub (`GitHubClient`): issues, comentarios, etiquetas y Project v2 (incluido el reemplazo de las opciones del Status); errores propios (`GitHubError`, `GitHubAuthError`, `GitHubNotFoundError`). Reintenta una vez las lecturas ante un fallo de red. |
| `sync.py` | `GitHubSyncManager`: sincronización bidireccional de un proyecto con su repositorio/Project vinculado (`pull_proyecto`, `push_tarea`), de sus comentarios y etiquetas, el borrado remoto de tareas y comentarios, y el envío de las columnas al Status (`push_columnas`). Un cerrojo evita que se solapen sincronizaciones y envíos. |
| `prioridad.py` | Niveles de prioridad (0 ninguna a 3 alta) y su correspondencia con las opciones del campo «Priority» de un Project v2 (`nivel_desde_opcion`, `opcion_para_nivel`). |
| `etiquetas.py` | Utilidades de color de las etiquetas: color automático estable por nombre, color de texto legible y marcado Pango de un «chip». |
| `completado.py` | Regla de la columna de completadas: entrar en ella lleva la tarea al 100 % (recordando el anterior) y salir lo deshace. |
| `markdown_pango.py` | Conversor ligero de Markdown a marcado Pango para la vista previa de descripciones y comentarios. |
| `i18n/__init__.py` | Carga del catálogo `gettext` según el idioma elegido en Preferencias. |

## Interfaz (`ui/`)

| Módulo | Qué hace |
| --- | --- |
| `window.py` | Ventana principal: menú de cabecera, panel lateral de proyectos (colapsable) y conmutación entre el estado vacío y el detalle de un proyecto. |
| `project_list_view.py` | Panel lateral con la lista de proyectos. |
| `project_dialog.py` | Edición de los metadatos generales de un proyecto. |
| `project_detail_view.py` | Detalle de un proyecto: rail de vistas (Lista/Tablero/Gantt/Recursos/Uso/Informes) al estilo Planner y barra con el menú de archivo y el botón de etiquetas; centraliza alta/edición/borrado/archivo de tareas y la propagación de jerarquía/dependencias al arrastrar en el Gantt. |
| `table_view.py` | Vista Lista: listado plano con indentación de jerarquía, búsqueda por texto y filtro por columna del tablero; columnas de prioridad y etiquetas. |
| `kanban_view.py` | Vista Tablero: una columna por `estado_tablero`, con tarjetas arrastrables (prioridad, etiquetas, avatares, archivar y eliminar); aplica la regla de la columna de completadas al soltar. |
| `board_settings_dialog.py` | Alta/renombrado/orden/borrado de las columnas del tablero, con migración de tareas, marca de columna de completadas y envío de los cambios al Status de GitHub al cerrar. |
| `task_tree_view.py` | Árbol de tareas compartido por Lista y Gantt (fábricas de celda de prioridad y etiquetas, menú contextual con archivar); también soporta un proyecto como nodo raíz en la vista global. |
| `gantt_view.py` | Vista Gantt de un proyecto: árbol de tareas sincronizado en scroll con el lienzo. |
| `gantt_drawing_area.py` | Lienzo del Gantt: dibujo de barras, hitos, dependencias, regla de fechas, interacción de arrastre/zoom. |
| `limite_dibujo.py` | Dibujo de la fecha límite (línea de holgura y bandera) con las reglas de color de vencimiento y su tooltip; lo comparten el Gantt y Uso. |
| `global_gantt_view.py` | Gantt que superpone varios proyectos elegidos con checks, para ver solapes entre ellos. |
| `task_dialog.py` | Ventana de alta/edición de una tarea con pestañas (General, Fechas y progreso, Asignaciones, Dependencias, Comentarios): descripción con vista previa Markdown, sugerencias de asignación y etiquetas, selector de fecha con atajos, aviso de cambios sin guardar, guardar y crear otra, archivar y eliminar. |
| `markdown_edicion.py` | Acciones de la barra de formato Markdown sobre un `Gtk.TextBuffer` (envolver la selección, prefijar líneas), sin interfaz y con tests. |
| `labels_dialog.py` | Gestión de las etiquetas del proyecto: alta, renombrado, color (selector de GTK en un popover) y borrado, propagados a GitHub. |
| `archived_dialog.py` | Lista de tareas archivadas de un proyecto, con búsqueda y desarchivado por tarea o todas. |
| `prioridad_icono.py` | Icono de prioridad (alta, media, baja) con su color; lo usan Tablero, Lista, Gantt y el selector del diálogo. |
| `vencimiento.py` | Color del nombre de una tarea según su estado de vencimiento. |
| `resource_dialog.py` | Vista de Recursos: tarjetas de personas agrupadas, alta/edición, carga por persona. |
| `resource_usage_view.py` | Vista de Uso de recursos: ocupación en el tiempo, con sobrecarga marcada en rojo y la fecha límite de cada tarea. |
| `avatar_widget.py` | Avatar circular de un recurso: imagen local o iniciales sobre su color. |
| `report_view.py` | Vista Informes: panel con progreso global, tareas por estado, avance por bloques y alertas de fechas, dibujado con Cairo (sin dependencias externas de gráficos). |
| `github_link_dialog.py` | Diálogo para vincular un proyecto local con un repositorio y/o Project v2 de GitHub. |
| `preferences.py` | Diálogo de Preferencias: selector de idioma y de tema. |
| `about.py` | Diálogo "Acerca de" (`Gtk.AboutDialog`), con licencia predefinida GPL-3.0 y crédito a la API de GitHub. |

## Datos

La base de datos SQLite está en `~/.local/share/gnomilestone/gnomilestone.db`. Tablas:
`proyecto`, `estado_tablero`, `tarea`, `dependencia`, `recurso`, `asignacion`,
`comentario`, `etiqueta`, `tarea_etiqueta` y `github_descartado`. El esquema se migra al
abrir la base de datos según `PRAGMA user_version` (versión actual: 17).

## Empaquetado y herramientas

- `debian/`: `control`, `rules`, `copyright`, `postinst`, `gnomilestone-launcher`, icono y páginas de manual (es/en).
- `src/gnomilestone/assets/icons/hicolor/scalable/actions/`: iconos simbólicos propios (etiqueta, archivo y prioridad alta/media/baja), con la estructura de un tema para que GTK los recolore.
- `build-deb.sh`: construye el `.deb` y lo valida con `lintian`.
- `i18n-extract.sh` / `i18n-compile.sh`: extracción y compilación de catálogos `gettext` (`po/`).
- `tests/`: un módulo de pytest por área (`test_models.py`, `test_store.py`, `test_ganttcalc.py`, `test_filtros.py`, `test_github.py`, `test_sync.py`, `test_resource_usage.py`, `test_settings.py`, `test_theme.py`, `test_i18n.py`, `test_table_view.py`, `test_task_tree_view.py`, `test_completado.py`, `test_etiquetas.py`, `test_markdown_edicion.py`, `test_markdown_pango.py`, `test_prioridad.py`).

Ver también: [Instalación y configuración](es-01-4-instalacion-configuracion) para ejecutar pruebas y
empaquetar, y [Interfaz de usuario](es-01-2-interfaz-usuario) para el comportamiento de cada vista.
