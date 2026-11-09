# User interface

## Main window

A collapsible side panel lists the projects (create, delete, and an edit and a delete button for each one);
choosing one shows its detail. The header gives access to **Preferences** and **About**. The project bar has
the “New task” button, the “Show completed” filter, the archive menu, the project labels button and the
buttons to link and sync with GitHub.

## Views of a project

A vertical icon rail (Planner style) gives access to the views of a project.

- **List**: a flat listing with hierarchy indentation (connector lines in the style of `tree`), text search
  and a filter by board column. Columns: title, assignee, column, priority, labels, start, planned,
  deadline, duration and % complete (with the % symbol).
- **Board (Kanban)**: one column per board column, each with its own color, with cards you can drag between
  them. Create, rename, reorder and delete columns from a settings button of this view (tasks left without a
  column are migrated). Each card shows the priority icon, the title, the avatars, the labels and buttons to
  archive and delete the task. One column can be marked as the “completed” one (see *Completed column*
  below).
- **Gantt**: a task tree synchronized in scroll with the bars (split in a draggable `Gtk.Paned`, tree columns
  resizable separately). It includes:
  - Bars with progress fill, milestones and dependency arrows (Bézier curve).
  - Dragging a bar moves its start; dragging its right edge changes the duration, always snapped to the day,
    with a live preview.
  - When a task with subtasks is moved or resized, they follow it or are trimmed in cascade at any depth; a
    subtask never leaves its parent's range.
  - Dependent tasks shift in cascade so they do not overlap.
  - A vertical line for today, zoom with the buttons or Ctrl+mouse wheel.
  - The deadline is marked with a dashed slack line and a flag whose color indicates urgency (overdue,
    planning exceeded or with margin).
  - The Priority and Labels columns of the tree are hidden by default and are enabled from the visible
    columns menu, next to the rest.
  - Date ruler by scale: Daily marks days; Weekly and Monthly, weeks; Quarterly and Annual, months (with the
    year in January). It is the same ruler that Usage uses.
  - Double click or context menu (right button) to edit/archive/delete a task, also available in List and
    Board.
- **Resources**: create/edit people, with an avatar (color or local image; ready for the GitHub avatar when
  linking) and workload per person.
- **Resource usage**: occupancy over time per person; days above 100 % dedication are marked in red. If a
  person is already assigned on an ancestor, the child task does not add its load again. Bars also carry the
  slack line and the deadline flag, with the same colors and tooltip as in the Gantt, and the date ruler is
  the same as the Gantt's.
- **Reports**: a visual panel with overall progress, tasks by status (bars), progress by blocks (not
  started/in progress/completed, in a pie chart) and date alerts (overdue tasks, planning exceeded, due in
  7 days, and the number of active resources). Below, the distribution by person (tasks and average progress)
  and the critical path: the tasks with a red alert on a 7-day timeline.
