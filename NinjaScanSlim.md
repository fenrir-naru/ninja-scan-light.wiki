# Introduction

<img src='https://raw.githubusercontent.com/fenrir-naru/ninja-scan-light/master/icon_NinjaScan-Slim.png' width='400px' />

_NinjaScan-Slim_ is an extream-small (0.6 x 1.6 inch, approximately 15 x 41 mm) motion logger, which is smaller than _[NinjaScan-Light](https://github.com/fenrir-naru/ninja-scan-light/wiki)_.
It consists of
1) Silicon Laboratories [C8051F381](http://www.silabs.com/products/mcu/usb/pages/c8051f38x.aspx) MCU providing USB connectability,
2) u-blox [MAX-7](http://www.u-blox.com/en/gps-modules/pvt-modules/max-7.html) series GPS receiver with an internal antenna,
3) 6 DOF inertial sensor, Invensense [MPU-6000](http://invensense.com/jp/mems/gyro/mpu6000.html),
4) 3-axis magnetic sensor, Freescale [MAG3110](http://www.freescale.com/webapp/sps/site/prod_summary.jsp?code=MAG3110),
5) Pressure and temperature sensor, Measurement specialties [MS5611](http://www.meas-spec.com/product/t_product.aspx?id=8503),
6) Power management including Li-Ion battery charger, Linear Technology [LTC4080](http://www.linear.com/product/LTC4080), and
7) MicroSD supporting SDHC/FAT32.

The major differences between _NinjaScan-Slim_ and _NinjaScan-Light_ are
  * their size; _NinjaScan-Slim_ is smaller.
  * GPS antenna; _NinjaScan-Slim_ is integrated with an internal antenna as well as supporting an external antenna (optional), while _NinjaScan-Light_ must be used with an external antenna.
  * connectability; _NinjaScan-Light_ can provide data for telemetry, however, _NinjaScan-Slim_ cannot.
The other functions are the same. Both firmware are identical.

<img src='https://raw.githubusercontent.com/fenrir-naru/ninja-scan-light/master/board/NinjaScanSlim_RevB_with_battery.jpg' width='400px' />
Photo of _NinjaScan-Slim_ Rev.B (latest) with LiPo battery.

# Board

<a href='https://github.com/fenrir-naru/ninja-scan-light/blob/master/board/NinjaScanSlim-layout.png'><img src='https://raw.githubusercontent.com/fenrir-naru/ninja-scan-light/master/board/NinjaScanSlim-layout.png' width='300px' /></a>

[EagleCAD](http://www.cadsoftusa.com/) files are available ([schematics](https://github.com/fenrir-naru/ninja-scan-light/blob/master/board/NinjaScanSlim.sch) and [layout](https://github.com/fenrir-naru/ninja-scan-light/blob/master/board/NinjaScanSlim.brd)).

## BOM
<a href='https://github.com/fenrir-naru/ninja-scan-light/blob/master/board/NinjaScanSlim-layout_BOM.png'><img src='https://raw.githubusercontent.com/fenrir-naru/ninja-scan-light/master/board/NinjaScanSlim-layout_BOM.png' width='300px' /></a>

  * IC1 must be soldered before IC4, because IC1 has its bottom pad, which will be connected to the board with a via hidden by IC4.

| **Part** | **Value** | **Package** | **Multiple** |
|:---------|:----------|:------------|:-------------|
| ANT1     | [Pulse W3011A](http://www.digikey.jp/product-detail/ja/W3011A/553-1671-1-ND/2499002) |             | 1            |
| C1, C3, C4, C5, C12 | 4.7u / 16V | 1608        | 5            |
| C2       | 10p / 16V | 1005        | 1            |
| C6, C9, C10, C11, C13, C14, C15, C16, C18, C20, C21 | 0.1u / 16V | 1005        | 11           |
| C7       | 2200p / 16V | 1005        | 1            |
| C8       | (No-pop)  | 1005        | 0            |
| CON1     | [JST B2B-ZR](http://www.digikey.jp/product-detail/ja/B2B-ZR%28LF%29%28SN%29/455-1657-ND/926564) |             | 1            |
| CON2     | [HRS ZX62-B-5PA(11)](http://www.digikey.jp/product-detail/ja/ZX62-B-5PA%2811%29/H11634CT-ND/1993369) |             | 1            |
| IC1      | [LTC4080EDD](http://www.linear.com/product/LTC4080) | DFN10BP     | 1            |
| IC2      | (No-pop)  | SC89-6      | 0            |
| IC3      | [MPU-6000](http://www.digikey.jp/product-detail/ja/MPU-6000/1428-1005-1-ND/4038006) | QFN24       | 1            |
| IC4      | [C8051F381-GM](http://www.digikey.jp/product-detail/ja/C8051F381-GM/336-2022-ND/2601838) | QFN32       | 1            |
| IC5      | [MAG3110FCR](http://www.digikey.jp/product-detail/ja/MAG3110FCR1/MAG3110FCR1CT-ND/3524267) | DFN10       | 1            |
| L1       | [FLF3215T-100M](http://www.digikey.jp/product-detail/ja/FLF3215T-100M/445-4847-1-ND/2093461) 10u | 3225        | 1            |
| L2       | (No-pop)  | 1005        | 0            |
| LED1     | Red       | 1608        | 1            |
| LED2     | Orange    | 1608        | 1            |
| LED3     | Green     | 1608        | 1            |
| LED4     | Blue      | 1608        | 1            |
| R1 (on Google Code), R2 (on Google Code), R13 (on Google Code) | 1K        | 1005        | 3            |
| R3 (on Google Code) | 470K      | 1005        | 1            |
| R4 (on Google Code) _(Note A, see below)_, R9 (on Google Code), R10 (on Google Code) | 2K        | 1005        | 3            |
| R5 (on Google Code) | 150K      | 1005        | 1            |
| R6 (on Google Code) | 10K       | 1005        | 1            |
| R7 (on Google Code), R8 (on Google Code) | (No-pop)  | 1005        | 0            |
| R11 (on Google Code), R12 (on Google Code) | 470       | 1005        | 2            |
| U1       | [ST1W008S4BR1500](http://www.digikey.jp/product-detail/ja/ST1W008S4BR1500/670-2345-1-ND/2044305) |             | 1            |
| U2       | u-blox [MAX-7Q](http://www.aliexpress.com/w/wholesale-max%25252d7q.html?SearchText=max-7q&CatId=0&shipCountry=jp&SortType=price_asc&filterCat=4099,515,523&groupsort=1) |             | 1            |
| U3       | (No-pop)  |             | 0            |
| U4 _(Note B, see below)_ | [MS5611-01BA03](http://www.meas-spec.com/product/t_product.aspx?id=8503) | LGA8        | 1            |


  * _Note A_: LTC4080, the power management IC, has a function of over-charging protection. Its maximum time of continuous charging operation is approximately 4.5 hr. Thus, R4 (on Google Code), which regulates charging current, value will be configured based on capacity of battery to be used and [LTC4080](http://www.linear.com/product/LTC4080) datasheet description.
  * _Note B_: If possible, [MS5611-01BA01](http://www.aliexpress.com/wholesale?SearchText=MS5611-01BA01), a previous version of MS5611-01BA03 and currently deprecated for new design, is recommended, because MS5611-01BA01 is easier to solder.