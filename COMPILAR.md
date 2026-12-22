# Compilar UkrainianOS

Este documento es para quien quiera estudiar o modificar el sistema. Para usarlo no hace falta compilar nada: [descarga la ISO](README.md#instalar).

## El kernel

Se compila a partir del código fuente que distribuye Debian, con estos cambios:

| Área | Cambio |
|---|---|
| Respuesta | Apropiación completa (`PREEMPT`) y temporizador a 1000 Hz |
| Red | Control de congestión BBR con cola `fq` |
| Memoria | zram comprimida con zstd y MGLRU |
| Arranque | Símbolo de UkrainianOS en la consola |
| Tamaño | Sin algunos controladores de centros de datos y laboratorio |

El kernel no se actualiza con los repositorios de Debian. Cada corrección de seguridad requiere publicar una nueva compilación.

## Compilar

### En GitHub

1. Ejecuta **Compilar el kernel** desde la pestaña Actions.
2. Cuando termine, ejecuta **Compilar UkrainianOS** con la opción `propio`.

El segundo proceso genera la ISO, la arranca en una máquina virtual, guarda capturas y publica el resultado.

### En Debian 13

```bash
sudo apt install live-build linux-source-6.12 linux-config-6.12 build-essential zstd grub-common bc bison flex libelf-dev libssl-dev libdw-dev debhelper rsync kmod cpio python3 librsvg2-bin netpbm curl
mkdir ukrainianos
tar -xzf ukrainianos.tar.gz -C ukrainianos
cd ukrainianos
./build.sh
```

La ISO queda en `salida/amd64/`.

## Estructura del código

El código fuente está en `ukrainianos.tar.gz`:

| Ruta | Contenido |
|---|---|
| `tema.py` | Genera colores, iconos, ventanas, acceso, arranque e instalador |
| `render.sh` | Convierte los gráficos y añade las tipografías |
| `kernel/` | Configuración y compilación del kernel |
| `live/` | Paquetes y configuración de la ISO |
| `build.sh` | Compila el kernel y la ISO |
| `prueba.sh` | Arranca la ISO en QEMU y guarda capturas |
