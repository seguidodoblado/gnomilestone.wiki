# Glossary

**Archive**
: To remove a task (with its subtasks) from all views without deleting it. It is recovered from “Archived
tasks…”.

**Blueprint**
: Section of the documentation whose subsections (History, Milestones and Roadmap) are computed from the tasks.

**Column (board)**
: The state of a task on the Board (`estado_tablero`). It is configurable per project and synchronized with
the “Status” field of a GitHub Project.

**Completed column**
: The column marked with ✓: entering it takes the task to 100 % and leaving it undoes that.

**Deadline**
: A task's deadline date; it is marked with a flag in the Gantt and in Usage.

**Dedication**
: The percentage of their time that a person spends on a task. The Usage view adds up dedication per day.

**History (of a task)**
: A task's recorded changes (column, progress, dates…), with their date. It feeds the dialog's “History” tab and the Work rhythm.

**Internal link**
: Link inside a note to another note, a diagram or a task: `[[Title]]` or `#27` (GitHub issue).

**Label**
: A colored mark of a project that is assigned to tasks and synchronized with GitHub's labels.

**Mermaid**
: Text language to describe diagrams. Flowcharts (`graph`/`flowchart`) in a ```` ```mermaid ```` block are drawn.

**Milestone**
: A checkpoint with a target date (a GitHub Milestone). It is not a task: the tasks that contribute to it point to it and its progress comes from them.

**Management user**
: Whoever uses the application (not to be confused with a resource); signs the history's changes.

**Note**
: A project's documentation page, in Markdown. It can have a status, earlier versions and subpages.

**Overdue (vencimiento)**
: The state of an unfinished task whose deadline is near or past (red) or whose planned end has passed
(orange).

**Planned**
: A task's planned end, the last day inclusive.

**Priority**
: A task's level: no priority, low, medium, high or urgent.

**Project v2 / Status / Priority**
: GitHub's project, its columns field and its priority field, with which the board and the priority are
synchronized.

**Pull / Push**
: Bringing changes from GitHub to GnoMilestone and sending changes from GnoMilestone to GitHub.

**Resource**
: A person, piece of equipment, medium or place. People are assigned to tasks; equipment (hardware), media (licenses and access) and places belong to a person.

**Business card**
: A person's card in Resources, with their contact details and the tables of their equipment, media and places.

**Subpage**
: A note that hangs from another one in the same subsection.

**Subsection**
: A part of a documentation section (for example, “Flows” in Architecture). It is for notes or for diagrams.

**Sync conflict**
: A task or comment with local changes not yet sent when pulling; it is not overwritten and a warning is
shown.

**Template**
: Text to start a note with: blank or, depending on the section, ADR technical decision, specification or component.

**Version (of a note)**
: Earlier state of a note or a diagram, kept when it is overwritten with “Save” (up to 50).

**Weight (of an event)**
: What a history change contributes to its day's activity in the Work rhythm: 3 column and actual end, 2 progress and planning, 1 creation, start and deadline.

**Work rhythm**
: A Reports panel with a heat map of each day's activity, computed with the weights of the history changes.
