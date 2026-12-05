# Especificaciones técnicas

## Pila

- Python 3.11+ con GTK 4 (≥ 4.10) y PyGObject (≥ 3.46); Pygments es opcional (colorea los bloques de código y, sin él, se muestran sin colores)
- Persistencia en SQLite (`~/.local/share/gnomilestone/gnomilestone.db`), con migraciones por
  `PRAGMA user_version` (versión actual: 48)
- GitHub: API REST y GraphQL con `urllib` (sin librerías de terceros)
- Licencia GPL-3.0 o posterior; el «Acerca de» usa la licencia predefinida de GTK

## Reglas de fechas y duración

- Duración, inicio y final planificado se mantienen coherentes mientras se edita: cambiar la duración mueve el
  final, cambiar el final recalcula la duración y cambiar el inicio desplaza el final conservando la
  duración. Se cuentan días naturales.
- Al guardar, el final planificado no puede ser anterior al inicio ni existir sin él, y la fecha límite no puede ser anterior
  al final planificado.

## Hitos

- Un Hito (tabla `hito`) no es una tarea: tiene título, fecha objetivo (`fecha`), descripción, estado `conseguido` y, si
  se sincroniza, el número de su Milestone de GitHub (`github_milestone_number`). No tiene columna, recursos, duración ni issue.
- Las tareas que contribuyen a él lo apuntan con `hito_id`. Su avance es la media del % completado de sus tareas ponderada
  por su duración (mínimo un día); sin tareas es 100 si está conseguido y 0 si no. Está conseguido si se marca a mano o si
  todas sus tareas (y al menos una) están completas.
- Migración de los Hitos antiguos (versión 32): cada tarea «hito» pasa a ser un Hito con su fecha límite (o la de inicio), las
  tareas que la precedían por una dependencia «fin a inicio» y sus subtareas contribuyen a él, y antes se guarda una copia
  de la base junto a ella (`gnomilestone.db.copia-antes-de-hitos`). Se pierden columna, recursos y dependencias salientes.
- GitHub: al enviar, crea o actualiza su Milestone (se cierra al conseguirlo) y mete en él los issues de sus tareas; al
  traer, cada Milestone del repositorio es un Hito local (se empareja por título con uno local sin Milestone). Un issue dentro
  de un Milestone ya no se trae como Hito.

## Tipos de tarea

Una tarea tiene un `tipo`: `trabajo`, `error`, `funcionalidad` o vacío. Corresponden a los tipos de issue que GitHub ofrece por
defecto (Task, Bug y Feature; «Tarea» ya es el nombre de nuestras issues, de ahí «Trabajo»): se envían con el nombre que
GitHub espera, si el repositorio lo tiene, y se traen al sincronizar. Cada tipo tiene un icono propio con forma y color, visible
en el selector del diálogo, en la columna «Tipo» de la Lista y del Gantt y en las tarjetas del Tablero.

Los tipos y las prioridades se muestran con los nombres originales de GitHub en cualquier idioma, para que coincidan con lo que se
ve allí: Task, Bug y Feature, y Low, Medium, High y Urgent. Los valores guardados (`trabajo`, `error`, `funcionalidad`, 0 a 3) no cambian.

## Estados de issue y progreso

Cada columna del tablero puede enlazarse a un **estado de issue** de GitHub (`estado_tablero.estado_issue`, migración 46):
Backlog, Todo, In progress, In review, Done, Not planned o Duplicate. `Store.aplicar_flujo_github` reutiliza las columnas que
ya hacen de alguna (Pendiente, En progreso, Hecho…), crea las que faltan con su descripción y las enlaza; las tareas no
cambian de columna. Se lanza desde la ventana de sincronización, que después envía las columnas al Status del Project (`push_columnas`).

- **Una conexión por proyecto:** `proyecto.proveedor` (migración 48, `github` por defecto); los proveedores y sus
  plantillas son datos de `proveedores.py`, y los campos `github_*` guardan el vínculo.
- **El padre manda:** `Store.limitar_a_padre`, `limitar_descendientes` y `limitar_proyecto_a_jerarquia` recortan las
  subtareas al rango de su padre en el diálogo de tarea y al sincronizar.

