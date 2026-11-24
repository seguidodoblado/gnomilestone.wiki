# Troubleshooting

## “No GitHub credentials configured”

There is no token. Sign in with `gh auth login` or type a Personal Access Token in **Preferences**.

## Authentication errors (HTTP 401 or 403) when syncing

The token exists but lacks permissions. To sync tasks, comments, labels and columns it needs to read and write
issues and projects (with a classic token, `repo` and `project`; with a fine-grained one, “Issues” and
“Projects” with read and write). The body of GitHub's error says which resource failed.

## “was edited locally after the last sync: GitHub changes were not pulled”

It is a conflict warning, not an error: the task (or a comment) has local changes not yet sent and the pull
does not overwrite them. The local version is sent on the next save or sync. If the warning names fields (“title changed
both locally and on GitHub; the local version is kept”), the other fields were merged and only those keep your value.

## “Could not send task … to GitHub; it is still pending”

The push failed (network, permissions, rate limit…) and the task stays pending: it is retried when you press **Sync**. If
it repeats, read the error in the dialog. A single “GitHub token invalid or expired (HTTP 401)” notice means the token must be
checked in Preferences.

## A task shows up archived after syncing

Its issue no longer exists on GitHub (it was deleted there): GnoMilestone archives it instead of leaving it orphaned. You can
recover it from “Archived tasks…” if you want to keep it.

## I deleted a task and the issue is still open on GitHub

Deleting an issue requires being a repository administrator. Without that permission, GnoMilestone closes it
as “not planned”. The task is not brought back when syncing.

## After changing columns, some tasks lose their column on GitHub

GitHub regenerates the “Status” field options and leaves the items without a value; GnoMilestone restores
them when the push ends, which may take a few seconds. Renames made directly on GitHub are not pulled to
local.

## A label does not exist on GitHub

Renaming or deleting it is not an error (there is nothing to change there) and changing its color creates it
in the repository.

## The application hangs

From another terminal, `kill -USR1 $(pgrep -f gnomilestone.app)` dumps the Python stack of all threads in the
terminal it was started from, without closing it. Attach that output when opening an issue.

## A Mermaid diagram is shown as code

Only flowcharts (`graph` or `flowchart`) are drawn; other Mermaid types (sequence, classes…) are shown as code
with a notice. If it is a flowchart, check that the first line is `graph TD` (or `LR`, `BT`, `RL`) or
`flowchart TD`.

## GTK warnings appear in the terminal and I want to know what causes them

Start the application with `GNOMILESTONE_DEBUG=1`: every GTK warning is printed with the Python stack at that
moment. Attach it when opening an issue. (IBus warnings such as “Type 'h' is not supported” come from the
system's input method, not from the application.)

## “Fetch data from GitHub” does not find the person

The button on a person's avatar queries the profile of the GitHub user set in “GitHub user” or, if empty, the person's name; if
that user does not exist, or there is no session or token, a warning gives the reason. Type the exact user in the person's edit
window and try again.

## I want to go back to an earlier version

Database migrations cannot be undone: restore the copy of `~/.local/share/gnomilestone/gnomilestone.db` you
made before upgrading. When migrating Milestones (from tasks to their own entity), the application also saves a copy next to the
database: `gnomilestone.db.copia-antes-de-hitos`.
