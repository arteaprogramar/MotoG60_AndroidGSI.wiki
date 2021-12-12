# How to install Android GSI 12 on Moto g60?

** Disclaimer **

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
