# Technical specifications

## Stack

- Python 3.11+ with GTK 4 (≥ 4.10) and PyGObject (≥ 3.46); Pygments is optional (it highlights code blocks and, without it, they are shown without colors)
- SQLite persistence (`~/.local/share/gnomilestone/gnomilestone.db`), with migrations by
  `PRAGMA user_version` (current version: 48)
- GitHub: REST and GraphQL APIs through `urllib` (no third-party libraries)
- GPL-3.0-or-later license; “About” uses GTK's predefined license

## Date and duration rules

- Duration, start and planned end stay consistent while editing: changing the duration moves the end,
  changing the end recomputes the duration and changing the start shifts the end keeping the duration.
  Calendar days are counted.
- On save, the planned end cannot be earlier than the start nor exist without it, and the deadline cannot be earlier than the
  planned end.

## Milestones

- A Milestone (table `hito`) is not a task: it has a title, a target date (`fecha`), a description, an `conseguido` (achieved) flag and,
  when synced, the number of its GitHub Milestone (`github_milestone_number`). It has no column, resources, duration or issue.
- The tasks that contribute to it point to it with `hito_id`. Its progress is the average % complete of its tasks weighted by their
  duration (minimum one day); with no tasks it is 100 if achieved and 0 if not. It is achieved if marked by hand or if all its tasks
  (and at least one) are complete.
- Migration of the old Milestones (version 32): each “milestone” task becomes a Milestone with its deadline (or start date), the tasks
  that preceded it through a “finish to start” dependency and their subtasks contribute to it, and a copy of the database is saved
  next to it first (`gnomilestone.db.copia-antes-de-hitos`). Column, resources and outgoing dependencies are lost.
- GitHub: when sending, it creates or updates its Milestone (closed when achieved) and puts its tasks' issues in it; when pulling, each
  Milestone of the repository is a local Milestone (matched by title with a local one that has no Milestone). An issue inside a
  Milestone is no longer pulled as a Milestone.

## Task types

A task has a `tipo`: `trabajo` (work), `error` (bug), `funcionalidad` (feature) or empty. They match the issue types GitHub offers by
default (Task, Bug and Feature; “Tarea” is already the name of our issues, hence “Trabajo”): they are sent with the name GitHub expects,
if the repository has it, and pulled when syncing. Each type has its own icon with its own shape and color, visible in the dialog's
selector, in the “Type” column of the List and the Gantt and on the Board's cards.

Types and priorities are shown with GitHub's original names in any language, so they match what is seen there: Task, Bug and Feature, and
Low, Medium, High and Urgent. The stored values (`trabajo`, `error`, `funcionalidad`, 0 to 3) do not change.

## Issue statuses and progress

Each board column can be linked to a GitHub **issue status** (`estado_tablero.estado_issue`, migration 46): Backlog, Todo, In progress,
In review, Done, Not planned or Duplicate. `Store.aplicar_flujo_github` reuses the columns that already play one of those roles (Pending,
In progress, Done…), creates the missing ones with their description and links them; tasks do not change column. It is run from the sync window, which then sends the columns to the Project's Status (`push_columnas`).

- **One connection per project:** `proyecto.proveedor` (migration 48, `github` by default); providers and their
  templates are data in `proveedores.py`, and the `github_*` fields store the link.
- **The parent rules:** `Store.limitar_a_padre`, `limitar_descendientes` and `limitar_proyecto_a_jerarquia` clip
  subtasks to their parent's range in the task dialog and when syncing.

- **Push:** when a task with an issue is sent, GitHub receives the status that matches it (`setIssueStatus`), which also opens or closes
  the issue. A linked column takes precedence over the rules by name and by progress; if the issue already has that status it is not asked
  again and, if the repository offers no statuses, the rest of the push goes ahead as before.
- **Discarded:** tasks in a “Not planned” or “Duplicate” column are not set to 100 % and do not count in the project's progress, the
  Reports or their parent's aggregate progress. “Duplicate” requires the original issue: it is chosen when moving the task to that column
  (“Duplicate of…” window) or in the dialog's “Duplicate of” field (`tarea.duplicado_de_id`, migration 47).
- **Aggregate progress:** a task with subtasks shows the duration-weighted progress of its leaves, in every view; it completes itself when
  the last subtask reaches 100 % and reopens if one drops below it.
- **GitHub default labels:** `Store.aplicar_etiquetas_por_defecto` adds the missing ones (accessibility, bug, documentation, duplicate,
  enhancement, good first issue, help wanted, invalid, question and wontfix) and `publicar_etiquetas` creates them in the repository.
