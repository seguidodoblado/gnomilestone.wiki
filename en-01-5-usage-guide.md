# Usage guide

## Starting a project

1. Create a project with the **+** button of the side panel and pick it in the list.
2. Press **New task**, fill in the title, dates and, if you wish, column, priority, labels and assigned
   people, and save. With “Save and create another” you can add several in a row.
3. Switch between List, Board, Gantt, Resources, Usage, Reports and Documentation with the icon rail on the left.

## Working with the Gantt

- Drag a bar to move it and its right edge to change the duration; subtasks and dependent tasks adjust in
  cascade.
- With the zoom buttons, Ctrl+wheel or the scale buttons (Daily, Weekly, Monthly, Quarterly, Annual) you
  change the scale; Quarterly and Annual mark months.
- Double click a bar or a row, or right click, to edit, archive or delete the task.

## Board and completed column

Drag the cards between columns. In the Board's gear you can create, rename, reorder and delete columns, and
mark with ✓ the one that is “completed”: tasks that enter it go to 100 %.

## Labels and priority

Add labels by typing in the task dialog's field; the label button of the project bar opens the label
management (rename, change color, delete). Priority is chosen in the task dialog and shows on the Board, the
List and the Gantt.

## Archiving and recovering

Archive a task from its context menu, the Board card or the dialog; “Archive completed…” (archive menu of the
bar) archives complete branches at 100 % in one go. To recover them, open “Archived tasks…” and press
**Unarchive**.

## Documenting a project

1. Open **Documentation** in the rail and pick a subsection in the tree on the left (for example, Architecture ›
   Overview).
2. Press **New note**, choose a blank note or a template, write the title and the content in Markdown and save
   with **Save**. Double-click a card to edit it; the expand button in its corner opens the whole note.
3. Link notes, diagrams and tasks with `[[Title]]` and `#27`, and put code between fences with its language
   (```` ```python ````). A flowchart can be written as ```` ```mermaid ```` or drawn in a **Diagrams**
   subsection (for example, Flows).
4. To organize, use **Subpages** on a card or change a note's “Parent page”; to recover an earlier text, use
   **Versions** in the editing window.
5. **Blueprint** (History, Milestones and Roadmap) fills itself from the tasks: mark tasks as milestones and give
   them a date to see them in Milestones and Roadmap.

## Syncing with GitHub

1. Set the token (see [Installation and setup](en-01-4-installation-and-setup)).
2. Link the project with a repository and, if you wish, a GitHub Project from the GitHub button.
3. Press **Sync**. When it finishes, a dialog reports errors and the tasks that were not updated because they
   had been edited locally after the last sync.

Changes you make afterwards to a linked task (including labels and comments) are sent in the background when
you save them.
