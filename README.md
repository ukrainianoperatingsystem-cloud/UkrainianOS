<p align="center">
  <img src="logo.png" width="128" alt="Logo de UkrainianOS: la letra Ї en amarillo sobre azul">
</p>

<h1 align="center">UkrainianOS</h1>

<p align="center">Sistema operativo de escritorio con identidad ucraniana y kernel propio, basado en Debian.</p>

<p align="center">
  <a href="https://github.com/ukrainianoperatingsystem-cloud/UkrainianOS/releases">Descargas</a> ·
  <a href="https://github.com/ukrainianoperatingsystem-cloud/UkrainianOS/actions">Compilaciones</a> ·
  <a href="https://github.com/ukrainianoperatingsystem-cloud/UkrainianOS/issues">Incidencias</a>
</p>

> [!WARNING]
> UkrainianOS está en desarrollo. Las primeras versiones son de prueba: no las instales en un equipo con datos que no puedas perder.

## Qué es

UkrainianOS es una distribución de Linux completa. Se inicia desde un USB, permite probar el sistema sin instalarlo e incluye un instalador gráfico. Parte de Debian 13 «trixie» y añade un diseño propio y un kernel con su propia configuración.

El símbolo es la **Ї**, una letra característica del alfabeto ucraniano, dibujada como un cursor de texto.

## Qué incluye

- **Escritorio:** KDE Plasma con tema claro y oscuro, iconos, ventanas y fondos de pantalla propios.
- **Identidad completa:** arranque, pantalla de acceso e instalador con el mismo diseño.
- **Aplicaciones:** Firefox, Thunderbird, archivos, terminal, editor, calculadora, imágenes, música, calendario y mapas.
- **Idiomas:** inicia en español, con teclado español y ucraniano. Se alterna con <kbd>Alt</kbd> + <kbd>Mayús</kbd>.
- **Kernel propio:** Linux 6.12 ajustado para escritorio.

## Requisitos

- PC con procesador Intel o AMD de 64 bits.
- 4 GB de memoria como mínimo; 8 GB recomendados.
- 25 GB de disco para instalarlo.
- USB de 8 GB para crear el medio de arranque.
- Secure Boot desactivado, porque el kernel no está firmado.

No es compatible con los Mac con chip de Apple.

## Descargar y probar

1. Descarga la imagen ISO desde [Releases](https://github.com/ukrainianoperatingsystem-cloud/UkrainianOS/releases). Si la sección está vacía, todavía no hay ninguna versión publicada.
2. Comprueba el archivo con el `SHA256SUMS` que lo acompaña.
3. Graba la imagen en un USB con [balenaEtcher](https://etcher.balena.io/) o una herramienta similar. **Se borrará todo el contenido del USB.**
4. Reinicia el PC y elige el USB en el menú de arranque.

También puedes abrir la ISO en una máquina virtual.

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
sudo apt install live-build linux-source-6.12 linux-config-6.12 build-essential bc bison flex libelf-dev libssl-dev libdw-dev debhelper rsync kmod cpio python3 librsvg2-bin netpbm curl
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

## Colaborar

Para comunicar un error, abre una [incidencia](https://github.com/ukrainianoperatingsystem-cloud/UkrainianOS/issues) con el modelo del equipo, los pasos para reproducirlo y una captura.

## Licencias

Cada componente conserva su licencia: el kernel usa GPL-2.0 y las tipografías Arsenal e IBM Plex usan SIL Open Font License. El código y el diseño propios de UkrainianOS todavía no tienen una licencia asignada.

UkrainianOS es un proyecto independiente. No está afiliado a Debian, KDE ni la Fundación Linux, ni cuenta con su respaldo.