- **Envío:** al enviar una tarea con issue, GitHub recibe el estado que le corresponde (`setIssueStatus`), que además abre o
  cierra el issue. Una columna enlazada manda sobre las reglas por nombre y por progreso; si ya tiene ese estado no se pide de nuevo
  y, si el repositorio no ofrece estados, el resto del envío sigue igual.
- **Descartadas:** las tareas en una columna de «Not planned» o «Duplicate» no se ponen al 100 % y no cuentan en el avance del
  proyecto, los Informes ni el progreso agregado de su padre. «Duplicate» exige el issue original: se elige al mover la tarea a esa
  columna (ventana «Duplicado de…») o en el campo «Duplicado de» del diálogo (`tarea.duplicado_de_id`, migración 47).
- **Progreso agregado:** una tarea con subtareas muestra el avance de sus hojas ponderado por duración, en todas las vistas; se
  completa sola al llegar la última subtarea al 100 % y se reabre si una baja de ahí.
- **Etiquetas por defecto de GitHub:** `Store.aplicar_etiquetas_por_defecto` añade las que falten (accessibility, bug, documentation,
  duplicate, enhancement, good first issue, help wanted, invalid, question y wontfix) y `publicar_etiquetas` las crea en el repositorio.
- **Reintentos:** los fallos de red y los 502, 503 y 504 se reintentan hasta tres veces, solo en las llamadas que dan el mismo resultado si
  se repiten. El pull ignora los items «redacted» de un Project y la columna local «No Status» no se envía.

## Usuarios y auditoría

La tabla `usuario` guarda los usuarios de gestión, globales; el activo se guarda en los ajustes (`usuario_actual`) y la primera
vez se crea uno con el nombre de la sesión del sistema. Cada evento de `historial_tarea` guarda en `usuario_id` quién lo firmó;
al eliminar un usuario, sus eventos se quedan sin autor. Con la pestaña Auditoría de Informes se ve el registro por usuario.

## Recursos

- Un recurso tiene una de cuatro categorías (`personas`, `equipos`, `medios`, `lugares`) y puede ser global
  (`es_global`: aparece y se asigna en todos los proyectos).
- `persona_id` (clave foránea a otro recurso, `ON DELETE SET NULL`) liga un Equipo, un Medio o un Lugar con su
  Persona: como mucho una por elemento, y nunca entre elementos que no sean personas (no hay relación Equipo↔Lugar,
  etc.). En una Persona queda vacía, y si una Persona cambia de categoría sus elementos quedan libres. Al borrar una
  persona sus elementos quedan sin asignar, no se borran.
- Una Persona guarda además `cargo`, `telefono` y `github_login` (usuario de GitHub). La sincronización reconoce a
  la persona por `github_login` y, si no, por el nombre, así que cambiar el nombre visible no la duplica.
- Los datos propios de cada categoría (marca y modelo de un equipo, caducidad de una licencia, dirección de un
  lugar…) están en `detalles`, un diccionario guardado como JSON y definido por categoría en `recurso_campos.py`;
  añadir un campo no requiere migrar la base de datos.
- «Traer datos de GitHub» consulta `GET /users/<login>` con el token de la cuenta conectada y descarga el avatar de
  `github.com/<login>.png` (solo HTTPS, con caché en disco); rellena nombre, email público y avatar sin tocar el
  cargo ni el teléfono.
- La vista Uso y los Informes solo reciben a las personas.

## Datos

Tablas: `proyecto`, `estado_tablero`, `tarea`, `dependencia`, `recurso`, `asignacion`, `comentario`,
`etiqueta`, `tarea_etiqueta`, `historial_tarea`, `hito`, `usuario`, `github_descartado` y, para la documentación, `subseccion_documentacion` (con su icono simbólico opcional, `icon_name`),
`nota_documentacion`, `diagrama_documentacion` y `version_documentacion`. Las tareas guardan, además de los campos de la vista,
`prioridad` (0 ninguna a 4 urgente), `tipo`, `hito_id`, `archivada`, `porcentaje_previo`, `fecha_fin_planificada_inicial`,
`fecha_fin_real` y los identificadores de GitHub (`github_issue_number`, `github_issue_id`, `github_item_id`,
`github_url`). Un recurso guarda, además, `categoria`, `es_global`, `persona_id`, `cargo`, `telefono`, `github_login` y `detalles`
(ver Recursos). Las columnas del tablero tienen una marca
`es_final`. La migración se aplica sola al abrir la base de datos y no se deshace: conviene copiarla antes de
actualizar.