- **Retries:** network failures and 502, 503 and 504 are retried up to three times, only for calls that give the same result if repeated.
  The pull ignores a Project's “redacted” items and the local “No Status” column is not sent.

## Users and audit

The `usuario` table stores the management users, which are global; the active one is saved in the settings (`usuario_actual`) and the
first time one is created with the system session's name. Each `historial_tarea` event stores in `usuario_id` who signed it; when a user
is deleted, their events become authorless. The Audit tab of Reports shows the log per user.

## Resources

- A resource has one of four categories (`personas`, `equipos`, `medios`, `lugares`) and can be global
  (`es_global`: it appears and can be assigned in every project).
- `persona_id` (foreign key to another resource, `ON DELETE SET NULL`) links a piece of equipment, a medium or a
  place to its person: at most one per item, and never between items that are not people (no equipment↔place
  relation, etc.). It stays empty on a person, and if a person changes category their items become free. Deleting a
  person leaves their items unassigned; they are not deleted.
- A person also stores `cargo` (role), `telefono` (phone) and `github_login` (GitHub user). Synchronization
  recognizes the person by `github_login` and, failing that, by name, so changing the visible name does not
  duplicate them.
- The data specific to each category (brand and model of a piece of equipment, expiry of a license, address of a
  place…) lives in `detalles`, a dictionary stored as JSON and defined per category in `recurso_campos.py`; adding a
  field needs no database migration.
- “Fetch data from GitHub” queries `GET /users/<login>` with the connected account's token and downloads the avatar
  from `github.com/<login>.png` (HTTPS only, with a disk cache); it fills in name, public email and avatar without
  touching role or phone.
- The Usage view and the Reports only receive people.

## Data

Tables: `proyecto`, `estado_tablero`, `tarea`, `dependencia`, `recurso`, `asignacion`, `comentario`,
`etiqueta`, `tarea_etiqueta`, `historial_tarea`, `hito`, `usuario`, `github_descartado` and, for the documentation, `subseccion_documentacion` (with its optional symbolic icon, `icon_name`),
`nota_documentacion`, `diagrama_documentacion` and `version_documentacion`. Besides the fields shown in the views, tasks store
`prioridad` (0 none to 4 urgent), `tipo`, `hito_id`, `archivada`, `porcentaje_previo`, `fecha_fin_planificada_inicial`,
`fecha_fin_real` and the GitHub identifiers (`github_issue_number`, `github_issue_id`, `github_item_id`,
`github_url`). A resource also stores `categoria`, `es_global`, `persona_id`, `cargo`, `telefono`, `github_login` and `detalles`
(see Resources). Board columns have an `es_final` flag. The migration
runs by itself when the database is opened and cannot be undone: copy it before upgrading.

## Documentation

- A subsection (`subseccion_documentacion`) is of type `notas` (notes) or `diagramas` (diagrams); Blueprint's are
  not stored: they are computed from the tasks. A note (`nota_documentacion`) stores title, Markdown content,
  status (empty, `borrador`, `vigente` or `obsoleta`) and its parent page (`padre_id`), which must exist, belong to
  the same subsection and not form a cycle; when a note is deleted, its subpages move to its grandparent. A
  diagram (`diagrama_documentacion`) stores its content as JSON (elements with type, text, position and optional
  size, and arrows with label, style and head).
- When a note or a diagram is overwritten, its previous state is stored in `version_documentacion` if the title or
  the content changes, and the 50 most recent versions are kept. Versions are deleted with their note or diagram.
- Internal links are resolved when the note is drawn (they are not stored): `[[Title]]` by title, ignoring case
  and accents, and `#N` by GitHub issue number.
- Code blocks and Mermaid diagrams are interpreted when drawn. The Mermaid interpreter covers flowcharts; it
  ignores `style`, `classDef`, `class`, `linkStyle`, `click` and `subgraph`, and does not support bidirectional
  arrows or several arrows between the same two nodes.
- With the environment variable `GNOMILESTONE_DEBUG=1`, every GTK warning is printed with the Python stack.

## Work rhythm: activity and weights

