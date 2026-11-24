# Solución de problemas

## «No hay credenciales de GitHub configuradas»

No hay token. Inicia sesión con `gh auth login` o escribe un Personal Access Token en **Preferencias**.

## Errores de autenticación (HTTP 401 o 403) al sincronizar

El token existe pero le faltan permisos. Para sincronizar tareas, comentarios, etiquetas y columnas necesita
leer y escribir issues y proyectos (con un token clásico, `repo` y `project`; con uno de grano fino, «Issues» y
«Projects» con lectura y escritura). El cuerpo del error de GitHub dice qué recurso falló.

## «se editó en local después del último sync: no se han traído los cambios de GitHub»

Es un aviso de conflicto, no un error: la tarea (o un comentario) tiene cambios locales sin enviar y el pull no
los pisa. Se envía la versión local en el siguiente guardado o sincronización. Si el aviso nombra campos («título se cambió en
local y en GitHub; se mantiene la versión local»), el resto de campos sí se fusionó y solo esos conservan lo tuyo.

## «No se pudo enviar a GitHub la tarea…; sigue pendiente»

El envío falló (red, permisos, límite de peticiones…) y la tarea queda pendiente: se reintenta al pulsar **Sincronizar**. Si
se repite, mira el error del diálogo. Un único aviso de «token no válido o caducado (HTTP 401)» significa que hay que revisar
el token en Preferencias.

## Una tarea aparece archivada tras sincronizar

Su issue ya no existe en GitHub (se borró allí): GnoMilestone la archiva en lugar de dejarla huérfana. La recuperas desde
«Tareas archivadas…» si te interesa conservarla.

## Eliminé una tarea y el issue sigue abierto en GitHub

Borrar un issue exige ser administrador del repositorio. Sin ese permiso, GnoMilestone lo cierra como «no
planificado». La tarea no vuelve a traerse al sincronizar.

## Al cambiar columnas, algunas tareas pierden su columna en GitHub

GitHub regenera las opciones del campo «Status» y deja los items sin valor; GnoMilestone los restituye al
terminar el envío, y puede tardar unos segundos. Los renombrados hechos directamente en GitHub no se traen a
local.

## Una etiqueta no existe en GitHub

Renombrarla o borrarla no da error (no hay nada que cambiar allí) y cambiarle el color la crea en el
repositorio.

## La aplicación se queda colgada

Desde otra terminal, `kill -USR1 $(pgrep -f gnomilestone.app)` vuelca en la terminal de arranque la pila de
Python de todos los hilos sin cerrarla. Adjunta esa salida al abrir una issue.

## Un diagrama Mermaid se muestra como código

Solo se dibujan los diagramas de flujo (`graph` o `flowchart`); los demás tipos de Mermaid (secuencia, clases…)
se muestran como código con un aviso. Si es un diagrama de flujo, comprueba que la primera línea sea
`graph TD` (o `LR`, `BT`, `RL`) o `flowchart TD`.

## Salen avisos de GTK en la terminal y quiero saber qué los provoca

Arranca la aplicación con `GNOMILESTONE_DEBUG=1`: cada aviso de GTK se imprime con la pila de Python en ese
momento. Adjúntala al abrir una issue. (Los avisos de IBus del tipo «Type 'h' is not supported» vienen del método
de entrada del sistema, no de la aplicación.)

## «Traer datos de GitHub» no encuentra a la persona

El botón del avatar de una persona consulta el perfil del usuario de GitHub indicado en «Usuario de GitHub» o, si está
vacío, el nombre de la persona; si ese usuario no existe, o no hay sesión o token, sale un aviso con el motivo. Escribe el
usuario exacto en la ventana de edición de la persona y vuelve a probar.

## Quiero volver a una versión anterior

Las migraciones de la base de datos no se deshacen: restaura la copia de
`~/.local/share/gnomilestone/gnomilestone.db` que hiciste antes de actualizar. Al migrar los Hitos (de tareas a entidad propia),
la aplicación guarda además una copia junto a la base: `gnomilestone.db.copia-antes-de-hitos`.
