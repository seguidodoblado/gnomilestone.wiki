# Descripción del producto

## ¿Qué es?

GnoMilestone es una aplicación de escritorio para GNOME (GTK 4 + PyGObject, interfaz en español e inglés),
heredera espiritual de GNOME Planner, para gestionar proyectos: tareas y subtareas con diagrama de Gantt,
lista, tablero Kanban, recursos y su ocupación, informes de avance, documentación propia del proyecto y sincronización bidireccional opcional
con GitHub Issues y GitHub Projects. Es de uso personal: sin servidor ni cuenta, con todos los datos en una
base de datos SQLite local.

## Público objetivo

Personas que planifican proyectos propios (por ejemplo, los de sus repositorios de GitHub) y quieren verlos
a la vez como diagrama de Gantt, lista y tablero, con asignación de personas y fechas, sin depender de un
servicio web.

## Problema que resuelve

Planificar un proyecto suele obligar a saltar entre una lista de tareas, un diagrama de fechas y un tablero.
GnoMilestone recoge la idea de GNOME Planner (Gantt, recursos y su ocupación) en una aplicación GTK 4 actual y
la combina con las vistas de lista y de tablero sobre los mismos datos. Si se vincula un proyecto con un
repositorio de GitHub, mantiene sincronizados issues, etiquetas, comentarios, prioridad y columnas del
tablero.

## Características principales

- **Proyectos y tareas**: alta y baja de proyectos. Dentro de cada uno, alta, edición y borrado de tareas y
  subtareas con:
    - Jerarquía (padre/hija, a cualquier profundidad).
    - Columna del tablero (`estado_tablero`), configurable por proyecto.
    - Fechas de inicio y fin, duración y fecha límite (`fecha_limite`).
    - Porcentaje completado, tipo (trabajo, error o funcionalidad) y el Hito al que contribuye.
    - Dependencias entre tareas, con detección de ciclos.
    - Asignación de personas (recursos), con sugerencias bajo el campo (un clic asigna) y alta al vuelo si el
      nombre no existía, y un porcentaje de dedicación por persona.
    - Prioridad (sin prioridad, baja, media, alta o urgente) y etiquetas de colores (ver
      [Interfaz de usuario](es-01-2-interfaz-usuario)).
    - Comentarios por tarea y archivo de las tareas que ya no interesan.
- **Vistas de un proyecto**: Lista, Tablero Kanban, Gantt, Recursos, Uso de recursos, Informes y Documentación,
  más una vista global con Gantt y Uso que trabaja con varios proyectos a la vez.
- **Hitos**: puntos de control con fecha objetivo, ligados a los Milestones de GitHub; cada tarea puede contribuir a uno y su
  avance sale de sus tareas. Se ven en el Gantt, en Blueprint y en el Roadmap.
- **Usuarios y auditoría**: cada cambio queda firmado con el usuario de gestión activo y se consulta en la pestaña Auditoría
  de Informes.
- **Recursos**: cada persona es una tarjeta de visita con sus equipos (hardware), medios (licencias y accesos) y
  lugares de trabajo, en tablas editables con los datos propios de cada tipo; el perfil, el nombre y el avatar se
  pueden traer de GitHub (ver [Interfaz de usuario](es-01-2-interfaz-usuario)). Uso e Informes miden solo a las personas.
- **Vencimientos**: nombres en naranja o rojo según el final planificado y la fecha límite, con bandera de
  holgura en el Gantt y en Uso.
- **Columna de completadas y archivo**: opcional, entrar en esa columna completa la tarea; las tareas que
  ya no interesan se archivan y se recuperan después.
- **Documentación del proyecto**: notas en Markdown (con plantillas, estado, subpáginas, enlaces internos,
  bloques de código coloreados y diagramas Mermaid), diagramas dibujados en un editor propio, y las líneas de
  tiempo de Blueprint (Historial, Hitos y Roadmap) calculadas desde las tareas, el contexto del proyecto traído del repositorio de GitHub; con árbol de navegación,
  búsqueda y versiones anteriores de cada nota.
- **Integración con GitHub** opcional y bidireccional.
- **Idioma y tema** configurables (Sistema/Español/English y Sistema/Claro/Oscuro).

Ver [Interfaz de usuario](es-01-2-interfaz-usuario) para el detalle de cada vista.
