# Desarrollo

Requiere Python 3.11+, PyGObject y GTK4 del sistema (el entorno virtual se crea con
`--system-site-packages` para verlos).

```sh
python3 -m venv --system-site-packages .venv
.venv/bin/pip install -e ".[dev]"
.venv/bin/ruff check .
.venv/bin/pytest -q
sh i18n-compile.sh   # genera los catálogos .mo antes de ejecutar la app o los tests de i18n
python3 -m gnomilestone.app
```

## Pruebas y calidad

- `pytest` (`tests/`), con `pythonpath = ["src"]` fijado en `pyproject.toml`.
- `ruff` (configuración en `pyproject.toml`; `line-length = 100`, `target-version =
  "py311"`). Algunos módulos del Gantt tienen una excepción a `DTZ011` documentada en
  el propio `pyproject.toml`: trabajan con fechas de calendario locales, no con
  instantes UTC.
- `lintian`, sobre el `.deb` generado por `build-deb.sh`.

## Integración y despliegue continuos

- **CI** (`.github/workflows/ci.yml`): en cada push a `main`, en cada pull request, a
  mano y como workflow reutilizable desde CD. Instala las dependencias del sistema
  (PyGObject, GTK4, `gettext`, `xvfb`), ejecuta `ruff`, compila las traducciones y
  corre `pytest`.
- **CD** (`.github/workflows/cd.yml`): al subir una etiqueta `vX.Y.Z`, ejecuta el CI
  sobre ese commit y, solo si pasa, deja en GitHub una release en borrador con el
  mismo `.deb` que construyó el CI.

## Internacionalización

`gettext` sobre `po/` (catálogo `en.po`, plantilla `gnomilestone.pot`). Los scripts
`i18n-extract.sh` e `i18n-compile.sh` extraen las cadenas y compilan los `.mo`
respectivamente; el empaquetado los compila automáticamente. El selector de idioma de
Preferencias cubre Sistema/Español/English.

## Empaquetado Debian

`debian/` sigue el estándar del resto de proyectos del autor: `control`, `rules`,
`copyright`, `postinst`, el lanzador `gnomilestone-launcher`, el icono de la
aplicación y páginas de manual en español e inglés (`gnomilestone.1` /
`gnomilestone.es.1`). `build-deb.sh` construye el paquete y lo valida con `lintian`.

## Contribuir

Antes de un cambio importante, abre una issue para discutir la propuesta. Las pull
requests deben incluir las pruebas correspondientes y mantener las convenciones del
proyecto (ver `CONTRIBUTING.md` en el repositorio).
