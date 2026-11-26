# Version history

This is a summary. The full detail is in the repository's
[`CHANGELOG.md`](https://github.com/seguidodoblado/gnomilestone/blob/main/CHANGELOG.md).

## 0.3.0 (2026-11-26)

GitHub sync window with its templates, multi-provider groundwork (one connection per project, schema 48), navigation
from the left panel in Gantt and Usage, subtasks limited to their parent's dates and scroll fixes.

## Development by date

The first release is v0.1.0 (2026-11-15); what came after is listed under `[Unreleased]` in the CHANGELOG. Development, by date:

- **2026-11-06**: first working version with projects, Gantt, Board, Resources and internationalization.
- **2026-11-07**: deadlines and due dates, completed filter, GitHub synchronization, Reports view and
  bilingual documentation.
- **2026-11-08**: redesign of the task dialog (tabs, Markdown description, searchable selectors), priority,
  labels, comments, completed column, task archive, deadline flag in Usage, shared date ruler and GitHub
  synchronization of labels, comments, priority, columns and issue deletion (issue #11), and a Reports
  improvement with the distribution by person and the critical path.
- **2026-11-09**: Documentation section in each project (issue #27): navigation tree and search, notes as cards
  with templates, status, subpages, internal links and earlier versions, highlighted code blocks, Mermaid
  flowcharts, a built-in diagram editor and the Blueprint timelines (History, Milestones and Roadmap).
- **2026-11-09 (manual testing of the task dialog, issue #17)**: Enter continues description lists and line buttons are
  toggles; an actual end date that fills itself and a warning when completing with unfinished dependencies; in the
  List, a visible-columns menu, an “Issue” column with a link and the column's color dot; on the Board, a drag icon,
  a target line, ordering by dragging and the parent-child relation; a name filter in the project panel; and a fix
  for a duplicate issue when editing a just-created task.
- **2026-11-10**: improvements to Reports (#55, #58), to the List view (dependencies marked with an icon, #19) and to board
  synchronization, and “Project context” in the documentation: it fills itself with the GitHub repository's files (README, code
  of conduct, contributing, license and security) and notes are shown as an A4-style page.
- **2026-11-11**: each project's progress (bar and percentage) in the side panel (#63), subtasks and milestones on the Board
  (#64) and fixes to GitHub's default status and to the project edit window (#62, #68).
- **2026-11-12**: native GitHub issue fields (priority with an “Urgent” level, Start/Target dates and sub-issues), **Milestones** as
  their own entity tied to GitHub Milestones (migration with a prior copy of the database), folding of parent tasks in the List and
  subtask capsules on the Board (#69); and Reports rebuilt in five tabs (Summary, Workflow, Planning, Team and Audit),
  **management users** who sign the changes and **task types** (work, bug and feature) linked to GitHub's issue types (#71).
- **2026-11-13 (resources, issue #16)**: a business card for each person with their Equipment, Media and Places in
  editable tables (foldable, with a gradient outline in the color of the avatar), a form specific to each type
  (hardware, licenses and access, addresses), the person-item relation, role, phone and GitHub user, “Fetch data
  from GitHub” (name, public email and avatar), confirmation before deleting, and Usage and Reports for people only.
- **2026-11-15 (board and label synchronization, #78)**: labels have a description and all of the repository's are
  pulled; when synchronizing a local project with a Project v2 tasks keep their column (with a window that asks where
  the tasks of columns with no equivalent go); assignees are sent by their GitHub user; each Documentation subsection
  has its own icon (and the license, a scale); Reports name people by their GitHub user and the history keeps column
  names. Fixes: the refresh after dropping tasks or deleting columns with tasks is deferred to avoid unexpected closes, and the
  existing item is reused when GitHub warns “Content already exists” when adding an issue to the Project.
- **2026-11-24 (GitHub synchronization study, #60)**: the Sync button pushes before pulling and reports failed pushes (with a
  floating notice for standalone ones); the global Gantt sends its moves; assignees are merged three-way; tasks whose issue was
  deleted on GitHub are archived; a task's fields are merged per field; and sub-issues and “blocked by” dependencies are
  pulled and pushed. Syncing the progress % was ruled out (Projects has no field of its own). Schema 45.
  Fixes: the Gantt and Usage views center on today when opened even if the canvas has no final width yet, and the CI
  no longer breaks with new `ruff` versions (pinned to the 0.17 series).
- **2026-11-25 (GitHub issue statuses, aggregate progress and Board improvements)**: each column can be linked to a GitHub issue status
  (Backlog, Todo, In progress, In review, Done, Not planned and Duplicate) and the push sends it with `setIssueStatus`; tasks in “Not planned”
  or “Duplicate” are left out of the progress and “Duplicate” asks for the original issue; a task with subtasks shows the aggregate progress of
  its leaves in every view, and the parent completes and reopens itself. The “Column” field becomes “Status”, and types and priorities use
  GitHub's names. Board: autoscroll while dragging, equal column widths, horizontal scrolling by dragging the background, and avatar, archive
  and delete in a column on the right of the card. Schema 47. Fixes: retries on GitHub 502, 503 and 504, “redacted” items ignored and the
  “No Status” column no longer sent.
