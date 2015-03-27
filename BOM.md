# Ver.2

The following electronics components are required to build your own board (Ver.2 Rev.A, R231 (on Google Code)).

<a href='https://github.com/fenrir-naru/ninja-scan-light/blob/master/board/NinjaScanLight2-layout_BOM.png'><img src='https://raw.githubusercontent.com/fenrir-naru/ninja-scan-light/master/board/NinjaScanLight2-layout_BOM.png' width='600px' /></a>

  * IC1 must be soldered before IC3, because IC1 has its bottom pad, which will be connected to the board with a via hidden by IC3.

| **Part** | **Value** | **Package** | **Multiple** |
|:---------|:----------|:------------|:-------------|
| C1       | 100u / 6V3 | 3216        | 1            |
| C2, C3, C18 | 1u / 16V  | 1005        | 3            |
| C4, C11, C21, C22 | 4.7u / 16V | 1608        | 2            |
| C5       | 22p / 16V | 1005        | 1            |
| C6, C7, C8, C10, C12, C19, C20 | 0.1u / 16V | 1005        | 7            |
| C9       | 0.01u / 16V | 1005        | 1            |
| CON1     | [JST B2B-ZR](http://www.digikey.jp/product-detail/ja/B2B-ZR%28LF%29%28SN%29/455-1657-ND/926564) |             | 1            |
| CON2     | [HRS ZX62-B-5PA(11)](http://www.digikey.jp/product-detail/ja/ZX62-B-5PA%2811%29/H11634CT-ND/1993369) |             | 1            |
| CON3     | [JST SM12B-SRSS-TB](http://www.digikey.jp/product-detail/ja/SM12B-SRSS-TB%28LF%29%28SN%29/455-1812-1-ND/926883) |             | 1            |
| D1       | [CDBU00340](http://www.digikey.jp/product-detail/ja/CDBU00340/641-1006-1-ND/1121128) | 1608        | 1            |
| IC1      | [LTC3550EDHC](http://www.linear.com/product/LTC3550) | DFN16BP     | 1            |
| IC2      | [MPU-9250](http://www.digikey.jp/product-detail/ja/MPU-9250/1428-1019-1-ND/4626450) | QFN24       | 1            |
| IC3      | [C8051F381-GQ](http://www.digikey.jp/product-detail/ja/C8051F381-GQ/336-2023-ND/2601837) | LQFP32      | 1            |
| J1       | 0 ohm     | 1608        | 1            |
| J2       | (NOP, [MS412FE](http://www.digikey.com/product-detail/en/MS412FE-FL26E/728-1053-ND/1889204) provision) | 1608        | -            |
| L1       | [LQH32CN](http://www.digikey.jp/product-detail/ja/LQH32CN2R2M53L/490-4056-1-ND/1016316) 2.2u | 3225        | 1            |
| L2       | [LQG15HS27NJ02](http://www.digikey.jp/product-detail/ja/LQG15HS27NJ02D/490-2628-1-ND/662908) 27n | 1005        | 1            |
| LED1     | Red       | 1608        | 1            |
| LED2     | Orange    | 1608        | 1            |
| LED3     | Green     | 1608        | 1            |
| LED4     | Blue      | 1608        | 1            |
| R1 (on Google Code), R2 (on Google Code), R14 (on Google Code), R16 (on Google Code) | 1K        | 1005        | 4            |
| R3 (on Google Code), R4 (on Google Code), R17 (on Google Code) | 2K        | 1005        | 3            |
| R5 (on Google Code) | 1.24K     | 1005        | 1            |
| R6 (on Google Code) | 680K      | 1005        | 1            |
| R7 (on Google Code) | 150K      | 1005        | 1            |
| R8 (on Google Code) | 10        | 1005        | 1            |
| R9 (on Google Code), R10 (on Google Code), R11 (on Google Code), R15 (on Google Code), R18 (on Google Code) | 10K       | 1005        | 5            |
| R12 (on Google Code), R13 (on Google Code) | 470       | 1005        | 2            |
| SW1      | [B3U-1000P](http://www.digikey.com/product-detail/en/B3U-1000P/SW1020CT-ND/1534357) |             | 1            |
| U1       | [DM3AT-SF-PEJM5](http://www.digikey.jp/product-detail/ja/DM3AT-SF-PEJM5/HR1964CT-ND/2533566) |             | 1            |
| U2 or U5 _(Note A, see below)_ | HRS [H.FL](http://www.digikey.jp/product-detail/ja/H.FL-R-SMT%2801%29/H9147-ND/211564) or [U.FL](http://www.digikey.jp/product-detail/ja/U.FL-R-SMT-1%2810%29/H11891CT-ND/2504612) |             | 1            |
| U3 _(Note B, see below)_ | u-blox [NEO-6M](http://www.aliexpress.com/wholesale?SearchText=NEO-6M+-control+-development+-tutorial+-antenna) or [NEO-6T](http://www.u-blox.com/en/gps-modules/u-blox-6-timing-module/neo-6t.html) |             | 1            |
| U4 _(Note C, see below)_ | [MS5611-01BA03](http://www.meas-spec.com/product/t_product.aspx?id=8503) | LGA8        | 1            |

  * _Note A_: U2 or U5 is alternative.
  * _Note B_: If you want to obtain GPS raw data presented by carrier phase and pseudo range, use NEO-6T.
  * _Note C_: If possible, [MS5611-01BA01](http://www.aliexpress.com/wholesale?SearchText=MS5611-01BA01), a previous version of MS5611-01BA03 and currently deprecated for new design, is recommended, because MS5611-01BA01 is easier to solder.

# Ver.1

The following electronics components are required to build your own board (Ver.1 Rev.B, R90 (on Google Code)).

<a href='https://github.com/fenrir-naru/ninja-scan-light/blob/master/board/NinjaScanLight-layout_BOM.png'><img src='https://raw.githubusercontent.com/fenrir-naru/ninja-scan-light/master/board/NinjaScanLight-layout_BOM.png' width='600px' /></a>

  * IC1 must be soldered before IC3, because IC1 has its bottom pad, which will be connected to the board with a via hidden by IC3.

| **Part** | **Value** | **Package** | **Multiple** |
|:---------|:----------|:------------|:-------------|
| C1       | 100u / 6V3 | 3216        | 1            |
| C2, C3, C16, C18 | 1u / 16V  | 1005        | 4            |
| C4, C11, C21, C22 | 4.7u / 16V | 1608        | 2            |
| C5       | 22p / 16V | 1005        | 1            |
| C6, C8, C9, C10, C12, C13, C14, C15, C17, C19, C20 | 0.1u / 16V | 1005        | 11           |
| C7       | 2200p / 16V | 1005        | 1            |
| CON1     | [JST B2B-ZR](http://www.digikey.jp/product-detail/ja/B2B-ZR%28LF%29%28SN%29/455-1657-ND/926564) |             | 1            |
| CON2     | [HRS ZX62-B-5PA(11)](http://www.digikey.jp/product-detail/ja/ZX62-B-5PA%2811%29/H11634CT-ND/1993369) |             | 1            |
| CON3     | [JST SM12B-SRSS-TB](http://www.digikey.jp/product-detail/ja/SM12B-SRSS-TB%28LF%29%28SN%29/455-1812-1-ND/926883) |             | 1            |
| IC1      | [LTC3550EDHC](http://www.linear.com/product/LTC3550) | DFN16BP     | 1            |
| IC2      | [MPU-6000](http://www.digikey.jp/product-detail/ja/MPU-6000/1428-1005-1-ND/4038006) | QFN24       | 1            |
| IC3      | [C8051F381-GQ](http://www.digikey.jp/product-detail/ja/C8051F381-GQ/336-2023-ND/2601837) | LQFP32      | 1            |
| IC4      | [MAG3110FCR](http://www.digikey.jp/product-detail/ja/MAG3110FCR1/MAG3110FCR1CT-ND/3524267) | DFN10       | 1            |
| J1       | 0 ohm     | 1608        | 1            |
| L1       | [LQH32CN](http://www.digikey.jp/product-detail/ja/LQH32CN2R2M53L/490-4056-1-ND/1016316) 2.2u | 3225        | 1            |
| L2       | [LQG15HS27NJ02](http://www.digikey.jp/product-detail/ja/LQG15HS27NJ02D/490-2628-1-ND/662908) 27n | 1005        | 1            |
| LED1     | Red       | 1608        | 1            |
| LED2     | Orange    | 1608        | 1            |
| LED3     | Green     | 1608        | 1            |
| LED4     | Blue      | 1608        | 1            |
| R1 (on Google Code), R2 (on Google Code), R14 (on Google Code) | 1K        | 1005        | 3            |
| R3 (on Google Code), R4 (on Google Code) | 2K        | 1005        | 2            |
| R5 (on Google Code) | 1.24K     | 1005        | 1            |
| R6 (on Google Code) | 680K      | 1005        | 1            |
| R7 (on Google Code) | 150K      | 1005        | 1            |
| R8 (on Google Code) | 10        | 1005        | 1            |
| R9 (on Google Code), R10 (on Google Code), R11 (on Google Code), R15 (on Google Code), R16 (on Google Code) | 10K       | 1005        | 5            |
| R12 (on Google Code), R13 (on Google Code) | 470       | 1005        | 2            |
| SW1      | [B3U-1000P](http://www.digikey.com/product-detail/en/B3U-1000P/SW1020CT-ND/1534357) |             | 1            |
| U1       | [DM3AT-SF-PEJM5](http://www.digikey.jp/product-detail/ja/DM3AT-SF-PEJM5/HR1964CT-ND/2533566) |             | 1            |
| U2 or U5 _(Note A, see below)_ | HRS [H.FL](http://www.digikey.jp/product-detail/ja/H.FL-R-SMT%2801%29/H9147-ND/211564) or [U.FL](http://www.digikey.jp/product-detail/ja/U.FL-R-SMT-1%2810%29/H11891CT-ND/2504612) |             | 1            |
| U3 _(Note B, see below)_ | u-blox [NEO-6M](http://www.aliexpress.com/wholesale?SearchText=NEO-6M+-control+-development+-tutorial+-antenna) or [NEO-6T](http://www.u-blox.com/en/gps-modules/u-blox-6-timing-module/neo-6t.html) |             | 1            |
| U4 _(Note C, see below)_ | [MS5611-01BA03](http://www.meas-spec.com/product/t_product.aspx?id=8503) | LGA8        | 1            |

  * _Note A_: U2 or U5 is alternative.
  * _Note B_: If you want to obtain GPS raw data presented by carrier phase and pseudo range, use NEO-6T.
  * _Note C_: If possible, [MS5611-01BA01](http://www.aliexpress.com/wholesale?SearchText=MS5611-01BA01), a previous version of MS5611-01BA03 and currently deprecated for new design, is recommended, because MS5611-01BA01 is easier to solder.