# ¿Como instalar Android GSI 12 en el Moto g60?

**Descargo de Responsabilidad**
La wiki tiene como objetivo orientarte a instalar Android GSI 12 en tu Moto G60 pero no yo no hago responsable si obtienes un ladrillo.
Se requiere conocimiento previo sobre instalación de ROM Personalizadas y demás.
Se cuidadoso con los pasos.

## Requisitos

1. Tener una ordenador (Windows o GNU Linux) / (Preferible GNULinux (Ubuntu 18+ o Fedora 32+))
2. Descargar la última versión del firmware del Moto G60 (RRI31.Q1-42-xx-xx)
3. Descargar **PlatformTools** según el sistema operativo de tu ordenador
4. Descargar **Android 12 GSI (phhusson)**
5. Descargar **Moto_Flash_Tool**
6. Ordenar carpeta
7. Desbloqueo del gestor de arranque
8. Instalación de Android GSI

## Descargar Firmware

Descarga último firmware correspondiente a tu canal de software.
[Moto G60 Hanoip](https://mirrors.lolinet.com/firmware/moto/hanoip/official/)

## Descargar Platform Tools

Descargar la última versión de `platform-tools` según el sistema operativo de tu ordenador.
[Linux](https://dl.google.com/android/repository/platform-tools-latest-linux.zip)
[Windows](https://dl.google.com/android/repository/platform-tools-latest-windows.zip)

## Descargar Android GSI File

En lo personal recomiendo descargar la versión `system-squeak-arm64-ab-vndklite-gapps-secure.img.xz`.
Ve a [AOSP 12.0](https://github.com/phhusson/treble_experimentations/releases) y descarga la versión de tu preferencia.

**Nota: Moto G60 es un dispositivo con arquitectura ARM64 con partición dinámica AB, por lo tanto las GSI deben tener un nombre similar a system-arm64-ab.img.xz**

[[https://github.com/arteaprogramar/MotoG60_AndroidGSI/blob/main/ss/ss1.PNG|alt=AOSP Release]]