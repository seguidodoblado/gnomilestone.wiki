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

## List

The `⋯` button next to the filter chooses the visible columns (the choice is remembered); turn on “Issue” to get a
link to each task's GitHub issue, and drag the edge of a header to change a column's width.

## Board and completed column

Drag the cards between columns, or within a column to order them: a colored line marks where the card will land. In the Board's gear you can create, rename, reorder and delete columns, and
mark with ✓ the one that is “completed”: tasks that enter it go to 100 %. If the board has more columns than fit, drag the background (with no task held) to move horizontally.

If you complete a task that depends on unfinished ones (at 100 %, from the dialog or by dragging it to the completed
column), a warning shows them and lets you cancel or complete anyway.

## Labels and priority

Add labels by typing in the task dialog's field; the label button of the project bar opens the label
management (rename, change color and description, delete). Priority is chosen in the task dialog and shows on the Board, the
List and the Gantt.

## Archiving and recovering

Archive a task from its context menu, the Board card or the dialog; “Archive completed…” (archive menu of the
bar) archives complete branches at 100 % in one go. To recover them, open “Archived tasks…” and press
**Unarchive**.

## Managing resources

1. In **Resources** open the People filter and add a person with the field at the top; their card is their business card.
2. With the card's pencil fill in role, email and phone. With the avatar you can pick a color or an image, or press **Fetch data from GitHub** to fill in the name, public email and avatar of their GitHub user.
3. In the Equipment, Media and Places sections of the card, the **+** adds an existing one or creates a new one and opens its form; each row's pencil edits it and the trash can deletes it (it asks for confirmation).
4. Fold the cards with the arrow in their header, or all at once with the button next to the filters.

## Seeing the work rhythm

Open **Reports** and look at the “Work rhythm” panel (bottom right): a heat map of each day's activity, with an
Annual/Monthly selector; the hotter the color, the more activity. What counts as activity and how much each kind
of change weighs is in [Technical specifications](en-01-3-technical-specifications).

## Milestones

1. Press **New milestone** (in the Gantt or in Blueprint › Milestones), give it a title and a target date and save.
2. Assign tasks: “Milestone” on the General tab of the task dialog, “Assign to milestone” in the context menu of the List and the
   Gantt, or “Add tasks…” on the milestone's card.
3. A milestone is considered achieved when all its tasks are complete, or if you mark it by hand. With a linked repository, it syncs
   with its GitHub Milestone.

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
5. **Blueprint** (History, Milestones and Roadmap) fills itself from the tasks and Milestones: create a Milestone with “New milestone”
   (or pull it as a GitHub Milestone) and assign tasks to it with the “Milestone” selector of the task dialog or the context menu to see
   its progress in Milestones and Roadmap.

## Syncing with GitHub

1. Set the token (see [Installation and setup](en-01-4-installation-and-setup)).
2. Link the project with a repository and, if you wish, a GitHub Project from the GitHub button (“Sync” window). There you can also apply GitHub's status workflow and default
   labels.
3. Press **Sync**. It first sends what you have pending locally and then pulls GitHub's data. When it finishes, a dialog
   reports errors, the tasks that could not be sent, the fields that changed at once locally and on GitHub (your version is
   kept) and the tasks archived because their issue was deleted on GitHub.

If the project was local, GitHub's board replaces yours, but your tasks keep their column: they move to the GitHub column
of the same option or name and, if one of your columns with tasks does not exist there, a window asks which GitHub column
they go to. For GitHub to assign you the tasks, the person needs their “GitHub user”.

Changes you make afterwards to a linked task (including labels and comments) are sent in the background when
you save them (also when moving a bar in the project or the global Gantt). If one fails, a floating notice appears and the task
stays pending: it is resent when you press **Sync**.
