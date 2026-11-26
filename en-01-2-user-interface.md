# User interface

## Main window

A collapsible side panel lists the projects (create, delete, and an edit and a delete button for each one);
choosing one shows its detail (each project shows its average progress and a progress bar). The “Nombre” field above it filters the list as you type (anywhere in the name,
case-insensitive). Enter opens the project whose name is exactly the typed one and, if there is none, creates a
new project with that name; the “+” button always creates, even if the name is repeated. The header gives access to **Preferences** and **About**. The project bar has
the “New task” button, the “Show completed” filter, the archive menu, the project labels button, the GitHub button (which opens the
[Sync window](#sync-window)) and the sync button. With the project panel hidden, the window title becomes
“GnoMilestone — project name”.

## Sync window

It has one page per provider (only GitHub today; with more than one a sidebar appears). Each project has a single
connection. The GitHub page stores the link (owner, repository and Project v2) and offers its templates:
**Use GitHub's status workflow** (reuses or creates the columns and sends them to the Project's Status) and **Add
GitHub's default labels**.

## Views of a project

A vertical icon rail (Planner style) gives access to the views of a project.

- **List**: a flat listing with hierarchy indentation (connector lines in the style of `tree`), text search
  and a filter by board column. Columns: title, assignee, column (with a dot in the color of that board
  column), priority, type, labels, issue, start, planned, deadline, actual, duration and % complete (with the % symbol). Parent tasks fold
  with ▾/▸ next to the title (with the subtask count when folded, ←/→ keys and the state remembered between sessions; the search and
  the column filter ignore it), and a link icon says, in its tooltip, which tasks it depends on. The
  `⋯` button next to the filter chooses which columns are shown (all but “Issue”, which starts hidden; “Title”
  cannot be hidden) and the choice is remembered between sessions. The “Issue” column shows `#N` as a link that
  opens the GitHub issue in the browser, and is empty if the task has no issue. Every column, “Title”
  included, can be narrowed and widened by dragging the right edge of its header. After saving an edited task,
  the list keeps the selection and its position.
- **Board (Kanban)**: one column per board column, each with its own color, with cards you can drag between
  them. Create, rename, reorder and delete columns from a settings button of this view (tasks left without a
  column are migrated). Each card shows the priority icon, the title, the avatars, the labels and buttons to
  archive and delete the task. A subtask shows above its title a chip with its parent task's name (`↑ Parent`),
  and a task with subtasks shows “Subtasks: x/y” and a capsule per subtask, filled according to its progress (the text changes
  color where it crosses the fill). Clicking the parent chip filters the Board to that task and its subtasks (with “Remove filter”).
  A task that contributes to a Milestone shows it with an amber diamond. While dragging, the card itself
  follows the pointer, and a colored line marks where it will land: before or after the card it is dropped on
  (depending on whether the pointer is in its upper or lower half), or at the end of the column when dropped on
  a gap or on an empty column. The position is kept and it is the same order the List and the Gantt use
  (reordering on the Board also reorders sibling tasks there). All columns are as wide as the widest one, empty ones included, and show their description. While dragging a card, the board and the
columns scroll by themselves near their edges; with no card held, pressing and dragging the background scrolls the board horizontally.
On the right of each card, the avatar, archive and delete sit in a vertical column, leaving the whole width to the title. A task in a
“Duplicate” column asks for the original issue when dropped. One column can be marked as the “completed” one (see *Completed column*
  below).
- **Gantt**: a task tree synchronized in scroll with the bars (split in a draggable `Gtk.Paned`, tree columns
  resizable separately). It includes:
  - Bars with progress fill and dependency arrows (Bézier curve). Milestones show as “to be achieved”: a hollow amber diamond on
    the date ruler (filled when reached; the tooltip gives title and status) with a dashed goal line crossing every row;
    double-clicking the diamond edits it, and “New milestone” creates another.
  - Dragging a bar moves its start; dragging its right edge changes the duration, always snapped to the day,
    with a live preview.
  - When a task with subtasks is moved or resized, they follow it or are trimmed in cascade at any depth; a
    subtask never leaves its parent's range. The same rule applies when saving the task dialog and when syncing
    with GitHub.
  - Choosing a task in the tree scrolls the calendar to its bar if it is not fully visible. Reloading the rows keeps
    the vertical position.
  - Dependent tasks shift in cascade so they do not overlap.
  - A vertical line for today, zoom with the buttons or Ctrl+mouse wheel.
  - The deadline is marked with a dashed slack line and a flag whose color indicates urgency (overdue,
    planning exceeded or with margin).
  - The Priority and Labels columns of the tree are hidden by default and are enabled from the visible
    columns menu, next to the rest.
  - Two-level date ruler by scale: Daily, the month on top and each day below (“Tue 24”); Weekly and Monthly,
    the month on top and each Monday below; Quarterly and Annual, the year on top and each month below. The
    month or year label follows the visible left edge, alternate months get a soft tint (also on the canvas),
    the grid lines follow the ruler's rhythm and the current day is marked with a red “Today” pill. It is the
    same ruler that Usage uses.
  - The canvas covers at least six months on each side of today, so you can walk the calendar back and forth
    even if the tasks are recent. When opening a project, and with the “Today” button, the axis is centered
    on the current day. Besides the wheel and the horizontal scroll bar, you can **drag the background or the
    ruler with the mouse** to move between dates; if you start dragging on a bar, it is the task that moves.
  - On wide scales (Weekly and up) small bars, 8 px at minimum, carry their title on the right, after the
    deadline flag if there is one. Hovering a bar shows a tooltip with the title, the dates and duration, the
    completed percentage and the assignees.
  - Double click or context menu (right button) to edit/archive/delete a task, also available in List and
    Board.
- **Resources**: four categories (People, Equipment, Media and Places), each with its own filter; the view opens on People.
  - Each person is a full-width **business card** with a gradient outline in the color of their avatar: avatar,
    name, role, email and phone (a missing one reads “No role”, “No email”…) and, below, three tables (Equipment,
    Media and Places) with all the data of each item. Every row has a pencil to edit it and a trash can to delete it;
    the “+” of a section adds an existing one (with suggestions) or creates a new one and opens its form. The header
    has edit, delete and fold; the button next to the filters folds or unfolds every card (the state is remembered
    while the application is open; folded, the card keeps the summary “N equipment · N media · N places”).
  - **Equipment** (hardware): type, brand, model, serial number, purchase date, warranty until, status and notes.
    **Media** (licenses and access): type, provider, identifier, expiry, cost and notes. **Places**: type (office,
    remote, coworking…), address and notes. Each one is edited with its own form, which includes “Assigned to”. An
    item belongs to at most one person; a person can have several. The Equipment, Media and Places filters show them
    in a table with the columns of their type.
  - Avatar: color, local image or **Fetch data from GitHub**, which fills in the full name, public email and avatar
    of the GitHub user (the one set on the person or, if none, their name; it uses the connected GitHub account).
    A person's pencil opens name, GitHub user, role, email, phone and global scope.
  - Deleting a resource asks for confirmation and says how many tasks it leaves unassigned and, for a person, how
    many pieces of equipment, media and places become free.
- **Resource usage**: occupancy over time per person (equipment, media and places do not count); days above 100 % dedication are marked in red. If a
  person is already assigned on an ancestor, the child task does not add its load again. Bars also carry the
  slack line and the deadline flag, with the same colors and tooltip as in the Gantt, and the date ruler is
  the same as the Gantt's, and so are the centering on today (“Today”), the background drag, the labels outside
  small bars and the bar tooltip.
  - Each person has a **header** with their name, their peak load and their load for each day, and an arrow
    to fold or unfold their tasks (they start unfolded in a project's view and folded in the global Usage).
    People without dated tasks have no arrow.
  - Load uses a single three-color scale —green low (below 70 %), blue normal, red overload (above
    100 %)—, the same in the top team strip and in each person's background; the legend is made of colored
    squares with their label.
  - A summary line says how many people are overloaded and how many days of team overload there are, in total
    and in the current month.
  - The search box filters people by name (the team strip keeps counting everyone).
  - Clicking a row in the left panel keeps it highlighted and scrolls the calendar to its bar (for a person, the
    first one). The “Today”, zoom and scale buttons clear the highlight. It also works in global Usage.
  - A click on a bar opens the task directly, as in the Gantt; dedication is edited in its dialog.
  - The people panel is resized by dragging its divider and remembers its width; until adjusted, it starts
    wide enough to read the longest name.
- **Reports**: a summary at the top (tasks, completed and average progress), the “Include archived” box and five tabs:
  - **Summary**: General status (overall progress, not started, in progress, completed, overdue and average progress) and Time risk
    (red alerts, planning exceeded, due in 7 days, active resources and unassigned tasks).
  - **Workflow**: Tasks by status (bars or pie chart, your choice), **Work rhythm** (heat map of daily activity; see
    [Work rhythm](#work-rhythm)), Average time per column and Accumulation per column (CFD).
  - **Planning**: Progress rate (burndown or burnup, with its deviation from the ideal), Planning deviation, Planned versus actual
    dates and Critical path (the chain of dependencies and a 7-day timeline centered on the first critical event).
  - **Team**: Distribution by person (tasks and average progress), Tasks by type and person (done in 30 days or open) and Results and
    risk per person (done in 30 days, on time, stalled, urgent and overdue). Only people count, and they are named by
    their GitHub user when they have one (otherwise by name).
  - **Audit**: which management user made each change (see [Users and audit](#users-and-audit)).
- **Documentation**: the project's own documentation (see
  [Project documentation](#project-documentation)).

## Work rhythm

This is the Reports panel that shows, as a heat map, how much work was done each day in the project. Each cell is
a day; the hotter its color, the more recorded activity that day had compared with the most active day in the
project's history (green, blue, yellow, orange and red; gray with an outline when there was none). The selector at
the top right switches between two views:

- **Annual**: one cell per day of the current year (24 columns × 16 rows, left to right and top to bottom from
  January 1st).
- **Monthly**: one cell per day of the current month (7 columns × 5 rows, from day 1).

Activity comes from the tasks' history: every recorded change adds a weight to the day it happened, and the
changes to the most important things (column, actual end date) weigh more than the minor ones. The exact weights,
and what counts and what does not, are in [Technical specifications](en-01-3-technical-specifications#work-rhythm-activity-and-weights).
The panel is recomputed every time the project view refreshes (when saving a task, dragging on the Board or the
Gantt, or syncing with GitHub). At the bottom, a legend of the color scale and the total recorded activity.

## Users and audit

Whoever uses the application is a **management user** (different from a resource, who is whoever works on the tasks). It is global,
and the first one is created by itself with the name of the system session. Every change saved on a task is signed in the history
with the active user. The **Audit** tab of Reports lets you choose the active user, create (“New…”), rename and delete users (their
changes become “No author”), “Attribute changes without author” (signs with the active user the project's earlier changes that have
none), and shows the changes per user and the **Change log** (date, user, task, change and detail), filterable by user or by “No author”. Column changes show the column names, even if the column was deleted
later (“(deleted column)” on older events).

## Global view

A separate view, with a **Gantt | Usage** switcher, works with several projects at once, chosen with checkboxes.

- **Global Gantt**: overlays the ticked projects in a single chart, to spot overlaps between them without
  entering each one.
- The “projects to add up” list of global Usage has its own scrollbar.
- **Global Usage**: adds up each person's occupancy across all the ticked projects, to see their real load even
  if they are registered per project. People are grouped by name (case-insensitive) and, if they coincide on a
  task, it counts once. Each task shows its project in the side panel, and people start folded.

## Project documentation

Each project has its own documentation, written and edited inside the application (it does not read external
files or local paths). It is organized in five sections, each with its icon:

- **Overview**: its “Project context” subsection fills itself with the files of the GitHub repository (README, Code of conduct,
  Contributing, License and Security) every time it syncs; GitHub wins, so a note that differs is overwritten and its earlier version
  stays in “Versions”. A README's HTML is converted to Markdown and badges and logos are shown as images (HTTPS only, with a disk cache).
- **Architecture**, **Specifications** and **Technical decisions** have editable subsections. A new project comes with these:
  Architecture (Design and structure, Stack and packaging, Quality and delivery, and Diagrams, the latter for diagrams),
  Specifications (Data model, User data, Interface, Integrations and Features) and Technical decisions (General). The section's “+”
  button adds a subsection, to be chosen between **Notes** and **Diagrams**, with an icon picker; a subsection is renamed, changes
  icon and is deleted (with all its content) from its header. Each predefined subsection has its own symbolic icon,
  different from its section's and from the others'; the picker offers a grid of theme icons and “Default” restores
  the generic one for its type. In Overview, notes called “Licencia”, “License”, “Licence” or “COPYING” show a scale.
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
- **Milestones**: a **Milestone** is a checkpoint with a target date, a GitHub Milestone; it is not a task (it has no column,
  resources, duration or issue). One card per milestone, with its date, status (Pending, Overdue or Completed), the average progress of
  the tasks that contribute to it (weighted by their duration) and a progress bar. Clicking it unfolds those tasks and their subtasks;
  “Add tasks…” (checkboxes to tick several), ✕ to remove and ▾/▸ to fold. “New milestone” and each card's pencil open the milestone's
  dialog (title, target date, description and “Achieved”: it is also considered achieved when all its tasks are complete).
- **Roadmap**: fishbone timeline: the project's name on the left and, alternating above and below, the milestones
  (in amber) and the dated first-level tasks, in chronological order; completed ones look dimmed. A “Today” mark separates the
  past (dimmer) from the future.

## Task dialog

Creating and editing a task is done in a normal window (neither modal nor tied to the main one, so it can be
maximized) with tabs:

- **General**: title, description, parent task, column, priority, type (work, bug or feature, with an icon), milestone and labels. The description is written in
  Markdown with a formatting bar (bold, italic, strikethrough, code, link, heading, lists, task list and
  quote) and can be switched to a rendered preview. Pressing Enter on a list, numbered list, task list or quote line
  starts the next line with its prefix (numbering continues and checkboxes start unchecked); Enter on an empty
  item removes the prefix and ends the list, and Shift+Enter breaks the line without a prefix. The line
  buttons (heading, lists, quote) are toggles: pressing them again removes the prefix, the numbered list
  included. The parent task is chosen from a searchable list that
  shows the hierarchy with the same connectors as the List; the search looks anywhere in the title.
- **Dates and progress**: start, planned end (“Planned”), deadline (“Deadline”), duration in days and %
  complete. Each date is chosen in a calendar with shortcuts (Today, Tomorrow, Next week —the following
  Monday— and No date) that apply and close at once; the day marked in the calendar is confirmed with
  “Apply”. Duration, start and end stay consistent: changing the duration moves the end, changing the end
  recomputes the duration and changing the start shifts the end keeping the duration. The percentage is set
  with a slider and 0/25/50/75/100 % buttons. The planned end is the last day, inclusive (from the 11th to the 15th is 5 days), as the tooltip of those
  fields explains. “Planned (initial)” stores the baseline planning the first time it is saved and stays locked
  until you tick “Unlock editing”. “Actual end” fills itself: on reaching 100 % (with the slider, the buttons or
  by moving to the completed column) it takes today's date if it was empty, and it is cleared when going below
  100 %; a date set by hand is respected while the task stays complete.
- **Assignments**: assigned people with their dedication (slider and 0/25/50/75/100 % buttons). Autocompletion only
  offers people, not equipment, media or places.
- **Dependencies**: a searchable list with hierarchy; a dependency that would create a cycle is rejected.
  Completing a task (100 % or the completed column, in the dialog or by dragging on the Board) when some
  dependency is not at 100 % opens a warning that names them with their percentage and offers “Cancel” or
  “Complete anyway”.
- **Comments** (only when editing an already saved task).
- **History** (only when editing): the task's recorded changes, newest first, each with its date and, when a value
  changes, “before → after”. It is the source of the [Work rhythm](#work-rhythm) in Reports.

Validation errors mark the specific field in red and take you to its tab. Closing with unsaved changes asks
for confirmation. When creating there is a “Save and create another” button, and when editing, “Archive” and
“Delete” (with confirmation).

## Labels and priority

- **Priority**: no priority, low, medium, high or urgent, with its own icon per level (red double chevron, orange
  bars and blue chevron). It shows on Board cards, in the dialog selector and in a column of the List and the
  Gantt.
- **Labels**: per project, with a name (case-insensitive) and a color. In the dialog they are added with a
  field with suggestions; if they do not exist they are created with a stable color derived from the name.
  They show as colored “chips” on the Board and in a column of the List and the Gantt.
- **Project labels** (button of the project bar): create, rename, change the color (GTK color selector), the description (up to 100 characters) and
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

Language (System/Español/English), theme (System/Light/Dark), days of red warning before the deadline, days without
changes for a task to count as stalled (Reports), style of the Gantt summary task bar and the GitHub Personal Access Token. Settings are stored in
`~/.config/gnomilestone/settings.json`; language and theme apply on restart.
