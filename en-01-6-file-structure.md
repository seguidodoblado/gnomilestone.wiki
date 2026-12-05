# File structure

Package `gnomilestone` in `src/gnomilestone/`, with the interface in `ui/`.

## Core

| Module | What it does |
| --- | --- |
| `app.py` | Entry point (`gnomilestone.app:main`) and `Gtk.Application` startup; adds `assets/icons` to the icon search path and registers `kill -USR1 <pid>` to dump the Python stack of all threads (hang diagnostics); with `GNOMILESTONE_DEBUG=1` it prints every GTK warning with the Python stack. |
| `models.py` | Data models: projects, tasks, subtasks (with priority, archive and previous percentage), dependencies, board columns (`EstadoTablero`, with the completed-column flag), resources (`Recurso`, with category, owner `persona_id`, role, phone, GitHub user and the `detalles` of its category) and assignments (`Asignacion`), milestones (`Hito`), management users (`Usuario`), history (`HistorialTarea`), comments (`Comentario`), labels (`Etiqueta`) and the documentation (`SubseccionDocumentacion`, `NotaDocumentacion`, `DiagramaDocumentacion` and `VersionDocumentacion`). |
| `store.py` | SQLite persistence, with migrations through `PRAGMA user_version` (version 48): projects, tasks, dependencies (with `CicloDependenciaError` if a cycle would be created), columns, resources (`listar_recursos_de_persona`, `fijar_recursos_de_persona`), comments, labels (with `EtiquetaDuplicadaError`), task archive (`archivar_tarea`, `desarchivar_tarea`, `archivar_completadas`), task order (`reordenar_tareas`), the link to the GitHub issue without touching the rest of the row (`vincular_issue_github`), each task's change history (`historial_tarea`) the record of issues deleted on purpose (`github_descartado`) and the documentation (subsections, notes with hierarchy and status, diagrams and their earlier versions, up to 50 per item). |
| `ganttcalc.py` | Gantt date calculations: duration, planned end, due state and the date ruler marks (`marcas_regla` and the two levels of `niveles_regla`, shared with Usage) and the six-month coverage around today. |
| `filtros.py` | Task filters reused across views (e.g. “Show completed”). |
| `settings.py` | Reading/writing `~/.config/gnomilestone/settings.json` (language, theme, due-warning days). |
| `theme.py` | Applying the System/Light/Dark theme. |
| `resource_usage.py` | Resource occupancy over time (Usage view): adds up `porcentaje_dedicacion` per person and day, without counting twice someone already assigned on an ancestor; it also groups people by name across projects (global Usage) and summarizes team overload. |
| `github.py` | GitHub REST and GraphQL API client (`GitHubClient`): issues, comments, labels and Project v2 (including replacing the Status options); own errors (`GitHubError`, `GitHubAuthError`, `GitHubNotFoundError`), and a user's public profile. It retries reads once after a network failure. |
| `sync.py` | `GitHubSyncManager`: two-way synchronization of a project with its linked repository/Project (`pull_proyecto`, `push_tarea`), of its comments and labels, remote deletion of tasks and comments, and sending the columns to the Status (`push_columnas`). A lock prevents synchronizations and pushes from overlapping. |
| `prioridad.py` | Priority levels (0 none to 3 high), their mapping to the options of a Project v2 “Priority” field (`nivel_desde_opcion`, `opcion_para_nivel`) and the GitHub names shown (Low, Medium, High, Urgent). |
| `proveedores.py` | Sync providers as data (GitHub today): name, icon, status workflow and default labels; a single connection per project. |
| `etiquetas.py` | Label color utilities: stable automatic color by name, readable text color and the Pango markup of a “chip”. |
| `completado.py` | The completed-column rule: entering it takes the task to 100 % (remembering the previous value) and leaving it undoes that; it also sets or clears the actual end date according to the percentage (`fecha_fin_real_para`) and finds a task's unfinished dependencies (`dependencias_sin_terminar`). |
| `ordenacion.py` | Reordering tasks by dragging, with no interface: `mover_tarea` places a task before or after another in the sequence of ids. |
| `markdown_pango.py` | Lightweight Markdown-to-Pango converter for the preview of descriptions and comments; inline code uses the system monospace font (`familia_monoespaciada`). |
| `codigo.py` | Code blocks in notes: splitting Markdown into text, horizontal rules and ``` blocks (with language and caption), trimming for the cards and syntax highlighting with Pygments (with a lexer cache; without Pygments nothing is colored). |
| `diagrama.py` | Model of the diagrams of the built-in editor (`Nodo`, `Arista`, `Diagrama`): JSON serialization, connections without loops or duplicates and geometry (element borders, hit-testing of elements and arrows). |
| `diagrama_layout.py` | Automatic layered layout of a diagram (TD/BT/LR/RL directions, cycles, barycenter ordering); used by the Mermaid interpreter. |
| `documentacion.py` | Data derived from the tasks for Blueprint (history, milestones and Roadmap events), search across notes and diagrams, a note split by headings (index of the full view) and page-hierarchy helpers. |
| `enlaces.py` | Internal links in notes (`[[Title]]`, `#27`): resolution to notes, diagrams and tasks, conversion to `gnomilestone://` links and incoming links. |
| `mermaid.py` | Interpreter of Mermaid flowcharts (`graph`/`flowchart`) into a `Diagrama`; other types raise `MermaidNoSoportado`. |
| `plantillas.py` | Templates to start a note, depending on the section (blank, ADR technical decision, specification and component). |
| `report_metrics.py` | GTK-independent metrics for Reports: planning deviations, critical path, distribution by person, GitHub status and multi-project summary. |
| `versiones.py` | Comparison of note and diagram versions: line differences, summary of a diagram's changes and date formatting. |
| `contexto_github.py` | Fills in the “Project context” notes with the files of the GitHub repository (README, code of conduct, contributing, license and security); no GTK, the client is passed as a parameter. |
| `historial.py` | Readable text of the events in a task's history. |
| `hitos.py` | Progress and status of a Milestone from the tasks that contribute to it (pure logic). |
| `html_markdown.py` | Converts the HTML found in many READMEs (centered headers, badges, images) to Markdown and the repository's relative paths to absolute addresses. |
| `imagenes_remotas.py` | Download of remote images (badges, logos, the GitHub avatar) with a disk cache: HTTPS only, with size and time limits; it uses the expired copy if the network fails. |
| `markdown_imagenes.py` | Separates from a Markdown text the paragraphs made only of images (a README's badge row) so they are drawn as images. |
| `plegado.py` | Folding of parent tasks in the List view: hidden rows and number of descendants (pure logic). |
| `recurso_campos.py` | Fields specific to each resource category (Equipment, Media and Places), the form of each type and the summary shown on the card; they are stored in `Recurso.detalles`. |
| `tipos.py` | A task\'s type (`trabajo`, `error`, `funcionalidad`) and how it maps to GitHub\'s issue types (Task, Bug, Feature), which are the names shown. |
| `estado_issue.py` | GitHub issue statuses (Backlog, Todo, In progress, In review, Done, Not planned and Duplicate) with their category and description: the flow that can be applied to the columns (`FLUJO_GITHUB`), the column that matches each status (`columna_para`) and the status sent according to a task's column and progress (`elegir_estado`). No GTK. |
| `usuarios.py` | The active management user: whoever uses the application and signs the history changes (global, in the settings). |
| `i18n/__init__.py` | Loading of the `gettext` catalog according to the language chosen in Preferences. |

## Interface (`ui/`)

| Module | What it does |
| --- | --- |
| `window.py` | Main window: header menu, collapsible project side panel and switching between the empty state and a project's detail. |
| `project_list_view.py` | Side panel with the project list; the “Nombre” field filters it as you type and, with Enter, opens the project of that name or creates it (`coincide_proyecto`, `buscar_por_nombre`). |
| `project_dialog.py` | Editing a project's general metadata. |
| `project_detail_view.py` | A project's detail: view rail (List/Board/Gantt/Resources/Usage/Reports/Documentation) in Planner style and a bar with the archive menu and the labels button; centralizes creating/editing/deleting/archiving tasks and the propagation of hierarchy/dependencies when dragging in the Gantt. |
| `table_view.py` | List view: flat listing with hierarchy indentation, text search and board-column filter; the same columns as the tree (“Issue” included), with a visible-columns menu and the selection kept on refresh. |
| `kanban_view.py` | Board view: one column per `estado_tablero`, with draggable cards (priority, labels, avatars, parent-child relation, archive and delete); while dragging, the card is the icon and a line marks the target; it orders by dragging and applies the completed-column rule on drop, with a warning if there are unfinished dependencies. It defines the column colors (`colores_de_estados`). |
| `board_settings_dialog.py` | Create/rename/order/delete the board columns, with task migration, the completed-column flag and sending the changes to GitHub's Status on close. |
| `elegir_original.py` | “Duplicate of…” window: when a task is moved to a “Duplicate” column, it asks for the original issue GitHub requires (`candidatas_a_original`, `pedir_original`). |
| `task_tree_view.py` | Task tree shared by List and Gantt (cell factories for the column with its color, priority, labels and the issue link, and the column definition, `COLUMNAS_INFO`; context menu with archive); it also supports a project as the root node in the global view. |
| `gantt_view.py` | A project's Gantt view: task tree synchronized in scroll with the canvas. |
| `columnas_menu.py` | The “Visible columns” menu (`⋯` button) shared by the List and the Gantt, with the choice saved in the settings. |
| `envoltura.py` | Container that lays its children out in a row and wraps to a new line at the edge (used by the task dialog's label chips instead of a `Gtk.FlowBox`, which spread them into equal columns). |
| `aviso_dependencias.py` | The “Some dependencies are not finished” warning when completing a task; used by the task dialog and the Board. |
| `gantt_drawing_area.py` | Gantt canvas: drawing of bars (with an outside label when small), milestones, dependencies, date ruler, drag/zoom interaction and bar tooltip. |
| `limite_dibujo.py` | Drawing of the deadline (slack line and flag) with the due-state color rules and its tooltip; shared by the Gantt and Usage. |
| `regla_dibujo.py` | Shared drawing of the two-level date ruler (sticky labels, alternate month bands and the “Today” pill); shared by the Gantt and Usage. |
| `arrastre_desplazamiento.py` | Dragging the background (or the ruler) with the mouse to pan the calendar; shared by the Gantt and Usage. |
| `global_gantt_view.py` | Gantt that overlays several projects chosen with checkboxes, to see overlaps between them. |
| `global_usage_view.py` | Global Usage: adds up each person's occupancy (grouped by name) across the projects chosen with checkboxes. |
| `task_dialog.py` | Task create/edit window with tabs (General, Dates and progress, Assignments, Dependencies, Comments and History): description with the Markdown editor (`markdown_editor.py`) and its preview, suggestions for assignment and labels, date selector with shortcuts, unsaved-changes warning, save and create another, archive and delete. |
| `markdown_edicion.py` | Actions of the Markdown formatting bar over a `Gtk.TextBuffer` (wrap the selection, prefix lines as a toggle, continue lists on Enter), without interface and with tests. |
| `labels_dialog.py` | Project label management: create, rename, color (GTK selector in a popover) and delete, propagated to GitHub. |
| `mapeo_columnas_dialog.py` | Window that asks which GitHub board column to migrate the tasks of each local column GitHub does not recognize to, before the pull replaces the local board with the remote one. |
| `archived_dialog.py` | List of a project's archived tasks, with search and unarchiving one by one or all. |
| `prioridad_icono.py` | Priority icon (high, medium, low) with its color; used by Board, List, Gantt and the dialog selector. |
| `vencimiento.py` | Color of a task's name according to its due state. |
| `resource_dialog.py` | Resources view: people's business cards (with foldable Equipment, Media and Places tables), tables per category, a form specific to each type, avatar and “Fetch data from GitHub”. |
| `resource_usage_view.py` | Resource usage view: occupancy per person with a foldable header, green/blue/red load scale, search box, overload summary and each task's deadline. |
| `avatar_widget.py` | A resource's round avatar: local image (scaled once and cached) or initials over its color. |
| `report_view.py` | Reports view: panel with overall progress, tasks by status, progress rate (burndown/burnup), progress by blocks, time risk, distribution by person, critical path and work rhythm (a heat map of daily activity), drawn with Cairo (no external chart dependencies). |
| `code_block.py` | Code block with header (language, caption, copy and fold), line numbers and syntax highlighting with the system monospace font; also in a compact version for the cards. |
| `diagram_canvas.py` | Diagram drawing (nodes, styled arrows and labels), card thumbnail, editable canvas (move, connect, double-click to edit, zoom under the pointer) and the shape icons of the buttons. |
| `diagram_window.py` | Diagram editing window: toolbar (Select/Connect, elements and zoom), Save/Cancel, Delete and Versions. |
| `dialogos.py` | Dialog helpers: modal window to ask for a text, button with icon and text, and a short datum with an icon (date, version). |
| `documentation_view.py` | Documentation view: collapsible navigation tree with search, note subsections (cards, templates, subpage hierarchy, links) and diagram subsections, and the Blueprint subsections. |
| `history_view.py` | Blueprint History: vertical timeline with one card per day and the tasks completed that day, with zoom and fit-to-view. |
| `markdown_editor.py` | Markdown editor with a formatting bar and an Edit/Preview toggle; used by the task description and the documentation notes. |
| `markdown_view.py` | Shows formatted Markdown: text as Pango labels, each code block as a `BloqueCodigo`, ```` ```mermaid ```` blocks as a diagram and horizontal rules as a separator. |
| `mermaid_view.py` | Mermaid block drawn as a diagram, with buttons to view and copy its code (thumbnail in the cards). |
| `milestones_view.py` | Blueprint Milestones: cards with date, status and progress which, when clicked, show the tasks the milestone depends on. |
| `note_preview_window.py` | Full reading view of a note: side index with adjustable width, parent-page path, subpages, incoming links and versions. |
| `note_window.py` | Note editing window: title, status, parent page and Markdown editor, with Save/Cancel, Delete and Versions. |
| `recortado.py` | Fixed-height container that clips what does not fit, so that note cards all have the same size. |
| `roadmap_view.py` | Blueprint Roadmap: fishbone timeline with the project on the left and the milestones and dated first-level tasks. |
| `versiones_window.py` | Earlier versions of a note or diagram: list, content or changes against the current one, and restoration into the editor. |
| `zoom.py` | Continuous zoom (buttons, Ctrl+wheel under the pointer and fit-to-view) and scroll centering for the timelines. |
| `asignar_hito.py` | Assigning tasks to a Milestone (context menu, task dialog and Milestones view). |
| `auditoria_view.py` | Audit tab: which management user made each change and the chronological log. |
| `capsula_progreso.py` | Progress capsule: a rounded bar filled according to progress, with text that changes color where it crosses the fill. |
| `fila_imagenes.py` | A note's row of remote images (badges, logo), loaded in the background. |
| `hito_dialog.py` | A Milestone's dialog (title, target date, description and status) and the selection of the tasks that contribute to it. |
| `hoja.py` | “Office suite” look for notes: a centered A4-style page, with a shadow, on a gray desktop. |
| `selector_icono.py` | Symbolic icon picker: a button with a grid of theme icons. |
| `tipo_icono.py` | Icon of a task's type, with its own shape and color. |
| `sync_window.py` | “Sync” window: one page per provider with the project's link (GitHub repository and/or Project v2) and its templates (status workflow and default labels). |
| `preferences.py` | Preferences dialog: language and theme selector. |
| `about.py` | “About” dialog (`Gtk.AboutDialog`), with the predefined GPL-3.0 license and credit to the GitHub API. |

## Data

The SQLite database is at `~/.local/share/gnomilestone/gnomilestone.db`. Tables: `proyecto`,
`estado_tablero`, `tarea`, `dependencia`, `recurso`, `asignacion`, `comentario`, `etiqueta`,
`tarea_etiqueta`, `historial_tarea`, `hito`, `usuario`, `github_descartado` and, for the documentation, `subseccion_documentacion`,
`nota_documentacion`, `diagrama_documentacion` and `version_documentacion`. The schema is migrated when the
database is opened, according to `PRAGMA user_version` (current version: 48).

## Packaging and tools

- `debian/`: `control`, `rules`, `copyright`, `postinst`, `gnomilestone-launcher`, icon and man pages (es/en).
- `src/gnomilestone/assets/icons/hicolor/scalable/actions/`: own symbolic icons (label, archive and priority high/medium/low), with the structure of a theme so GTK recolors them.
- `build-deb.sh`: builds the `.deb` and validates it with `lintian`.
- `i18n-extract.sh` / `i18n-compile.sh`: extraction and compilation of `gettext` catalogs (`po/`).
- `tests/`: one pytest module per area (`test_models.py`, `test_store.py`, `test_ganttcalc.py`, `test_filtros.py`, `test_github.py`, `test_sync.py`, `test_resource_usage.py`, `test_settings.py`, `test_theme.py`, `test_i18n.py`, `test_table_view.py`, `test_task_tree_view.py`, `test_completado.py`, `test_etiquetas.py`, `test_markdown_edicion.py`, `test_markdown_pango.py`, `test_ordenacion.py`, `test_project_list_filter.py`, `test_prioridad.py`, `test_codigo.py`, `test_diagrama.py`, `test_documentacion.py`, `test_enlaces.py`, `test_mermaid.py`, `test_plantillas.py`, `test_report_metrics.py`, `test_versiones.py`, `test_capsula_progreso.py`, `test_contexto_github.py`, `test_hitos.py`, `test_html_markdown.py`, `test_imagenes_markdown.py`, `test_plantillas_categorias.py`, `test_plantillas_vision_general.py`, `test_plegado.py`, `test_report_view_desviacion.py`, `test_tipos.py`, `test_estado_issue.py`, `test_etiquetas_descripcion.py`, `test_migracion_columnas.py`). The interface tests are `tests/test_gui.py`, which runs `tests/gui/` in an isolated process (`conftest.py`: scaffolding; `fakes.py`: fakes; `test_flows.py`: flows on the real window).

See also: [Installation and setup](en-01-4-installation-and-setup) to run tests and package, and
[User interface](en-01-2-user-interface) for the behavior of each view.