## Documentación

- Una subsección (`subseccion_documentacion`) es de tipo `notas` o `diagramas`; las de Blueprint no se guardan:
  se calculan desde las tareas. Una nota (`nota_documentacion`) guarda título, contenido Markdown, estado
  (vacío, `borrador`, `vigente` u `obsoleta`) y su página padre (`padre_id`), que debe existir, ser de la misma
  subsección y no formar un ciclo; al borrar una nota, sus subpáginas pasan a su abuela. Un diagrama
  (`diagrama_documentacion`) guarda su contenido como JSON (elementos con tipo, texto, posición y tamaño
  opcional, y flechas con etiqueta, estilo y punta).
- Al sobrescribir una nota o un diagrama se guarda su estado anterior en `version_documentacion` si cambia el
  título o el contenido, y se conservan las 50 versiones más recientes. Las versiones se borran con su nota o su
  diagrama.
- Los enlaces internos se resuelven al pintar la nota (no se guardan): `[[Título]]` por título, sin distinguir
  mayúsculas ni acentos, y `#N` por número de issue de GitHub.
- Los bloques de código y los diagramas Mermaid se interpretan al pintar. El intérprete de Mermaid cubre los
  diagramas de flujo; ignora `style`, `classDef`, `class`, `linkStyle`, `click` y `subgraph`, y no admite flechas
  bidireccionales ni varias flechas entre los mismos dos nodos.
- Con la variable de entorno `GNOMILESTONE_DEBUG=1`, cada aviso de GTK se imprime con la pila de Python.

## Ritmo de trabajo: actividad y pesos

