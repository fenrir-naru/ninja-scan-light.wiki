[[日本語がよいですか?|in_Japanese]]

# Introduction

<img src='https://raw.githubusercontent.com/fenrir-naru/ninja-scan-light/master/icon.png' width='400px' />

_NinjaScan-Light_ is an ultra-small (1.0 x 1.4 inch, approximately 26 x 36 mm) motion logger, which obtains 3-axis acceleration, 3-axis angular speed, 3-axis magnetic force, position, velocity, pressure, and temperature.

It consists of
  1. Silicon Laboratories [C8051F381](http://www.silabs.com/products/mcu/usb/pages/c8051f38x.aspx) MCU providing USB connectability,
  1. u-blox [NEO-6](http://www.u-blox.com/en/gps-modules/pvt-modules/previous-generations/neo-6-family.html) series GPS receiver,
  1. 6 DOF inertial sensor, Invensense [MPU-6000](http://invensense.com/jp/mems/gyro/mpu6000.html) (ver.1), or Invensense [MPU-9250](http://invensense.com/jp/mems/gyro/mpu9250.html) (ver.2),
  1. 3-axis magnetic sensor, Freescale [MAG3110](http://www.freescale.com/webapp/sps/site/prod_summary.jsp?code=MAG3110) (ver.1), or Invensense [MPU-9250](http://invensense.com/jp/mems/gyro/mpu9250.html) (ver2),
  1. Pressure and temperature sensor, Measurement specialties [MS5611](http://www.meas-spec.com/product/t_product.aspx?id=8503),
  1. Power management including Li-Ion battery charger, Linear Technology [LTC3550](http://www.linear.com/product/LTC3550), and
  1. MicroSD supporting SDHC/FAT32.

_NinjaScan-Light_ records motion data obtained with the above sensors into a log file named `log.dat`, whose format is defined in [[LogFile]].



# Current status
  * 18/Dec/2015 You can buy _NinjaScan-Light_ from [Switch science](https://international.switch-science.com/), [kit](https://international.switch-science.com/catalog/2364/) and [stand-alone](https://international.switch-science.com/catalog/2550/) versions (unofficial distribution).
  * 27/Mar/2015 Project home has been moved to github due to shutdowning of google code. 
  * 10/Jan/2015 _NinjaScan-Light2_ (_NinjaScan-Light_ ver.2) has been released. _NinjaScan-Light2_ is changed with a MPU-9250 inertial and magnetic combination sensor instead of MPU-6000 and MAG3110 of original _NinjaScan-Light_ (ver.1). _NinjaScan-Light2_ usage is completely the same as _NinjaScan-Light_.
  * 26/Aug/2014 ~~Unofficial distribution of _[[NinjaScan-Slim|NinjaScanSlim]]_ started by [@ina111](http://ina111.github.io/NinjaScan_GUI/).~~ (18/Dec/2015 update) currently suspended.
  * 20/Jul/2014 Add [a cute icon](http://ninja-scan-light.googlecode.com/svn/trunk/icon.png) drawn by @otokasey.
  * 29/Apr/2014 Release [tools for Raspberry Pi](https://drive.google.com/?usp=folder&authuser=0#folders/0ByrAl6X3Khv2MldDeXVFdTZaTGs).
  * 19/Apr/2014 Add _NinjaScan-Slim_, a little brother. Please see [[NinjaScanSlim|NinjaScanSlim]].
  * 03/Apr/2014 Add telemetry generator. Please see No.8 of [the below user guide](http://code.google.com/p/ninja-scan-light/#Ultra_quick_user_guide).
  * 26/Mar/2014 ~~You can buy _NinjaScan-Light_ from [@ina111](http://www.ina111.org/ninjascan-light) (unofficial distribution).~~ (18/Dec/2015 update) currently suspended.
  * 07/Mar/2014 Also published in [github](https://github.com/fenrir-naru/ninja-scan-light). The HEAD of the master branch in github ~~corresponds to r135 (on Google Code)~~ is automatically updated to the latest.
  * 03/Mar/2014 Schematics and board layout are also published in [upverter](https://upverter.com/fenrir-naru/f4fda479aaf5f178/ninja-scan-light/).
  * 01/Nov/2013 Everything is completed.
  * 25/Oct/2013 USB PID is officially allocated by Silicon Laboratories. The corresponding revision is r106 (on Google Code).
  * 22/Oct/2013 Board and Firmware are almost completed. Now under tuning and improving usability.

# Ultra quick user guide
  1. Insert a MicroSD(HC) card formatted with FAT16/32 into _NinjaScan-Light_ MicroSD socket.
  1. Turn on _NinjaScan-Light_. Two kinds of power sources are available: 1-cell Li-Ion battery or USB power connected with JST-ZH (CON1) or USB micro-B (CON2) connectors, respectively. The USB power is just power, which means you cannot use combination of an USB data cable and a PC. Combination of an USB battery and an USB cable is available.
  1. Wait to log. You can check running status with LED3. If everything is normal, LED3 blinks three times repeatedly.
  1. Turn off _NinjaScan-Light_. In the MicroSD(HC), you can find the log, whose file name is `log.dat`.
  1. No MicroSD reader? Don't worry. If you keep the MicroSD(HC) inserted and connect _NinjaScan-Light_ with a PC via an USB data cable, you can access `log.dat`. This is called as _USB MSC Mode_.
  1. No Li-Ion charger? Don't worry. If you keep the Li-Ion battery connected and connect _NinjaScan-Light_ with a PC via an USB cable, the battery will be charged. When the battery is fully charged, LED2 is turned off.
  1. Do you want to use _NinjaScan-Light_ as a sensor unit for a PC? Yes, you can get the sensor data immediately by connecting _NinjaScan-Light_ to the PC without MicroSD. _NinjaScan-Light_ is recognized as serial port, which will be installed with [CDC inf file](https://raw.githubusercontent.com/fenrir-naru/ninja-scan-light/master/firmware/inf/NinjaScanLight_CDC.inf), and its data format is defined in [[USBSerialDumpFormat|USBSerialDumpFormat]]. This is called as _USB CDC Mode_.
  1. Do you want to monitor _NinjaScan-Light_ via a wireless device such as XBee? Yes, data for telemetry is transmitted via MCU UART1 TX routed to CON3 9th pin. The data format also follows [[USBSerialDumpFormat|USBSerialDumpFormat]], and the data content is decimated A, M, P pages and G page only consisting of NAV-SOL. The UART1 specification is; 9600 bps (you can change it, see [Firmware 1.0 release note](https://github.com/fenrir-naru/ninja-scan-light/releases/tag/v1.0%2BFirmware)), 8-bit, no parity, 1 stop bit, and Hi / Low levels are 3.3 / 0 volts, respectively. CON3 2nd and 4th pins can be used as GND paired with the UART1 TX, while CON3 3rd pin can be used as VCC (+3.3V).

Please also see [[operation modes|OperationModes]].

# Board
## Hardware

<img src='https://raw.githubusercontent.com/fenrir-naru/ninja-scan-light/master/board/NinjaScanLight-layout.png' width='400px' />
Ver.1 Rev.B layout

<a href='https://github.com/fenrir-naru/ninja-scan-light/blob/master/board/NinjaScanLight-board_impl.jpg'><img src='https://raw.githubusercontent.com/fenrir-naru/ninja-scan-light/master/board/NinjaScanLight-board_impl-thumb.jpg' width='400px' /></a>
Ver.1 Rev.A (with Rev.B modification) photo

[EagleCAD](http://www.cadsoftusa.com/) files are available (ver.1 [schematics](https://github.com/fenrir-naru/ninja-scan-light/blob/master/board/NinjaScanLight.sch) and [layout](https://github.com/fenrir-naru/ninja-scan-light/blob/master/board/NinjaScanLight.brd), ver.2 [schematics](https://github.com/fenrir-naru/ninja-scan-light/blob/master/board/NinjaScanLight2.sch) and [layout](https://github.com/fenrir-naru/ninja-scan-light/blob/master/board/NinjaScanLight2.brd)). Its components are listed in [[here|BOM]]. The board design is published under [Creative Commons 3.0 BY-SA](http://creativecommons.org/licenses/by-sa/3.0/).

## Firmware
To build the firmware, install [sdcc](http://sdcc.sourceforge.net/) (testing with [ver 3.3.0 #8604](http://sourceforge.net/projects/sdcc/files/sdcc/3.3.0/) and patch; [sdcc build_script](https://github.com/fenrir-naru/ninja-scan-light/blob/master/scripts/build-sdcc.sh)), and just "make" at "firmware/ver1", or "firmware/ver2" when ver.2, directory of the downloaded [code](https://github.com/fenrir-naru/ninja-scan-light/tree/master/firmware). The generated firmware name is  `NinjaScanLight.hex`. The firmware code is published under [New BSD License](http://opensource.org/licenses/BSD-3-Clause) except for [Chan's Fatfs FAT file system](http://elm-chan.org/fsw/ff/00index_e.html). The official build binary is published in [github release page](https://github.com/fenrir-naru/ninja-scan-light/releases).

## How to download firmware into hardware
Connect a _NinjaScan-Light_ board and a PC via [USB debug adapter (UDA)](http://www.silabs.com/products/mcu/pages/usbdebug.aspx) or compatible one. The minimum required programming connections are summarized in the following table. Then, use [Flash Programming Utilities](http://www.silabs.com/products/mcu/Pages/8-bit-microcontroller-software.aspx#flash). Note: the board may not be recognized by a PC when an UDA is connected via USB hubs. UDA is recommended to connect a PC directly.

| **Signal** | **UDA side** | **_NinjaScan-Light_ board side** |
|:-----------|:-------------|:---------------------------------|
| C2D        | 4th pin      | CON3 5th pin                     |
| C2CK       | 7th pin      | CON3 6th pin                     |
| GND        | 3rd pin      | CON3 4th pin                     |

# Tools
<a href='https://travis-ci.org/fenrir-naru/ninja-scan-light'><img src='https://travis-ci.org/fenrir-naru/ninja-scan-light.svg?branch=master' /></a>
[![Build status](https://ci.appveyor.com/api/projects/status/6r6koh5rophe6yns?svg=true)](https://ci.appveyor.com/project/fenrir-naru/ninja-scan-light)
[![Download](https://api.bintray.com/packages/fenrir-naru/github/ninja-scan-light/images/download.svg) ](https://bintray.com/fenrir-naru/github/ninja-scan-light/_latestVersion#files)

This project provides two tools to analyze `log.dat` logged with _NinjaScan-Light_. One is _log\_CSV_, which parses log file and generate a CSV format text file, and the other is _log2ubx_, which also parses log file and divide GPS part into a UBX format binary file. 
[The tool code](https://github.com/fenrir-naru/ninja-scan-light/tree/master/tool) is also published under [New BSD License](http://opensource.org/licenses/BSD-3-Clause).

(17/Jun/2015 Update: Additional tool [_INS\_GPS_](https://github.com/fenrir-naru/ninja-scan-light/blob/master/tool/INS_GPS.cpp) is currently experimental. For expert, quick guide is in [INS\_GPS.cpp](https://github.com/fenrir-naru/ninja-scan-light/blob/master/tool/INS_GPS.cpp#L38). Part of _INS\_GPS_ code is published under [GPL ver.3](http://www.gnu.org/licenses/).)

The binaries for Windows is [windows.master.zip](https://bintray.com/fenrir-naru/github/ninja-scan-light/_latestVersion#files). How to use is seeing below.

```
# Generate A page information CSV from log.dat to the console
> log_CSV.exe log.dat --page=A 

# Generate A page information CSV in realtime from NinjaScan-Light connected via USB and recognized as COMx
> log_CSV.exe COMx --in_sylphide=on --page=A

> log2ubx.exe log.dat # Generate log.ubx file

# Transfer ubx information to COMy in realtime from NinjaScan-Light connected via USB and recognized as COMx
> log2ubx.exe COMx --in_sylphide=on --out=COMy
```

The last example is useful for combination use with software null-modems such as [com0com](http://sourceforge.net/projects/com0com/).

The binaries for [RaspberryPi](http://www.raspberrypi.org/) is [raspi.master.tar.gz](https://bintray.com/fenrir-naru/github/ninja-scan-light/_latestVersion#files). Its usage is almost same as the Windows one; the differences are 1) extensions are .out, not .exe, 2) /dev/ttyACM0 instead of COMx, and 3) require sudo execution when the source is /dev/ttyACM0.
