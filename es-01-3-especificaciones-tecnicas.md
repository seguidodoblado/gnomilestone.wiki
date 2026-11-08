# Especificaciones técnicas

## Pila

- Python 3.11+ con GTK 4 (≥ 4.10) y PyGObject (≥ 3.46), la única dependencia de Python en ejecución
- Persistencia en SQLite (`~/.local/share/gnomilestone/gnomilestone.db`), con migraciones por
  `PRAGMA user_version` (versión actual: 17)
- GitHub: API REST y GraphQL con `urllib` (sin librerías de terceros)
- Licencia GPL-3.0 o posterior; el «Acerca de» usa la licencia predefinida de GTK

## Reglas de fechas y duración

- Duración, inicio y final planificado se mantienen coherentes mientras se edita: cambiar la duración mueve el
  final, cambiar el final recalcula la duración y cambiar el inicio desplaza el final conservando la
  duración. Se cuentan días naturales.
- Al guardar, un hito necesita fecha de inicio y se guarda con final igual al inicio y duración 1; el final no
  puede ser anterior al inicio ni existir sin él, y la fecha límite no puede ser anterior al final planificado.
- Un hito oculta el final y la duración.

## Datos

Tablas: `proyecto`, `estado_tablero`, `tarea`, `dependencia`, `recurso`, `asignacion`, `comentario`,
`etiqueta`, `tarea_etiqueta` y `github_descartado`. Las tareas guardan, además de los campos de la vista,
`prioridad` (0 ninguna a 3 alta), `archivada`, `porcentaje_previo` y los identificadores de GitHub
(`github_issue_number`, `github_item_id`, `github_url`). Las columnas del tablero tienen una marca
`es_final`. La migración se aplica sola al abrir la base de datos y no se deshace: conviene copiarla antes de
actualizar.

## Vencimientos

El aviso rojo salta cuando falta el margen configurado (por defecto 1 día) o menos para la fecha límite, y el
naranja cuando ya pasó el final planificado. Las tareas completadas o sin fechas no se marcan.

## Integración con GitHub

Un proyecto se puede vincular, de forma opcional, a un repositorio de GitHub y a un
GitHub Project (v2). La sincronización es bidireccional:

- **Traer (pull)**: importa los issues del repositorio y los campos del Project como
  tareas, actualizando las que ya estén vinculadas por número de issue y creando las
  que falten.
- **Enviar (push)**: al cambiar una tarea vinculada, actualiza su issue en GitHub
  (incluido su estado abierto/cerrado según el % completado); si una tarea no tiene
  issue asociado pero el proyecto sí tiene repositorio, crea uno nuevo.

También se sincronizan:

- **Etiquetas**: se traen con su color; al enviar, las del issue se fusionan a tres
  bandas (lo que GitHub tiene ahora, lo que tenía en el último sync y lo que hay en
  local) para no borrar las que otras personas hayan puesto en GitHub. Las etiquetas
  nuevas se crean en el repositorio. Renombrar, cambiar el color o borrar una etiqueta
  del proyecto se aplica también en el repositorio (borrarla la quita de todos sus
  issues); si la etiqueta aún no existe allí, no es un error.
- **Prioridad**: con el campo de selección «Priority» (o «Prioridad») del Project v2,
  si existe. Reconoce nombres como High/Medium/Low, Alta/Media/Baja y P0/P1/P2; una
  opción que no reconoce no se toca. Quitar la prioridad en local no la quita en GitHub.
- **Comentarios**: se traen los de los issues (nuevos, editados y borrados allí) y los
  escritos en local se publican en el issue; al borrar uno en local se borra también en
  GitHub. Una edición local pendiente de enviar no la pisa un pull: se avisa como
  conflicto y se envía la versión local.
- **Eliminar una tarea**: borra también el issue en GitHub, o lo cierra como «no
  planificado» si no hay permisos de administrador, y quita su item del Project. El
  siguiente pull no la vuelve a traer.
- **Columnas del tablero**: al cerrar el diálogo de columnas tras cambiarlas, sus
  nombres, orden, altas y bajas se envían al campo «Status» del Project v2. GitHub
  regenera los ids de las opciones, así que después se reasocian y se restituye el
  estado de cada item. Los renombrados hechos en GitHub no se traen a local.
- Una sincronización o un envío espera a que termine cualquier otro que esté en curso
  (así no se leen las tareas mientras se reemplazan las columnas), y las lecturas se
  reintentan una vez ante un fallo de red.

Un proyecto sin token de GitHub no sincroniza; ver [Instalación y configuración](es-01-4-instalacion-configuracion).

## Internacionalización

`gettext` sobre `po/` (catálogo `en.po`, plantilla `gnomilestone.pot`). Los scripts
`i18n-extract.sh` e `i18n-compile.sh` extraen las cadenas y compilan los `.mo`
respectivamente; el empaquetado los compila automáticamente. El selector de idioma de
Preferencias cubre Sistema/Español/English.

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

## Empaquetado Debian

`debian/` sigue el estándar del resto de proyectos del autor: `control`, `rules`,
`copyright`, `postinst`, el lanzador `gnomilestone-launcher`, el icono de la
aplicación y páginas de manual en español e inglés (`gnomilestone.1` /
`gnomilestone.es.1`). `build-deb.sh` construye el paquete y lo valida con `lintian`.
