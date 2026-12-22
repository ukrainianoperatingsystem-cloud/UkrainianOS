<p align="center">
  <img src="logo.png" width="128" alt="Logo de UkrainianOS: la letra Ї en amarillo sobre azul">
</p>

<h1 align="center">UkrainianOS</h1>

<p align="center">Un sistema operativo de escritorio con identidad ucraniana.<br>Descárgalo, pruébalo desde un USB e instálalo en tu PC.</p>

<p align="center">
  <a href="https://github.com/ukrainianoperatingsystem-cloud/UkrainianOS/releases/latest/download/ukrainianos-1.0-amd64.hybrid.iso"><img src="https://img.shields.io/badge/Descargar_UkrainianOS_1.0-ISO_%C2%B7_2_GB-1557D6?style=for-the-badge&labelColor=0B1B3F" alt="Descargar UkrainianOS 1.0, archivo ISO de 2 GB"></a>
</p>

<p align="center">Para PC con procesador Intel o AMD de 64 bits · Gratis</p>

![Escritorio de UkrainianOS con un campo de girasoles de fondo](imagenes/escritorio.png)

## Todo listo desde el primer arranque

- **Un escritorio con carácter:** temas Día y Noche, con iconos, ventanas y fondos de pantalla propios.
- **Tus aplicaciones ya instaladas:** navegador, correo, archivos, fotos, música, calendario, mapas y calculadora.
- **Tienda de aplicaciones:** instala y actualiza programas sin usar la terminal.
- **En tu idioma:** arranca en español, con teclado español y ucraniano. Cambia de uno a otro con <kbd>Alt</kbd> + <kbd>Mayús</kbd>.
- **Kernel propio:** ajustado para que el escritorio responda con rapidez.
- **Pruébalo sin riesgo:** funciona desde el USB sin tocar tu disco.

| | |
|---|---|
| ![Menú de aplicaciones](imagenes/menu.png) | ![Explorador de archivos](imagenes/archivos.png) |
| ![Terminal](imagenes/terminal.png) | ![Instalador](imagenes/instalador.png) |

## Instalar

**Necesitas** un USB de 8 GB o más y un PC con 4 GB de memoria (mejor 8 GB) y 25 GB de disco libres.

1. **Descarga** la ISO con el botón de arriba.
2. **Grábala en el USB** con [balenaEtcher](https://etcher.balena.io/), disponible para Windows, macOS y Linux. Se borrará todo lo que haya en el USB.
3. **Arranca el PC desde el USB.** Al encenderlo, pulsa la tecla del menú de arranque; suele ser <kbd>F12</kbd>, <kbd>F9</kbd>, <kbd>F8</kbd> o <kbd>Esc</kbd>.
4. **Pruébalo** y, si te gusta, abre **Instalar UkrainianOS** en el escritorio.

> [!IMPORTANT]
> Desactiva **Secure Boot** en los ajustes UEFI del PC antes de arrancar. Haz también una copia de seguridad de tus datos antes de instalar.

UkrainianOS no funciona en los Mac con chip de Apple. También puedes probarlo en una máquina virtual de un PC Intel o AMD.

## Preguntas frecuentes

**La pantalla se queda en negro al arrancar.** Elige **Modo seguro** en el menú de inicio.

**¿Cómo sé que la descarga está bien?** Elige **Comprobar que la descarga no está dañada** en el menú de inicio, o compara el archivo con el `SHA256SUMS` de la [página de descargas](https://github.com/ukrainianoperatingsystem-cloud/UkrainianOS/releases).

**¿Qué hay por dentro?** Linux, con base Debian 13 y escritorio KDE Plasma.

**¿Se actualiza solo?** Las aplicaciones y el sistema base se actualizan desde la tienda. El kernel, no: sus correcciones de seguridad llegan con cada nueva versión de UkrainianOS.

**Algo no funciona.** Abre una [incidencia](https://github.com/ukrainianoperatingsystem-cloud/UkrainianOS/issues) con el modelo del equipo y una captura.

## Código y licencias

El sistema es de código abierto en su mayor parte. Si quieres ver cómo está hecho o modificarlo, lee [COMPILAR.md](COMPILAR.md).

Cada componente conserva su licencia: el kernel usa GPL-2.0 y las tipografías Arsenal e IBM Plex usan SIL Open Font License. El código y el diseño propios de UkrainianOS todavía no tienen una licencia asignada.

UkrainianOS es un proyecto independiente. No está afiliado a Debian, KDE ni la Fundación Linux, ni cuenta con su respaldo.