The Reports “Work rhythm” panel (see [User interface](en-01-2-user-interface#work-rhythm)) paints each day's
**recorded activity** from `historial_tarea`, the table where `actualizar_tarea` (and task creation) log one event
for every field that really changes.

| Event (`tipo`) | Generated by | Weight |
| --- | --- | :---: |
| `estado` | Changing the board column | 3 |
| `fin_real` | Changing the actual end date (e.g. on completing the task) | 3 |
| `progreso` | Changing the % complete | 2 |
| `planificacion` | Changing the planned end | 2 |
| `planificacion_base` | Changing the initial planned end | 2 |
| `creacion` | Creating the task | 1 |
| `fecha_inicio` | Changing the start date | 1 |
| `limite` | Changing the deadline | 1 |

An event of any other type would weigh 1; none exists today. A day's activity is the sum of the weights of its
events (completing a task from the dialog usually adds 8: progress, column and actual end). Details:

- **What counts.** Only changes to those fields made from the application or pulled from GitHub on sync (which
  count on the day of the sync, not the day they were made there). Title, description, labels, assignments,
  comments and archiving generate no events. Archived tasks count too, and there is no activity from before the
  history existed.
- **Color scale.** A day's intensity is its activity divided by that of the most active day in the **whole**
  history (not just the period shown). A day without activity is gray with an outline; the rest use a continuous
  green, blue, yellow, orange and red scale.
- **Views.** Annual: 24 × 16 cells, one per day of the current year (365 or 366; the extra cells stay empty).
  Monthly: 7 × 5 cells, one per day of the current month. They are not aligned with weekdays.
- **Legend total.** “Actividad registrada · N eventos” shows the sum of the weights of the whole history (not
  the number of events, nor just the visible period).
- **Event date.** It is stored in UTC (SQLite's `datetime('now')`) and compared with “today” in local time, so a
  change close to midnight may fall on the previous or next day.
- **Refresh.** It is recomputed on every refresh of the project view, not in real time.

The same events feed the “History” tab of the task dialog and the Reports burndown/burnup (which counts the
`progreso` events whose new value is 100).

## Due dates

The red warning fires when the configured margin (1 day by default) or less remains before the deadline, and
the orange one once the planned end has passed. Completed tasks and tasks without dates are not marked.

## GitHub integration

A project can optionally be linked to a GitHub repository and a GitHub Project (v2). Synchronization is
two-way:

- **Pull**: imports the repository's issues and the Project's fields as tasks, updating those already linked
  by issue number and creating the missing ones.
- **Push before pull**: the **Sync** button first sends the tasks edited locally since the last sync (and new ones
  without an issue) and then pulls GitHub's data. “Pending push” has no mark of its own: it is
  `actualizado > github_synced_at`, so a push that failed or was cut short is retried on the next sync, and whatever
  cannot be sent is reported in the dialog and treated as a conflict in the pull.
- **Push**: when a linked task changes, it updates its issue on GitHub (including its open/closed state
  according to the % complete); if a task has no issue but the project has a repository, it creates a new one. A task's link to its issue
  (`github_issue_number`, `github_issue_id`, `github_item_id` and `github_url`) is not erased when the task is
  saved from an old copy (the store keeps the saved value if it receives an empty one) and, when creating the
  issue, only its number and URL are stored without rewriting the rest of the task: so an edit made while it is
  being sent cannot make the next push create a duplicate issue.

If a standalone push (on save, when moving a Gantt bar or assigning a milestone) fails, the main window shows a floating
notice with the affected task (or how many, if several at once); the global Gantt sends its moves, with subtasks and
dependents, like the project one. With an invalid token, the 401 errors of each resource are summarized in a single notice.

When a task was edited locally and also changed on GitHub between two syncs, the merge is **per field**: each sync stores the
base of title, description, column, dates, duration, priority, type and progress (`github_base`). What only changed on GitHub is
pulled, what only changed locally is kept (and sent), and only what changed on both sides to different values is reported as a
conflict, with the local value winning. A task older than that base keeps the whole-task criterion until its next sync.

Also synchronized:

- **Labels**: pulled with their color; when pushing, the issue's labels are merged three ways (what GitHub
  has now, what it had at the last sync and what is local) so that labels other people added on GitHub are
  not deleted. New labels are created in the repository. Renaming, recoloring or deleting a project label is
  also applied in the repository (deleting it removes it from all its issues); if the label does not exist
  there yet, it is not an error. Each label has a description (max. 100 characters, as on GitHub): it is sent when it
  changes or when the label is created, and a sync pulls every label of the repository, including those no issue
  carries, with their color and description (an empty description on GitHub does not erase the local one).
- **Priority, dates and hierarchy**: the priority (with the “Urgent” level, linked to “Urgent”) and the “Start date”/“Target date”
  dates are sent to GitHub's native issue fields, not just the Project v2's, and the task hierarchy is sent as sub-issues; field names are
  compared case-insensitively (also “Status”). With the “Priority” (or “Prioridad”) selection field of the Project v2, if it exists. It
  recognizes names such as High/Medium/Low, Alta/Media/Baja and P0/P1/P2; an option it does not recognize is
  left alone. Removing the priority locally does not remove it on GitHub.
- **Comments**: the issues' comments are pulled (new, edited and deleted there) and those written locally are
  published on the issue; deleting one locally also deletes it on GitHub. A pending local edit is not
  overwritten by a pull: it is reported as a conflict and the local version is sent.
- **Deleting a task**: also deletes the issue on GitHub, or closes it as “not planned” if there are no
  administrator permissions, and removes its item from the Project. The next pull does not bring it back.
- **Board columns**: when closing the columns dialog after changing them, their names, order, additions and
  removals are sent to the Project v2 “Status” field. GitHub regenerates the option ids, so afterwards they
  are re-associated and each item's state is restored. Renames made on GitHub are not pulled to local. When a local
  project is first synchronized with a Project v2, GitHub's board still replaces the local one, but tasks keep their
  column: they are migrated to the column of the same option or name and, if a local column with tasks does not
  exist on GitHub, a window asks which remote column its tasks go to (or whether they are left without a column).
- **Hierarchy and dependencies**: on pull, each sub-issue's parent (`parent_issue_url`) is set on the task if it has no unsent
  local changes and does not close a cycle, and “blocked by” dependencies create the local dependency from origin to
  destination (only between issues of the same repository, without duplicates). When a task is pushed, its local dependencies
  are marked as “blocked by” on GitHub if missing. Removing a parent or a dependency on one side is not propagated to the other.
- **Deletions on GitHub**: a task whose issue no longer exists (404/410, confirmed by requesting it) is archived locally, with
  a notice, and never deleted. It only looks for them with the complete issue list (the API returns 100 per call; with more it
  does nothing) and tasks with unsent local changes are respected. Project drafts without an issue are not covered.
- **Assignees**: they are merged three-way with the last sync's base (`github_asignados`): an unassignment made on GitHub is
  reflected locally and one made locally reaches the issue, without overwriting what was assigned on the other side since. They
  are sent to GitHub by the person's GitHub user (`github_login`); a person without one is not
  sent as an assignee, because GitHub rejects a full name (a 422 that would fail the task's whole push). If GitHub
  answers “Content already exists in this project” when adding an issue to the Project v2, the item it already has is reused.
- **Column history**: every column change also stores the name of the previous and of the new column (in the event's
  `detalle` field), so the log stays readable if the column is deleted later; older events of an already deleted column
  show “(deleted column)”.
- A synchronization or a push waits for any other one in progress to finish (so tasks are not read while the
  columns are being replaced), and reads are retried once after a network failure.

A project without a GitHub token does not sync; see
[Installation and setup](en-01-4-installation-and-setup).

## Internationalization

`gettext` over `po/` (`en.po` catalog, `gnomilestone.pot` template). The `i18n-extract.sh` and
`i18n-compile.sh` scripts extract the strings and compile the `.mo` files respectively; packaging compiles
them automatically. The language selector in Preferences covers System/Español/English.

## Tests and quality

- `pytest` (`tests/`), with `pythonpath = ["src"]` set in `pyproject.toml`. `tests/conftest.py` isolates every test: it redirects the XDG
  folders to temporary ones, cuts the network and hides `gh`.
- Interface tests (`tests/test_gui.py` and `tests/gui/`): the main flows on the real window, in a process with its own network namespace,
  X server and D-Bus bus and an environment built from scratch; GitHub is replaced by a fake. They are skipped if a tool is missing, unless
  `GNOMILESTONE_REQUIRE_GUI=1`.
- `ruff` (configuration in `pyproject.toml`; `line-length = 100`, `target-version = "py311"`). Some Gantt and Usage
  modules have a documented exception to `DTZ011` in `pyproject.toml`: they work with local calendar dates,
  not UTC instants.
- `lintian`, on the `.deb` built by `build-deb.sh`.

## Continuous integration and deployment

- **CI** (`.github/workflows/ci.yml`): on every push to `main`, on every pull request, by hand and as a
  workflow reusable from CD. It installs the system dependencies (PyGObject, GTK 4, Pygments, `gettext`, `xvfb`), runs
  `ruff`, compiles the translations and runs `pytest`. The interface tests run in their own job (`gui`), where skipping them is a failure, and another job builds the `.deb` and runs `lintian` on it.
- **CD** (`.github/workflows/cd.yml`): when a `vX.Y.Z` tag is pushed, it runs the CI on that commit and, only
  if it passes, leaves a draft release on GitHub with the same `.deb` the CI built.

## Debian packaging

`debian/` follows the author's standard for the rest of the projects: `control`, `rules`, `copyright`,
`postinst`, the `gnomilestone-launcher` launcher, the application icon and man pages in Spanish and English
(`gnomilestone.1` / `gnomilestone.es.1`). `build-deb.sh` builds the package and validates it with `lintian`.
