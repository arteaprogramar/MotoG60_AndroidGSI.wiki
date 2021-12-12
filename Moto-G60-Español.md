# ¿Cómo instalar Android GSI 12 en el Moto g60?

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
8. Instalar última versión del firmware
9. Instalación de Android GSI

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

En Linux:
- Seguir las instrucciones de [Motorola Unlock your Bootloader](https://motorola-global-portal.custhelp.com/app/standalone/bootloader/unlock-your-device-a)

[[https://github.com/arteaprogramar/MotoG60_AndroidGSI/blob/main/ss/ss3.PNG|alt=Structure]]

**Nota**

- Para ejecutar los comando es necesario abrir CMD en la ruta donde se creo `AndroidGSI`

```sh

# Windows
.\platform-tools\adb #complemento
.\platform-tools\fastboot #complemento

# Linux
$ su
$ platform-tools/adb #complemento
$ platform-tools/fastboot #complemento
```

## Instalar última versión del firmware con Moto Flash Tool

- Windows
Dentro de `AndroidGSI` abrir CMD 

```sh
AndroidGSI> dir

# 12/12/2021  12:47 p. m.    <DIR>          .
# 12/12/2021  12:47 p. m.    <DIR>          ..
# 03/03/2021  04:52 a. m.    <DIR>          moto_flash_tool_windows
# 12/12/2021  12:46 p. m.    <DIR>          platform-tools
# 12/12/2021  12:48 p. m.    <DIR>          system_gsi

AndroidGSI> cd moto_flash_tool_windows
AndroidGSI> .\moto_flash_tool-win.exe
```

- Linux
Dentro de `AndroidGSI` abrir terminal 

```sh
$ su
$ cd moto_flash_tool_linux
$ ./moto_flash_tool-linux
```

- ¿Cómo usar MotoFlashTool?

[[https://github.com/arteaprogramar/MotoG60_AndroidGSI/blob/main/ss/ss4.PNG|alt=MotoTool]]

- Conecte su dispositivo en Android (con depuración USB habilitada) o en modo cargador de arranque
- Ponga cualquier firmware existente que ya haya descargado en la carpeta de firmware.
- Utilice el firmware Flash del menú principal para iniciar el proceso flash seleccionando una carpeta si el firmware ya está descomprimido o un archivo de firmware para iniciar el proceso de descompresión y flash

[[https://github.com/arteaprogramar/MotoG60_AndroidGSI/blob/main/ss/ss5.PNG|alt=MotoTool]]

- Reiniciar Moto G60

**Nota: Desconectar MotoG60 después de que `MotoFlashTool` pregunte sobre eliminar datos del usuario y usted seleccione aceptar.**

## ¿Cómo instalar Android GSI en el Moto G60?

Asegúrese de contar con una imagen del Sistema Android con arquitectura ARM64 con partición dinámica AB `system-arm64-ab.img`.

- Ir a `AndroidGSI` 
- Descargar `product_gsi.img` [Download](https://github.com/arteaprogramar/MotoG60_AndroidGSI/raw/main/ss/product_gsi.img) y copiarlo en `AndroidGSI > system_gsi`
- Conecte su dispositivo en Android (con depuración USB habilitada) o en modo cargador de arranque

Windows
- Abrir CMD

```sh
AndroidGSI> cd system_gsi
system_gsi> ..\platform-tools\adb reboot bootloader
system_gsi> ..\platform-tools\fastboot --set-active=a
system_gsi> ..\platform-tools\fastboot reboot fastboot
system_gsi> ..\platform-tools\fastboot flash product product_gsi.img
system_gsi> ..\platform-tools\fastboot flash system filename.img
system_gsi> ..\platform-tools\fastboot erase userdata
system_gsi> ..\platform-tools\fastboot reboot
```

Linux
- Abrir terminal

```sh
$ su
$ cd system_gsi
$ ../platform-tools/adb reboot bootloader
$ ../platform-tools/fastboot --set-active=a
$ ../platform-tools/fastboot reboot fastboot
$ ../platform-tools/fastboot flash product product_gsi.img
$ ../platform-tools/fastboot flash system filename.img
$ ../platform-tools/fastboot erase userdata
$ ../platform-tools/fastboot reboot
```

Nota: El primer inicio tarda aproximadamente 3-4 minutos, además es posible que la pantalla parpadeé, si ese es su caso solo reinicie el teléfono (apagar y prender).