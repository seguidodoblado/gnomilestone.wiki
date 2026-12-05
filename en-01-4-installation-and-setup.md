# Installation and setup

## Installation

GnoMilestone is distributed as a `.deb` package, built with `build-deb.sh` (requires `dpkg-dev`):

```sh
./build-deb.sh
sudo dpkg -i ../gnomilestone_*.deb
```

The package declares `python3`, `python3-gi`, `python3-gi-cairo`, `gir1.2-gtk-4.0 (>= 4.10)` and `python3-pygments` as
dependencies. To start it:

```sh
gnomilestone
```

## From source

Requires Python 3.11+, PyGObject and the system's GTK 4, and optionally Pygments (`python3-pygments`, to
highlight code blocks); the virtual environment is created with `--system-site-packages` to see them.

```sh
python3 -m venv --system-site-packages .venv
.venv/bin/pip install -e ".[dev]"
.venv/bin/ruff check .
.venv/bin/pytest -q
sh i18n-compile.sh   # builds the .mo catalogs before running the app or the i18n tests
PYTHONPATH=src python3 -m gnomilestone.app
```

`pytest` includes the interface tests (`tests/test_gui.py`), which drive the real window in a process without network and isolated from
your session; they need `xvfb`, `xauth` and `dbus` and are skipped if anything is missing.

## Data and settings

- Database: `~/.local/share/gnomilestone/gnomilestone.db` (created on first start and migrated when opened,
  with no way back: copy it before upgrading).
- Settings: `~/.config/gnomilestone/settings.json`.

## Language and theme

From **Preferences** (header menu) you choose the language (System/Español/English) and the theme
(System/Light/Dark). Settings are saved in `~/.config/gnomilestone/settings.json` and apply when the
application restarts; the “System” option follows the desktop language or the `$LANGUAGE` variable.

## GitHub integration

A project can be linked to a repository (and optionally to a GitHub Project) from its linking dialog.

The GitHub token is taken from the Personal Access Token you enter in **Preferences** or, if there is none,
from the GitHub CLI session (`gh auth login`). To sync tasks, comments, labels and columns it needs read and
write permissions on the repository's issues and projects (with a classic token, `repo` and `project`).
Deleting an issue requires being a repository administrator; without that permission the issue is closed as
“not planned”.

## Contributing

Before a major change, open an issue to discuss the proposal. Pull requests must include the corresponding
tests and keep the project's conventions (see `CONTRIBUTING.md` in the repository).
