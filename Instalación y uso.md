# Instalación y uso

## Instalación

GnoMilestone se distribuye como paquete `.deb`, generado con `build-deb.sh` (requiere
`dpkg-dev`):

```sh
./build-deb.sh
sudo dpkg -i ../gnomilestone_*.deb
```

El paquete declara como dependencias `python3`, `python3-gi`, `python3-gi-cairo` y
`gir1.2-gtk-4.0 (>= 4.10)`.

## Uso

```sh
gnomilestone
```

Al arrancar por primera vez, la ventana muestra el panel de proyectos (vacío hasta que
se crea el primero) y, al seleccionar o crear uno, el rail de vistas descrito en
[[Funcionalidades]].

## Idioma y tema

Desde **Preferencias** (menú de la cabecera) se elige idioma (Sistema/Español/English)
y tema (Sistema/Claro/Oscuro). Los ajustes se guardan en
`~/.config/gnomilestone/settings.json` y se aplican al reiniciar la aplicación; la
opción "Sistema" sigue el idioma del escritorio o la variable `$LANGUAGE`.

## Integración con GitHub

Un proyecto se puede vincular a un repositorio (y opcionalmente a un GitHub Project)
desde su diálogo de vinculación. Ver [[Funcionalidades]] para el detalle de qué se
sincroniza.
