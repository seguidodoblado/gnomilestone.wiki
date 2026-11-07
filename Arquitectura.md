# Arquitectura

Paquete `gnomilestone` en `src/gnomilestone/`, con la interfaz en `ui/`.

## Núcleo

| Módulo | Qué hace |
| --- | --- |
| `app.py` | Punto de entrada (`gnomilestone.app:main`) y arranque de `Gtk.Application`. |
| `models.py` | Modelos de datos: proyectos, tareas, subtareas, dependencias, columnas de tablero (`EstadoTablero`) y recursos/asignaciones (`Recurso`, `Asignacion`). |
| `store.py` | Persistencia en SQLite: alta/baja/consulta de proyectos, tareas, dependencias (con `CicloDependenciaError` si se crearía un ciclo), columnas y recursos. |
| `ganttcalc.py` | Cálculo de fechas del Gantt: duración, fin planificado, estado de vencimiento. |
| `filtros.py` | Filtros de tareas reutilizados entre vistas (p. ej. "Mostrar completadas"). |
| `settings.py` | Lectura/escritura de `~/.config/gnomilestone/settings.json` (idioma, tema, días de alerta de vencimiento). |
| `theme.py` | Aplicación del tema Sistema/Claro/Oscuro. |
| `resource_usage.py` | Cálculo de ocupación de recursos en el tiempo (vista Uso): suma el `porcentaje_dedicacion` por persona y día, sin contar dos veces a quien ya está asignado en un ancestro. |
| `github.py` | Cliente de la API REST y GraphQL de GitHub (`GitHubClient`); errores propios (`GitHubError`, `GitHubAuthError`). |
| `sync.py` | `GitHubSyncManager`: sincronización bidireccional de un proyecto con su repositorio/Project vinculado (`pull_proyecto`, `push_tarea`). |
| `i18n/__init__.py` | Carga del catálogo `gettext` según el idioma elegido en Preferencias. |

## Interfaz (`ui/`)

| Módulo | Qué hace |
| --- | --- |
| `window.py` | Ventana principal: menú de cabecera, panel lateral de proyectos (colapsable) y conmutación entre el estado vacío y el detalle de un proyecto. |
| `project_list_view.py` | Panel lateral con la lista de proyectos. |
| `project_dialog.py` | Edición de los metadatos generales de un proyecto. |
| `project_detail_view.py` | Detalle de un proyecto: rail de vistas (Lista/Tablero/Gantt/Recursos/Uso/Informes) al estilo Planner; centraliza alta/edición/borrado de tareas y la propagación de jerarquía/dependencias al arrastrar en el Gantt. |
| `table_view.py` | Vista Lista: listado plano con indentación de jerarquía, búsqueda por texto y filtro por columna del tablero. |
| `kanban_view.py` | Vista Tablero: una columna por `estado_tablero`, con tarjetas arrastrables. |
| `board_settings_dialog.py` | Alta/renombrado/orden/borrado de las columnas del tablero, con migración de tareas. |
| `task_tree_view.py` | Árbol de tareas compartido por Lista y Gantt; también soporta un proyecto como nodo raíz en la vista global. |
| `gantt_view.py` | Vista Gantt de un proyecto: árbol de tareas sincronizado en scroll con el lienzo. |
| `gantt_drawing_area.py` | Lienzo del Gantt: dibujo de barras, hitos, dependencias, regla de fechas, interacción de arrastre/zoom. |
| `global_gantt_view.py` | Gantt que superpone varios proyectos elegidos con checks, para ver solapes entre ellos. |
| `task_dialog.py` | Alta/edición de una tarea: jerarquía, estado, fechas, progreso, hitos y dependencias. |
| `vencimiento.py` | Color del nombre de una tarea según su estado de vencimiento. |
| `resource_dialog.py` | Vista de Recursos: tarjetas de personas agrupadas, alta/edición, carga por persona. |
| `resource_usage_view.py` | Vista de Uso de recursos: ocupación en el tiempo, con sobrecarga marcada en rojo. |
| `avatar_widget.py` | Avatar circular de un recurso: imagen local o iniciales sobre su color. |
| `report_view.py` | Vista Informes: panel con progreso global, tareas por estado, avance por bloques y alertas de fechas, dibujado con Cairo (sin dependencias externas de gráficos). |
| `github_link_dialog.py` | Diálogo para vincular un proyecto local con un repositorio y/o Project v2 de GitHub. |
| `preferences.py` | Diálogo de Preferencias: selector de idioma y de tema. |
| `about.py` | Diálogo "Acerca de" (`Gtk.AboutDialog`), con licencia predefinida GPL-3.0 y crédito a la API de GitHub. |

## Empaquetado y herramientas

- `debian/`: `control`, `rules`, `copyright`, `postinst`, `gnomilestone-launcher`, icono y páginas de manual (es/en).
- `build-deb.sh`: construye el `.deb` y lo valida con `lintian`.
- `i18n-extract.sh` / `i18n-compile.sh`: extracción y compilación de catálogos `gettext` (`po/`).
- `tests/`: un módulo de pytest por área (`test_models.py`, `test_store.py`, `test_ganttcalc.py`, `test_filtros.py`, `test_github.py`, `test_sync.py`, `test_resource_usage.py`, `test_settings.py`, `test_theme.py`, `test_i18n.py`, `test_table_view.py`, `test_task_tree_view.py`).

Ver también: [[Desarrollo]] para cómo ejecutar pruebas y empaquetar, y [[Funcionalidades]]
para el detalle de comportamiento de cada vista.
