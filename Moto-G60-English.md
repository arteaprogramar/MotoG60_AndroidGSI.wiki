# How to install Android GSI 12 on Moto g60?

**Disclaimer**

The wiki aims to guide you to install Android GSI 12 on your Moto G60 but no I am not responsible if you get a brick.
Previous knowledge about installing Custom ROMs.
Be careful with the steps.

## Requirements

1. Have a computer (Windows or GNU Linux) / (Preferable GNULinux (Ubuntu 18+ or Fedora 32+))
2. Download the latest version of Moto G60 firmware (RRI31.Q1-42-xx-xx)
3. Download **PlatformTools** according to your computer's operating system
4. Download **Android 12 GSI (phhusson)**
5. Download **Moto_Flash_Tool**
6. Sort folder
7. Unlocking the bootloader
8. Install latest firmware version
9. Android GSI installation

## Download Firmware

Download latest firmware corresponding to your software channel.
[Moto G60 Hanoip](https://mirrors.lolinet.com/firmware/moto/hanoip/official/)

## Download Platform Tools

Download latest version of `platform-tools` according to your computer's operating system.

[Linux](https://dl.google.com/android/repository/platform-tools-latest-linux.zip)

[Windows](https://dl.google.com/android/repository/platform-tools-latest-windows.zip)

## Download Android GSI File

Personally, I recommend downloading `system-squeak-arm64-ab-vndklite-gapps-secure.img.xz` version.
Go to [AOSP 12.0] (https://github.com/phhusson/treble_experimentations/releases) and download the version of your choice.

**Note: Moto G60 is a device with ARM64 architecture with AB dynamic partition, therefore GSI must have a name similar to system-arm64-ab.img.xz**

[[https://github.com/arteaprogramar/MotoG60_AndroidGSI/blob/main/ss/ss1.PNG|alt=AOSP Release]]


## Download Moto Flash Tool from Vachounet

`Moto_Flash_Tool` is a tool for Windows or Linux that aims to flash our firmware. Download the latest version

[MotoFlashTool - Windows](https://androidfilehost.com/?fid=2188818919693746287)

[MotoFlashTool - Linux](https://androidfilehost.com/?fid=2188818919693746288)

## Sort folders

Unzip `platform-tools.zip`,` moto_flash_tool_os_v0.x.y.zip` and GSI `system-arm64-ab.img.xz`

Generate a folder in the location of your choice with name `AndroidGSI`.
Inside `AndroidGSI` paste the unzipped `platform-tools` and `moto_flash_tool_os` folders, also generate a new `system_gsi` folder where you will paste the `system-arm64-ab.img` file.
Finally, add the unzipped firmware file to the path `AndroidGSI> moto_flash_tool_os> firmware`

[[https://github.com/arteaprogramar/MotoG60_AndroidGSI/blob/main/ss/ss2.PNG|alt=Structure]]

## Unlock Bootloader

On Windows:
- You need to install [Motorola_Mobile_Drivers_64bit] (https://motorola-global-portal.custhelp.com/euf/assets/downloads/Motorola_Mobile_Drivers_64bit.msi)
- Follow the instructions of [Motorola Unlock your Bootloader] (https://motorola-global-portal.custhelp.com/app/standalone/bootloader/unlock-your-device-a)

On Linux:
- Follow the instructions of [Motorola Unlock your Bootloader] (https://motorola-global-portal.custhelp.com/app/standalone/bootloader/unlock-your-device-a)

[[https://github.com/arteaprogramar/MotoG60_AndroidGSI/blob/main/ss/ss3.PNG|alt=Structure]]

**Note**

- To execute commands it's necessary to open CMD in the path `AndroidGSI`

```sh

# Windows
..\platform-tools\adb #complemento
..\platform-tools\fastboot #complemento

# Linux
$ su
$ ../platform-tools/adb #complemento
$ ../platform-tools/fastboot #complemento
```

## Install latest version of firmware with Moto Flash Tool

- Windows
Inside `AndroidGSI` open CMD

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

- How to use MotoFlashTool?

[[https://github.com/arteaprogramar/MotoG60_AndroidGSI/blob/main/ss/ss4.PNG|alt=MotoTool]]

- Connect your device in Android (with USB debugging enabled) or in bootloader mode

- Launch the tool

- Put any existing firmwares you may already have downloaded in the firmware folder or use the Check firmwares for my device from main menu to download one

-Use Flash firmware from main menu to start flash process by selected a folder if firmware is already unpack or a firmware file to start unpack and flash process

[[https://github.com/arteaprogramar/MotoG60_AndroidGSI/blob/main/ss/ss5.PNG|alt=MotoTool]]

- Restart Moto G60

**Note: Disconnect Moto G60 after `MotoFlashTool` asks about deleting user data and you select ok.**

## How to install Android GSI on Moto G60?

Make sure you have an ARM64 architecture Android System image with AB dynamic partition `system-arm64-ab.img`.

- Go to `AndroidGSI`
- Download `product_gsi.img` [Download] (https://github.com/arteaprogramar/MotoG60_AndroidGSI/raw/main/ss/product_gsi.img) and copy to` AndroidGSI> system_gsi`
- Connect your device in Android (with USB debugging enabled) or in bootloader mode

Windows
- CMD

```sh
AndroidGSI> cd system_gsi
AndroidGSI> ..\platform-tools\adb reboot bootloader
AndroidGSI> ..\platform-tools\fastboot --set-active=a
AndroidGSI> ..\platform-tools\fastboot reboot fastboot
AndroidGSI> ..\platform-tools\fastboot flash product product_gsi.img
AndroidGSI> ..\platform-tools\fastboot flash system filename.img
AndroidGSI> ..\platform-tools\fastboot erase userdata
AndroidGSI> ..\platform-tools\fastboot reboot
```

Linux
- Terminal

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

Note: The first start takes approximately 3-4 minutes, it's possible that the screen flashed, if is your case just restart the phone (turn off and turn on).