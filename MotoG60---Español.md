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

## Descargar Moto Flash Tool de Vachounet

`Moto_Flash_Tool` es una herramienta para Windows o Linux que tiene como objetivo flashear el firmware de nuestro. Descargar la última versión
[MotoFlashTool - Windows](https://androidfilehost.com/?fid=2188818919693746287)
[MotoFlashTool - Linux](https://androidfilehost.com/?fid=2188818919693746288)


## Ordenar carpetas

Descomprima `platform-tools.zip`, `moto_flash_tool_os_v0.x.y.zip` y la GSI `system-arm64-ab.img.xz`

Genere una carpeta en la ubicación de su preferencia con un cualquier nombre ejemplo `AndroidGSI`.
Dentro de `AndroidGSI` pegue las carpetas descomprimidas `platform-tools` y `moto_flash_tool_os`, además genere una nueva carpeta `system_gsi` donde pegará el archivo `system-arm64-ab.img`.
Por último, agregue el archivo sin descomprimir del firmware a la ruta `AndroidGSI > moto_flash_tool_os > firmware `

[[https://github.com/arteaprogramar/MotoG60_AndroidGSI/blob/main/ss/ss2.PNG|alt=Structure]]


## Desbloquear Bootloader

En Windows:
- Necesitas instalar [Motorola_Mobile_Drivers_64bit](https://motorola-global-portal.custhelp.com/euf/assets/downloads/Motorola_Mobile_Drivers_64bit.msi)
- Seguir las instrucciones de [Motorola Unlock your Bootloader](https://motorola-global-portal.custhelp.com/app/standalone/bootloader/unlock-your-device-a)

[[https://github.com/arteaprogramar/MotoG60_AndroidGSI/blob/main/ss/ss3.PNG|alt=Structure]]

- Para ejecutar los comando es necesario abrir CMD en la ruta donde se creo `AndroidGSI`

```sh
.\platform-tools\adb #complemento
.\platform-tools\fastboot #complemento
```