El panel «Ritmo de trabajo» de Informes (ver [Interfaz de usuario](es-01-2-interfaz-usuario#ritmo-de-trabajo)) pinta la
**actividad registrada** de cada día a partir de `historial_tarea`, la tabla donde `actualizar_tarea` (y la
creación de la tarea) anotan un evento por cada campo que cambia de verdad.

| Evento (`tipo`) | Lo genera | Peso |
| --- | --- | :---: |
| `estado` | Cambiar de columna del tablero | 3 |
| `fin_real` | Cambiar la fecha de fin real (p. ej. al completar la tarea) | 3 |
| `progreso` | Cambiar el % completado | 2 |
| `planificacion` | Cambiar el final planificado | 2 |
| `planificacion_base` | Cambiar el planificado inicial | 2 |
| `creacion` | Crear la tarea | 1 |
| `fecha_inicio` | Cambiar la fecha de inicio | 1 |
| `limite` | Cambiar la fecha límite | 1 |

Un evento de cualquier otro tipo pesaría 1; hoy no existe ninguno. La actividad de un día es la suma de los pesos
de sus eventos (completar una tarea desde el diálogo suele sumar 8: progreso, columna y fin real). Detalles:

- **Qué cuenta.** Solo los cambios de esos campos hechos desde la aplicación o traídos de GitHub al
  sincronizar (que cuentan el día del sync, no el día en que se hicieron allí). Título, descripción, etiquetas,
  asignaciones, comentarios y archivar no generan eventos. Cuentan también las tareas archivadas, y no hay
  actividad anterior a la existencia del historial.
- **Escala de color.** La intensidad de un día es su actividad dividida por la del día más activo de **todo** el
  historial (no solo del periodo mostrado). Un día sin actividad se pinta en gris con borde; el resto, sobre una
  escala continua verde, azul, amarillo, naranja y rojo.
- **Vistas.** Anual: 24 × 16 casillas, una por día del año en curso (365 o 366; las sobrantes quedan vacías).
  Mensual: 7 × 5 casillas, una por día del mes en curso. No se alinean con los días de la semana.
- **Total de la leyenda.** «Actividad registrada · N eventos» muestra la suma de los pesos de todo el historial
  (no el número de eventos ni solo el periodo visible).
- **Fecha del evento.** Se guarda en UTC (`datetime('now')` de SQLite) y se compara con «hoy» en hora local, así
  que un cambio cercano a la medianoche puede caer en el día anterior o posterior.
- **Refresco.** Se recalcula con cada refresco de la vista del proyecto, no en tiempo real.

Los mismos eventos alimentan la pestaña «Historial» del diálogo de tarea y el burndown/burnup de Informes (que
cuenta los de tipo `progreso` cuyo valor nuevo es 100).

## Vencimientos

El aviso rojo salta cuando falta el margen configurado (por defecto 1 día) o menos para la fecha límite, y el
naranja cuando ya pasó el final planificado. Las tareas completadas o sin fechas no se marcan.

## Integración con GitHub

Un proyecto se puede vincular, de forma opcional, a un repositorio de GitHub y a un
GitHub Project (v2). La sincronización es bidireccional:

- **Traer (pull)**: importa los issues del repositorio y los campos del Project como
  tareas, actualizando las que ya estén vinculadas por número de issue y creando las
  que falten.
- **Enviar antes de traer**: el botón **Sincronizar** primero envía las tareas editadas en local desde el último sync
  (y las nuevas sin issue) y después trae los datos de GitHub. «Pendiente de envío» no tiene marca propia: es
  `actualizado > github_synced_at`, así que un envío que falló o quedó a medias se reintenta en el siguiente sync, y lo
  que no se pueda enviar se avisa en el diálogo y se trata como conflicto en el pull.
- **Enviar (push)**: al cambiar una tarea vinculada, actualiza su issue en GitHub
  (incluido su estado abierto/cerrado según el % completado); si una tarea no tiene
  issue asociado pero el proyecto sí tiene repositorio, crea uno nuevo. El vínculo de una tarea con su issue
  (`github_issue_number`, `github_issue_id`, `github_item_id` y `github_url`) no se borra al guardar la tarea
  desde una copia antigua (el almacén conserva el valor guardado si recibe uno vacío) y, al crear el issue, solo
  se guardan su número y su URL sin reescribir el resto de la tarea: así una edición hecha mientras se envía
  no hace que el siguiente envío cree un issue duplicado.

Si un envío suelto (al guardar, mover una barra del Gantt o asignar un hito) falla, la ventana principal muestra un aviso
flotante con la tarea afectada (o cuántas, si son varias a la vez); el Gantt global envía sus movimientos, con subtareas y
dependientes, igual que el de proyecto. Con un token no válido, los errores 401 de cada recurso se resumen en un solo aviso.

Cuando una tarea se editó en local y también cambió en GitHub entre dos sincronizaciones, la fusión es **por campo**: en cada
sync se guarda la base de título, descripción, columna, fechas, duración, prioridad, tipo y avance (`github_base`). Lo que solo
cambió en GitHub se trae, lo que solo cambió en local se conserva (y se envía) y solo lo cambiado en los dos lados a valores
distintos se avisa como conflicto, ganando lo local. Una tarea anterior a esa base conserva el criterio de tarea completa
hasta su siguiente sincronización.

También se sincronizan:

- **Etiquetas**: se traen con su color; al enviar, las del issue se fusionan a tres
  bandas (lo que GitHub tiene ahora, lo que tenía en el último sync y lo que hay en
  local) para no borrar las que otras personas hayan puesto en GitHub. Las etiquetas
  nuevas se crean en el repositorio. Renombrar, cambiar el color o borrar una etiqueta
  del proyecto se aplica también en el repositorio (borrarla la quita de todos sus
  issues); si la etiqueta aún no existe allí, no es un error. Cada etiqueta tiene una
  descripción (máx. 100 caracteres, como en GitHub): se envía al cambiarla o al crear la
  etiqueta, y al sincronizar se traen todas las etiquetas del repositorio, también las que
  ningún issue lleva, con su color y descripción (una descripción vacía en GitHub no borra
  la local).
- **Prioridad, fechas y jerarquía**: la prioridad (con el nivel «Urgente», que se vincula con «Urgent») y las fechas «Start
  date»/«Target date» se envían a los campos de issue nativos de GitHub, no solo a los del Project v2, y la jerarquía de tareas se
  envía como subissues; los nombres de campo se comparan sin distinguir mayúsculas (también «Status»). Con el campo de
  selección «Priority» (o «Prioridad») del Project v2,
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
  estado de cada item. Los renombrados hechos en GitHub no se traen a local. Al sincronizar
  por primera vez un proyecto local con un Project v2, el tablero de GitHub sigue sustituyendo
  al local, pero las tareas no pierden su columna: se migran a la columna de la misma opción o
  del mismo nombre y, si una columna local con tareas no existe en GitHub, una ventana pregunta
  a qué columna remota pasan sus tareas (o si se quedan sin columna).
- **Jerarquía y dependencias**: al traer, el padre de cada subissue (`parent_issue_url`) se asigna a la tarea si no tiene
  cambios locales sin enviar y no cierra un ciclo, y las dependencias «blocked by» crean la dependencia local de origen a destino
  (solo entre issues del mismo repositorio, sin duplicar). Al enviar una tarea, sus dependencias locales se marcan como
  «blocked by» en GitHub si faltan. Quitar un padre o una dependencia en un lado no se propaga al otro.
- **Borrados en GitHub**: una tarea cuyo issue ya no existe (404/410, confirmado pidiéndolo) se archiva en local, con un aviso,
  y nunca se borra. Solo se busca con el listado de issues completo (la API trae 100 por llamada; con más no se actúa) y se
  respetan las tareas con cambios locales sin enviar. No cubre los borradores del Project sin issue.
- **Asignados**: se fusionan a tres bandas con la base del último sync (`github_asignados`): una desasignación hecha en GitHub
  se refleja en local y una hecha en local llega al issue, sin pisar lo asignado por el otro lado desde entonces. Se envían a
  GitHub por el usuario de GitHub de la persona (`github_login`);
  una persona sin él no se envía como asignado, porque GitHub rechaza un nombre completo (un
  422 que haría fallar el envío entero de la tarea). Si GitHub responde «Content already
  exists in this project» al añadir un issue al Project v2, se reutiliza el item que ya tiene.
- **Historial de columna**: cada cambio de columna guarda también el nombre de la columna anterior
  y de la nueva (en el campo `detalle` del evento), de modo que el registro sigue legible si la
  columna se elimina después; los eventos antiguos de una columna ya eliminada muestran «(columna eliminada)».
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

- `pytest` (`tests/`), con `pythonpath = ["src"]` fijado en `pyproject.toml`. `tests/conftest.py` aísla todas las pruebas: redirige las
  carpetas XDG a temporales, corta la red y oculta `gh`.
- Pruebas de interfaz (`tests/test_gui.py` y `tests/gui/`): flujos principales sobre la ventana real, en un proceso con espacio de
  nombres de red propio, servidor X y bus D-Bus propios y entorno construido desde cero; GitHub se sustituye por un doble. Se omiten si
  falta alguna herramienta, salvo con `GNOMILESTONE_REQUIRE_GUI=1`.
- `ruff` (configuración en `pyproject.toml`; `line-length = 100`, `target-version =
  "py311"`). Algunos módulos del Gantt y del Uso tienen una excepción a `DTZ011` documentada en
  el propio `pyproject.toml`: trabajan con fechas de calendario locales, no con
  instantes UTC.
- `lintian`, sobre el `.deb` generado por `build-deb.sh`.

## Integración y despliegue continuos

- **CI** (`.github/workflows/ci.yml`): en cada push a `main`, en cada pull request, a
  mano y como workflow reutilizable desde CD. Instala las dependencias del sistema
  (PyGObject, GTK4, Pygments, `gettext`, `xvfb`), ejecuta `ruff`, compila las traducciones y
  corre `pytest`. Las pruebas de interfaz van en un job propio (`gui`), donde omitirlas es un fallo, y otro job construye el `.deb` y
  le pasa `lintian`.
- **CD** (`.github/workflows/cd.yml`): al subir una etiqueta `vX.Y.Z`, ejecuta el CI
  sobre ese commit y, solo si pasa, deja en GitHub una release en borrador con el
  mismo `.deb` que construyó el CI.

## Empaquetado Debian

`debian/` sigue el estándar del resto de proyectos del autor: `control`, `rules`,
`copyright`, `postinst`, el lanzador `gnomilestone-launcher`, el icono de la
aplicación y páginas de manual en español e inglés (`gnomilestone.1` /
`gnomilestone.es.1`). `build-deb.sh` construye el paquete y lo valida con `lintian`.
