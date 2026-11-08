# Product description

## What is it?

GnoMilestone is a desktop application for GNOME (GTK 4 + PyGObject, interface in Spanish and English), the
spiritual successor to GNOME Planner, to manage projects: tasks and subtasks with a Gantt chart, a list, a
Kanban board, resources and their usage, progress reports and optional two-way synchronization with GitHub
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

- **Projects and tasks**: create/delete projects, tasks and subtasks with hierarchy, board column, dates,
  duration, % complete, milestones, dependencies (with cycle detection), people assignment with their
  dedication, priority, colored labels and comments.
- **Views of a project**: List, Kanban board, Gantt, Resources, Resource usage and Reports, plus a global
  Gantt that overlays several projects.
- **Due dates**: names in orange or red depending on the planned end and the deadline, with a slack flag in
  the Gantt and in Usage.
- **Completed column and archive**: optional; entering that column completes the task, and tasks that no
  longer matter are archived and can be recovered later.
- **Optional two-way GitHub integration.**
- **Configurable language and theme** (System/Español/English and System/Light/Dark).

See [User interface](en-01-2-user-interface) for the detail of each view.
