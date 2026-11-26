# Historial de versiones

Este es un resumen. El detalle completo está en
[`CHANGELOG.md`](https://github.com/seguidodoblado/gnomilestone/blob/main/CHANGELOG.md) del repositorio.

## 0.3.0 (2026-11-26)

Ventana de sincronización de GitHub con sus plantillas, preparación multiproveedor (una conexión por proyecto, esquema 48),
navegación desde el panel izquierdo en Gantt y Uso, subtareas limitadas a las fechas de su padre y arreglos de scroll.

## Desarrollo por fechas

La primera release es la v0.1.0 (2026-11-15); lo posterior figura en la sección `[Unreleased]` del CHANGELOG. El desarrollo, por fechas:

- **2026-11-06**: primera versión funcional con proyectos, Gantt, Tablero, Recursos e internacionalización.
- **2026-11-07**: fechas límite y vencimientos, filtro de completadas, sincronización con GitHub, vista de
  Informes y documentación bilingüe.
- **2026-11-08**: rediseño del diálogo de tarea (pestañas, descripción en Markdown, selectores con búsqueda),
  prioridad, etiquetas, comentarios, columna de completadas, archivo de tareas, bandera de fecha límite en Uso,
  regla de fechas común y sincronización con GitHub de etiquetas, comentarios, prioridad, columnas y borrado
  de issues (issue #11), y mejora de Informes con el reparto por persona y la ruta crítica.
- **2026-11-09**: sección Documentación en cada proyecto (issue #27): árbol de navegación y búsqueda, notas en
  tarjetas con plantillas, estado, subpáginas, enlaces internos y versiones anteriores, bloques de código
  coloreados, diagramas Mermaid de flujo, editor de diagramas propio y las líneas de tiempo de Blueprint
  (Historial, Hitos y Roadmap).
- **2026-11-09 (pruebas manuales de la modal de tarea, issue #17)**: Enter continúa las listas de la descripción y los
  botones de línea son interruptores; fin real que se rellena solo y aviso al completar con dependencias sin
  terminar; en la Lista, menú de columnas visibles, columna «Issue» con enlace y punto de color de la columna; en el
  Tablero, icono de arrastre, línea de destino, orden por arrastre y relación padre-hijo; filtro por nombre en el
  panel de proyectos; y corrección de un issue duplicado al editar una tarea recién creada.
- **2026-11-10**: mejoras de Informes (#55, #58), de la vista Lista (dependencias señaladas con un icono, #19) y de la
  sincronización de tableros, y «Contexto del proyecto» en la documentación: se rellena con los ficheros del repositorio de
  GitHub (README, código de conducta, contribución, licencia y seguridad) y las notas se ven como una página tipo A4.
- **2026-11-11**: avance de cada proyecto (barra y porcentaje) en el panel lateral (#63), subtareas e hitos en el Tablero
  (#64) y arreglos del estado por defecto de GitHub y de la ventana de edición de proyectos (#62, #68).
- **2026-11-12**: campos de issue nativos de GitHub (prioridad con nivel «Urgente», fechas Start/Target y subissues), los
  **Hitos** como entidad propia ligada a los Milestones de GitHub (migración con copia previa de la base), plegado de tareas
  padre en la Lista y cápsulas de subtarea en el Tablero (#69); y Informes rehechos en cinco pestañas (Resumen, Flujo de
  trabajo, Planificación, Equipo y Auditoría), **usuarios de gestión** que firman los cambios y **tipos de tarea** (trabajo,
  error y funcionalidad) enlazados con los tipos de issue de GitHub (#71).
- **2026-11-13 (recursos, issue #16)**: tarjeta de visita de cada persona con sus Equipos, Medios y Lugares en tablas
  editables (plegables, con contorno degradado del color del avatar), formularios propios por tipología (hardware,
  licencias y accesos, direcciones), relación persona-elemento, cargo, teléfono y usuario de GitHub, «Traer datos de
  GitHub» (nombre, email público y avatar), confirmación al eliminar, y Uso e Informes solo para personas.
- **2026-11-15 (sincronización de tableros y etiquetas, #78)**: las etiquetas tienen descripción y se traen todas las del
  repositorio; al sincronizar un proyecto local con un Project v2 las tareas conservan su columna (con una ventana que
  pregunta a dónde van las de las columnas sin equivalente); los asignados se envían por su usuario de GitHub; las
  subsecciones de Documentación tienen cada una su icono (y la licencia, una balanza); los Informes nombran a las
  personas por su usuario de GitHub y el historial conserva el nombre de las columnas. Arreglos: el refresco tras soltar
  tareas o eliminar columnas con tareas se difiere para evitar cierres inesperados, y se reutiliza el item cuando GitHub
  avisa de «Content already exists» al añadir un issue al Project.
- **2026-11-24 (estudio de sincronización con GitHub, #60)**: el botón Sincronizar envía antes de traer y avisa de los
  envíos fallidos (con un aviso flotante para los sueltos); el Gantt global envía sus movimientos; los asignados se fusionan a
  tres bandas; las tareas cuyo issue se borró en GitHub se archivan; los campos de una tarea se fusionan por campo; y se traen y
  envían los subissues y las dependencias «blocked by». Se descartó sincronizar el % de avance (Projects no tiene un campo
  propio). Esquema 45.
  Arreglos: los Gantt y el Uso se centran en hoy al abrirse aunque el lienzo aún no tenga su ancho final, y el CI deja
  de romperse con las versiones nuevas de `ruff` (fijado a la serie 0.17).
- **2026-11-25 (estados de issue de GitHub, progreso agregado y mejoras del Tablero)**: cada columna puede enlazarse a un estado de issue
  de GitHub (Backlog, Todo, In progress, In review, Done, Not planned y Duplicate) y el envío lo manda con `setIssueStatus`; las
  tareas en «Not planned» o «Duplicate» quedan descartadas del progreso y «Duplicate» pide el issue original; el avance de una tarea con
  subtareas es el agregado de sus hojas en todas las vistas, y la padre se completa y se reabre sola. El campo «Columna» pasa a
  «Estado», y tipos y prioridades usan los nombres de GitHub. Tablero: autodesplazamiento al arrastrar, columnas del mismo ancho,
  desplazamiento horizontal arrastrando el fondo y avatar, archivar y eliminar en una columna a la derecha de la tarjeta. Esquema 47.
  Arreglos: reintentos ante 502, 503 y 504 de GitHub, items «redacted» ignorados y columna «No Status» sin enviar.