- **Documentation**: the project's own documentation (see
  [Project documentation](#project-documentation)).

## Global Gantt

A separate view overlays the projects you tick with checkboxes in a single chart, to spot overlaps between
them without entering each one.

## Project documentation

Each project has its own documentation, written and edited inside the application (it does not read external
files or local paths). It is organized in four sections, each with its icon:

- **Architecture**, **Specifications** and **Technical decisions** have editable subsections. A new project
  comes with these: Architecture (Overview, Components and Flows, the latter for diagrams), Specifications (Data
  model, User data, Interface, Integrations and Features) and Technical decisions (General). The section's “+”
  button adds a subsection, to be chosen between **Notes** and **Diagrams**; a subsection is renamed and deleted
  (with all its content) from its header.
- **Blueprint** has three fixed subsections, computed from the project's tasks (see [Blueprint](#blueprint)).

### Navigation panel and search

On the left there is a tree: each section is folded and unfolded by clicking its header; each subsection has an
arrow that shows its notes (nested according to their hierarchy) or its diagrams. Clicking a note opens it in
its full view and leaves its level visible; clicking a diagram opens its window. The border between the tree and
the content can be dragged to change its width. Above the tree, the search field finds notes and diagrams (title,
content and diagram texts) ignoring case and accents and requiring all the words; each result shows its path and
an excerpt with the match highlighted, and choosing it opens the item.

### Notes

A notes subsection shows fixed-height **cards** with a discreet gray gradient that follows the theme. Each card
has the title, a summary with the formatting already applied (including code blocks and Mermaid diagrams, in a
compact version), the date of the last modification with an icon, the current version (`v3`) if there are earlier
versions, the status and the **Subpages** button. A double click opens the editing window; the expand button in
the corner opens the full view.

- **New note** is a drop-down button: a blank note or a template depending on the section (ADR technical decision
  in Technical decisions, specification in Specifications and component in Architecture).
- **Editing window** (independent): title, status (No status, Draft, Current or Obsolete), parent page and the
  Markdown editor with a formatting bar and preview. **Save** applies the changes and **Cancel** (or closing the
  window) discards them, warning first if there are unsaved changes. **Delete** and **Versions** only appear on
  notes that are already saved; a new note does not exist until it is saved.
- **Full view**: the whole note on a reading page, with its status, the path of parent pages, a side index of
  headings (if it has at least two; the border can be dragged to widen the index and the full heading shows in the
  tooltip), its subpages, the notes that link to it (“Linked from”) and its version history. Esc closes it and
  “Edit” switches to editing.
- **Subpages**: a note can hang from another one in the same subsection. “Subpages” on the card enters its level,
  with a breadcrumb path to go back; “New note” inside a level creates a subpage of that level. When a note is
  deleted, its subpages move up to hang from its grandparent.
- **Internal links** in the Markdown: `[[Title]]` or `[[Title|text]]` links to the note, diagram or task with that
  title (in that order of priority, ignoring case and accents) and `#27` to the task linked to issue 27. Those
  that cannot be resolved are shown as they are (`[[Text]]`). A click on a link opens the note, diagram or task.
- **Code blocks**: a ```` ```language "caption" ```` fence is shown with a header (language and caption), a copy
  button, a fold button, line numbers, syntax highlighting and the system monospace font. A `---` line is drawn
  as a rule that spans the whole width.
- **Mermaid**: a ```` ```mermaid ```` block with a flowchart (`graph` or `flowchart`) is drawn as a diagram, with
  a button to view and copy its code. It supports node shapes (`A[…]`, `A(…)`, `A{…}`, `A([…])`, `A((…))`),
  solid, dashed and thick arrows with or without a head, labels, chains and groups (`A & B --> C`); other
  Mermaid types (sequence, classes…) are shown as code with a notice.
- **Versions**: every “Save” on an existing note keeps its previous version (up to 50). The **Versions** button
  in the editing window lists the versions, shows their content or what changes up to the current content, and
  lets you restore one; restoring it puts it back in the editor and it is not applied until you save.

### Diagrams

A diagrams subsection shows cards with the thumbnail of each diagram. The editing window (with Save, Cancel,
Delete and Versions, like notes) has a canvas with a grid:

- The **Start**, **Step**, **Decision** and **End** buttons add an element (each one with the icon of its shape).
- With **Select**, a click marks an element or an arrow, dragging an element moves it, dragging the background
  scrolls the view, a double click edits its text (or an arrow's label) and **Del** deletes what is marked.
- With **Connect**, dragging from one element to another creates an arrow (loops and duplicates are not allowed).
- Zoom with the buttons, **Fit to view** or Ctrl+wheel over the pointer; the wheel alone scrolls.

### Blueprint

Its three subsections are computed from the tasks and can be enlarged with the zoom (buttons, Ctrl+wheel under the
pointer and “Fit to view”, which is what you see on opening):

- **History**: vertical timeline with one card per day and the tasks completed that day (archived ones too), from
  the oldest to the most recent. The date is the task's last modification date.
- **Milestones**: one card per milestone, with its date, status (Pending, Overdue or Completed), the average
  progress of the tasks it depends on and a progress bar. Clicking it unfolds those tasks and their subtasks.
- **Roadmap**: fishbone timeline: the project's name on the left and, alternating above and below, the milestones
  (in amber) and the dated first-level tasks, in chronological order; completed ones look dimmed.

## Task dialog

Creating and editing a task is done in a normal window (neither modal nor tied to the main one, so it can be
maximized) with tabs:

- **General**: title, description, parent task, column, priority and labels. The description is written in
  Markdown with a formatting bar (bold, italic, strikethrough, code, link, heading, lists, task list and
  quote) and can be switched to a rendered preview. The parent task is chosen from a searchable list that
  shows the hierarchy with the same connectors as the List.
- **Dates and progress**: start, planned end (“Planned”), deadline (“Deadline”), duration in days and %
  complete. Each date is chosen in a calendar with shortcuts (Today, Tomorrow, Next week —the following
  Monday— and No date) that apply and close at once; the day marked in the calendar is confirmed with
  “Apply”. Duration, start and end stay consistent: changing the duration moves the end, changing the end
  recomputes the duration and changing the start shifts the end keeping the duration. The percentage is set
  with a slider and 0/25/50/75/100 % buttons. A milestone hides the end and the duration and requires a start
  date.
- **Assignments**: assigned people with their dedication (slider and 0/25/50/75/100 % buttons).
- **Dependencies**: a searchable list with hierarchy; a dependency that would create a cycle is rejected.
- **Comments** (only when editing an already saved task).

Validation errors mark the specific field in red and take you to its tab. Closing with unsaved changes asks
for confirmation. When creating there is a “Save and create another” button, and when editing, “Archive” and
“Delete” (with confirmation).

## Labels and priority

- **Priority**: no priority, low, medium or high, with its own icon per level (red double chevron, orange
  bars and blue chevron). It shows on Board cards, in the dialog selector and in a column of the List and the
  Gantt.
- **Labels**: per project, with a name (case-insensitive) and a color. In the dialog they are added with a
  field with suggestions; if they do not exist they are created with a stable color derived from the name.
  They show as colored “chips” on the Board and in a column of the List and the Gantt.
- **Project labels** (button of the project bar): create, rename, change the color (GTK color selector) and
  delete labels, with the number of tasks that use each one.

## Comments

Each task has a comments tab (Markdown text, with author and date) where you can add, edit and delete. If the
task is linked to an issue, they are synchronized with the issue's comments (see “GitHub integration” in
[Technical specifications](en-01-3-technical-specifications)).

## Completed column

In the board columns dialog, the ✓ button of a row marks it as the “completed” column (only one per project;
pressing it again unmarks it). While none is marked, nothing changes. With one marked:

- A task that **enters** it (dragging it on the Board, changing its column in the task dialog or when syncing
  with GitHub) goes to 100 % and remembers the percentage it had.
- When it **leaves** it at 100 %, it gets that percentage back (0 % if there was none). If the percentage had
  already been lowered by hand, it is left alone.
- A new task created directly in that column starts at 100 %.
- Marking the column does not retroactively complete the tasks already in it.

## Task archive

To get out of the way what no longer matters without deleting it, a task can be **archived**: it disappears
from all views (List, Board, Gantt, global Gantt, Usage and Reports) and from the candidates for parent task
or dependency.

- It is archived from the context menu of the List and the Gantt, the button on Board cards, the “Archive”
  button of the task dialog, or in bulk with “Archive completed…” (archive menu of the project bar), which
  archives completed tasks together with their branch, only if the whole branch is at 100 %.
- Archiving a task also archives its subtasks. The progress of a summary task still counts its archived
  subtasks.
- “Archived tasks…” (same menu) lists the archived ones with search and lets you unarchive them one by one or
  all at once. Unarchiving a task brings it back with its subtasks and its archived ancestors.
- It is local only: archiving changes nothing on GitHub, and synchronization does not resurrect or duplicate
  archived tasks.

## Due dates

A task's name is painted **orange** once its planned end has passed and **red** once its deadline has passed
(with a margin configurable in days); completed tasks or tasks without dates are not marked, and the tooltip
explains the warning. The “Show completed” filter (in the project bar and in the global Gantt) is on by
default; when turned off it hides tasks at 100 %, and a summary task is only hidden if its whole branch is
completed.

## Preferences

Language (System/Español/English), theme (System/Light/Dark), days of red warning before the deadline, style
of the Gantt summary task bar and the GitHub Personal Access Token. Settings are stored in
`~/.config/gnomilestone/settings.json`; language and theme apply on restart.
