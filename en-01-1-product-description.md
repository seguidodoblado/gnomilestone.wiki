# Product description

## What is it?

GnoMilestone is a desktop application for GNOME (GTK 4 + PyGObject, interface in Spanish and English), the
spiritual successor to GNOME Planner, to manage projects: tasks and subtasks with a Gantt chart, a list, a
Kanban board, resources and their usage, progress reports, each project's own documentation and optional two-way synchronization with GitHub
Issues and GitHub Projects. It is for personal use: no server and no account, with all data in a local
SQLite database.

## Target audience

People who plan their own projects (for example, those of their GitHub repositories) and want to see them at
once as a Gantt chart, a list and a board, with assigned people and dates, without depending on a web
service.

## Problem it solves

Planning a project often means jumping between a task list, a timeline and a board. GnoMilestone brings the
idea of GNOME Planner (Gantt, resources and their usage) to a current GTK 4 application and combines it with
list and board views over the same data. If a project is linked to a GitHub repository, it keeps issues,
labels, comments, priority and board columns in sync.

## Main features

- **Projects and tasks**: create and delete projects. Inside each one, create, edit and delete tasks and subtasks
  with:
    - Hierarchy (parent/child, at any depth).
    - Board column (`estado_tablero`), configurable per project.
    - Start and end dates, duration and deadline (`fecha_limite`).
    - Percentage complete, type (work, bug or feature) and the Milestone it contributes to.
    - Dependencies between tasks, with cycle detection.
    - Assignment of people (resources), with suggestions under the field (one click assigns) and on-the-fly
      creation if the name did not exist, and a dedication percentage per person.
    - Priority (none, low, medium, high or urgent) and colored labels (see
      [User interface](en-01-2-user-interface)).
    - Comments per task and archiving of the tasks that no longer matter.
- **Views of a project**: List, Kanban board, Gantt, Resources, Resource usage, Reports and Documentation, plus a
  global view with Gantt and Usage that works with several projects at once.
- **Milestones**: checkpoints with a target date, tied to GitHub Milestones; each task can contribute to one and its progress comes from
  its tasks. They show in the Gantt, in Blueprint and in the Roadmap.
- **Users and audit**: every change is signed with the active management user and is reviewed in the Audit tab of Reports.
- **Resources**: each person is a business card with their equipment (hardware), media (licenses and access) and
  workplaces, in editable tables with the data specific to each type; the profile, name and avatar can be fetched
  from GitHub (see [User interface](en-01-2-user-interface)). Usage and Reports measure people only.
- **Due dates**: names in orange or red depending on the planned end and the deadline, with a slack flag in
  the Gantt and in Usage.
- **Completed column and archive**: optional; entering that column completes the task, and tasks that no
  longer matter are archived and can be recovered later.
- **Project documentation**: Markdown notes (with templates, status, subpages, internal links, highlighted code
  blocks and Mermaid diagrams), diagrams drawn in a built-in editor, and the Blueprint timelines (History,
  Milestones and Roadmap) computed from the tasks, the project context pulled from the GitHub repository; with a navigation tree, search and earlier versions of each
  note.
- **Optional two-way GitHub integration.**
- **Configurable language and theme** (System/Español/English and System/Light/Dark).

See [User interface](en-01-2-user-interface) for the detail of each view.
