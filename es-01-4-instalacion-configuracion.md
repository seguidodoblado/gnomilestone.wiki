# Instalación y configuración

## Instalación

GnoMilestone se distribuye como paquete `.deb`, generado con `build-deb.sh` (requiere `dpkg-dev`):

```sh
./build-deb.sh
sudo dpkg -i ../gnomilestone_*.deb
```

El paquete declara como dependencias `python3`, `python3-gi`, `python3-gi-cairo`,
`gir1.2-gtk-4.0 (>= 4.10)` y `python3-pygments`. Para arrancarlo:

```sh
gnomilestone
```

## Desde el código fuente

Requiere Python 3.11+, PyGObject y GTK 4 del sistema, y opcionalmente Pygments (`python3-pygments`, para
colorear los bloques de código); el entorno virtual se crea con `--system-site-packages` para verlos.

```sh
python3 -m venv --system-site-packages .venv
.venv/bin/pip install -e ".[dev]"
.venv/bin/ruff check .
.venv/bin/pytest -q
sh i18n-compile.sh   # genera los catálogos .mo antes de ejecutar la app o los tests de i18n
PYTHONPATH=src python3 -m gnomilestone.app
```

`pytest` incluye las pruebas de la interfaz (`tests/test_gui.py`), que recorren la ventana real en un proceso sin red y aislado de la
sesión; necesitan `xvfb`, `xauth` y `dbus` y, si falta algo, se omiten.

## Datos y ajustes

- Base de datos: `~/.local/share/gnomilestone/gnomilestone.db` (se crea sola al primer arranque y se migra al
  abrirla, sin vuelta atrás: haz una copia antes de actualizar).
- Ajustes: `~/.config/gnomilestone/settings.json`.

Desde **Preferencias** (menú de la cabecera) se elige idioma (Sistema/Español/English)
y tema (Sistema/Claro/Oscuro). Los ajustes se guardan en
`~/.config/gnomilestone/settings.json` y se aplican al reiniciar la aplicación; la
opción "Sistema" sigue el idioma del escritorio o la variable `$LANGUAGE`.

## Integración con GitHub

Un proyecto se puede vincular a un repositorio (y opcionalmente a un GitHub Project) desde su diálogo de
vinculación.

El token de GitHub se toma del Personal Access Token que se indique en **Preferencias** o, si no hay ninguno,
de la sesión de la CLI de GitHub (`gh auth login`). Para sincronizar tareas, comentarios, etiquetas y columnas
necesita permisos de lectura y escritura sobre los issues y los proyectos del repositorio (con un token
clásico, `repo` y `project`). Borrar un issue exige ser administrador del repositorio; sin ese permiso el
issue se cierra como «no planificado».

Antes de un cambio importante, abre una issue para discutir la propuesta. Las pull
requests deben incluir las pruebas correspondientes y mantener las convenciones del
proyecto (ver `CONTRIBUTING.md` en el repositorio).
