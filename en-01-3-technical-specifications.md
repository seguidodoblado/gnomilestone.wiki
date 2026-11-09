# Technical specifications

## Stack

- Python 3.11+ with GTK 4 (≥ 4.10) and PyGObject (≥ 3.46); Pygments is optional (it highlights code blocks and, without it, they are shown without colors)
- SQLite persistence (`~/.local/share/gnomilestone/gnomilestone.db`), with migrations by
  `PRAGMA user_version` (current version: 23)
- GitHub: REST and GraphQL APIs through `urllib` (no third-party libraries)
- GPL-3.0-or-later license; “About” uses GTK's predefined license

## Date and duration rules

- Duration, start and planned end stay consistent while editing: changing the duration moves the end,
  changing the end recomputes the duration and changing the start shifts the end keeping the duration.
  Calendar days are counted.
- On save, a milestone needs a start date and is stored with end equal to the start and duration 1; the end
  cannot be earlier than the start nor exist without it, and the deadline cannot be earlier than the planned
  end.
- A milestone hides the end and the duration.

## Data

Tables: `proyecto`, `estado_tablero`, `tarea`, `dependencia`, `recurso`, `asignacion`, `comentario`,
`etiqueta`, `tarea_etiqueta`, `github_descartado` and, for the documentation, `subseccion_documentacion`,
`nota_documentacion`, `diagrama_documentacion` and `version_documentacion`. Besides the fields shown in the views, tasks store
`prioridad` (0 none to 3 high), `archivada`, `porcentaje_previo` and the GitHub identifiers
(`github_issue_number`, `github_item_id`, `github_url`). Board columns have an `es_final` flag. The migration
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

## Due dates

The red warning fires when the configured margin (1 day by default) or less remains before the deadline, and
the orange one once the planned end has passed. Completed tasks and tasks without dates are not marked.

## GitHub integration

A project can optionally be linked to a GitHub repository and a GitHub Project (v2). Synchronization is
two-way:

- **Pull**: imports the repository's issues and the Project's fields as tasks, updating those already linked
  by issue number and creating the missing ones.
- **Push**: when a linked task changes, it updates its issue on GitHub (including its open/closed state
  according to the % complete); if a task has no issue but the project has a repository, it creates a new one.

Also synchronized:

- **Labels**: pulled with their color; when pushing, the issue's labels are merged three ways (what GitHub
  has now, what it had at the last sync and what is local) so that labels other people added on GitHub are
  not deleted. New labels are created in the repository. Renaming, recoloring or deleting a project label is
  also applied in the repository (deleting it removes it from all its issues); if the label does not exist
  there yet, it is not an error.
- **Priority**: with the “Priority” (or “Prioridad”) selection field of the Project v2, if it exists. It
  recognizes names such as High/Medium/Low, Alta/Media/Baja and P0/P1/P2; an option it does not recognize is
  left alone. Removing the priority locally does not remove it on GitHub.
- **Comments**: the issues' comments are pulled (new, edited and deleted there) and those written locally are
  published on the issue; deleting one locally also deletes it on GitHub. A pending local edit is not
  overwritten by a pull: it is reported as a conflict and the local version is sent.
- **Deleting a task**: also deletes the issue on GitHub, or closes it as “not planned” if there are no
  administrator permissions, and removes its item from the Project. The next pull does not bring it back.
- **Board columns**: when closing the columns dialog after changing them, their names, order, additions and
  removals are sent to the Project v2 “Status” field. GitHub regenerates the option ids, so afterwards they
  are re-associated and each item's state is restored. Renames made on GitHub are not pulled to local.
- A synchronization or a push waits for any other one in progress to finish (so tasks are not read while the
  columns are being replaced), and reads are retried once after a network failure.

A project without a GitHub token does not sync; see
[Installation and setup](en-01-4-installation-and-setup).

## Internationalization

`gettext` over `po/` (`en.po` catalog, `gnomilestone.pot` template). The `i18n-extract.sh` and
`i18n-compile.sh` scripts extract the strings and compile the `.mo` files respectively; packaging compiles
them automatically. The language selector in Preferences covers System/Español/English.

## Tests and quality

- `pytest` (`tests/`), with `pythonpath = ["src"]` set in `pyproject.toml`.
- `ruff` (configuration in `pyproject.toml`; `line-length = 100`, `target-version = "py311"`). Some Gantt
  modules have a documented exception to `DTZ011` in `pyproject.toml`: they work with local calendar dates,
  not UTC instants.
- `lintian`, on the `.deb` built by `build-deb.sh`.

## Continuous integration and deployment

- **CI** (`.github/workflows/ci.yml`): on every push to `main`, on every pull request, by hand and as a
  workflow reusable from CD. It installs the system dependencies (PyGObject, GTK 4, Pygments, `gettext`, `xvfb`), runs
  `ruff`, compiles the translations and runs `pytest`.
- **CD** (`.github/workflows/cd.yml`): when a `vX.Y.Z` tag is pushed, it runs the CI on that commit and, only
  if it passes, leaves a draft release on GitHub with the same `.deb` the CI built.

## Debian packaging

`debian/` follows the author's standard for the rest of the projects: `control`, `rules`, `copyright`,
`postinst`, the `gnomilestone-launcher` launcher, the application icon and man pages in Spanish and English
(`gnomilestone.1` / `gnomilestone.es.1`). `build-deb.sh` builds the package and validates it with `lintian`.
