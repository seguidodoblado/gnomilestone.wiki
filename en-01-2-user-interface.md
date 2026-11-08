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
  7 days, and the number of active resources).

## Global Gantt

A separate view overlays the projects you tick with checkboxes in a single chart, to spot overlaps between
them without entering each one.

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
