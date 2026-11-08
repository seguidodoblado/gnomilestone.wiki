# File structure

Package `gnomilestone` in `src/gnomilestone/`, with the interface in `ui/`.

## Core

| Module | What it does |
| --- | --- |
| `app.py` | Entry point (`gnomilestone.app:main`) and `Gtk.Application` startup; adds `assets/icons` to the icon search path and registers `kill -USR1 <pid>` to dump the Python stack of all threads (hang diagnostics). |
| `models.py` | Data models: projects, tasks, subtasks (with priority, archive and previous percentage), dependencies, board columns (`EstadoTablero`, with the completed-column flag), resources/assignments (`Recurso`, `Asignacion`), comments (`Comentario`) and labels (`Etiqueta`). |
| `store.py` | SQLite persistence, with migrations through `PRAGMA user_version` (version 17): projects, tasks, dependencies (with `CicloDependenciaError` if a cycle would be created), columns, resources, comments, labels (with `EtiquetaDuplicadaError`), task archive (`archivar_tarea`, `desarchivar_tarea`, `archivar_completadas`) and the record of issues deleted on purpose (`github_descartado`). |
| `ganttcalc.py` | Gantt date calculations: duration, planned end, due state and the date ruler marks (`marcas_regla`, shared with Usage). |
| `filtros.py` | Task filters reused across views (e.g. “Show completed”). |
| `settings.py` | Reading/writing `~/.config/gnomilestone/settings.json` (language, theme, due-warning days). |
| `theme.py` | Applying the System/Light/Dark theme. |
| `resource_usage.py` | Resource occupancy over time (Usage view): adds up `porcentaje_dedicacion` per person and day, without counting twice someone already assigned on an ancestor. |
| `github.py` | GitHub REST and GraphQL API client (`GitHubClient`): issues, comments, labels and Project v2 (including replacing the Status options); own errors (`GitHubError`, `GitHubAuthError`, `GitHubNotFoundError`). It retries reads once after a network failure. |
| `sync.py` | `GitHubSyncManager`: two-way synchronization of a project with its linked repository/Project (`pull_proyecto`, `push_tarea`), of its comments and labels, remote deletion of tasks and comments, and sending the columns to the Status (`push_columnas`). A lock prevents synchronizations and pushes from overlapping. |
| `prioridad.py` | Priority levels (0 none to 3 high) and their mapping to the options of a Project v2 “Priority” field (`nivel_desde_opcion`, `opcion_para_nivel`). |
| `etiquetas.py` | Label color utilities: stable automatic color by name, readable text color and the Pango markup of a “chip”. |
| `completado.py` | The completed-column rule: entering it takes the task to 100 % (remembering the previous value) and leaving it undoes that. |
| `markdown_pango.py` | Lightweight Markdown-to-Pango converter for the preview of descriptions and comments. |
| `i18n/__init__.py` | Loading of the `gettext` catalog according to the language chosen in Preferences. |

## Interface (`ui/`)

| Module | What it does |
| --- | --- |
| `window.py` | Main window: header menu, collapsible project side panel and switching between the empty state and a project's detail. |
| `project_list_view.py` | Side panel with the project list. |
| `project_dialog.py` | Editing a project's general metadata. |
| `project_detail_view.py` | A project's detail: view rail (List/Board/Gantt/Resources/Usage/Reports) in Planner style and a bar with the archive menu and the labels button; centralizes creating/editing/deleting/archiving tasks and the propagation of hierarchy/dependencies when dragging in the Gantt. |
| `table_view.py` | List view: flat listing with hierarchy indentation, text search and board-column filter; priority and label columns. |
| `kanban_view.py` | Board view: one column per `estado_tablero`, with draggable cards (priority, labels, avatars, archive and delete); applies the completed-column rule on drop. |
| `board_settings_dialog.py` | Create/rename/order/delete the board columns, with task migration, the completed-column flag and sending the changes to GitHub's Status on close. |
| `task_tree_view.py` | Task tree shared by List and Gantt (priority and label cell factories, context menu with archive); it also supports a project as the root node in the global view. |
| `gantt_view.py` | A project's Gantt view: task tree synchronized in scroll with the canvas. |
| `gantt_drawing_area.py` | Gantt canvas: drawing of bars, milestones, dependencies, date ruler, drag/zoom interaction. |
| `limite_dibujo.py` | Drawing of the deadline (slack line and flag) with the due-state color rules and its tooltip; shared by the Gantt and Usage. |
| `global_gantt_view.py` | Gantt that overlays several projects chosen with checkboxes, to see overlaps between them. |
| `task_dialog.py` | Task create/edit window with tabs (General, Dates and progress, Assignments, Dependencies, Comments): description with Markdown preview, suggestions for assignment and labels, date selector with shortcuts, unsaved-changes warning, save and create another, archive and delete. |
| `markdown_edicion.py` | Actions of the Markdown formatting bar over a `Gtk.TextBuffer` (wrap the selection, prefix lines), without interface and with tests. |
| `labels_dialog.py` | Project label management: create, rename, color (GTK selector in a popover) and delete, propagated to GitHub. |
| `archived_dialog.py` | List of a project's archived tasks, with search and unarchiving one by one or all. |
| `prioridad_icono.py` | Priority icon (high, medium, low) with its color; used by Board, List, Gantt and the dialog selector. |
| `vencimiento.py` | Color of a task's name according to its due state. |
| `resource_dialog.py` | Resources view: cards of grouped people, create/edit, workload per person. |
| `resource_usage_view.py` | Resource usage view: occupancy over time, with overload marked in red and each task's deadline. |
| `avatar_widget.py` | A resource's round avatar: local image or initials over its color. |
| `report_view.py` | Reports view: panel with overall progress, tasks by status, progress by blocks and date alerts, drawn with Cairo (no external chart dependencies). |
| `github_link_dialog.py` | Dialog to link a local project with a GitHub repository and/or Project v2. |
| `preferences.py` | Preferences dialog: language and theme selector. |
| `about.py` | “About” dialog (`Gtk.AboutDialog`), with the predefined GPL-3.0 license and credit to the GitHub API. |

## Packaging and tools

- `debian/`: `control`, `rules`, `copyright`, `postinst`, `gnomilestone-launcher`, icon and man pages (es/en).
- `src/gnomilestone/assets/icons/hicolor/scalable/actions/`: own symbolic icons (label, archive and priority high/medium/low), with the structure of a theme so GTK recolors them.
- `build-deb.sh`: builds the `.deb` and validates it with `lintian`.
- `i18n-extract.sh` / `i18n-compile.sh`: extraction and compilation of `gettext` catalogs (`po/`).
- `tests/`: one pytest module per area (`test_models.py`, `test_store.py`, `test_ganttcalc.py`, `test_filtros.py`, `test_github.py`, `test_sync.py`, `test_resource_usage.py`, `test_settings.py`, `test_theme.py`, `test_i18n.py`, `test_table_view.py`, `test_task_tree_view.py`, `test_completado.py`, `test_etiquetas.py`, `test_markdown_edicion.py`, `test_markdown_pango.py`, `test_prioridad.py`).

See also: [Installation and setup](en-01-4-installation-and-setup) to run tests and package, and
[User interface](en-01-2-user-interface) for the behavior of each view.
