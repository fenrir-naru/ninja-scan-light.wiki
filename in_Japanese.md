(日本語版です。一次情報はその他の英文を参照してください。)

# はじめに

<img src='https://raw.githubusercontent.com/fenrir-naru/ninja-scan-light/master/icon.png' width='400px' />

_ちょっとすごいロガー_ (_NinjaScan-Light_) はとても小さい (1.0 x 1.4 インチ、おおよそ 26 x 36 mm) の動き計測を主としたロガーです。3軸加速度、3軸角速度、3軸地磁気、位置、速度、気圧、気温を記録することができます。

_ちょっとすごいロガー_ は、以下の部品によって構成されています。
  1. USB接続機能を備えた Silicon Laboratories [C8051F381マイコン](http://www.silabs.com/products/mcu/usb/pages/c8051f38x.aspx)
  1. u-blox社製 [NEO-6シリーズGPS受信機](http://www.u-blox.com/en/gps-modules/pvt-modules/previous-generations/neo-6-family.html)
  1. 6自由度(3軸加速度、3軸角速度)の慣性センサのInvensense社製 [MPU-6000](http://invensense.com/jp/mems/gyro/mpu6000.html) (ver.1)、またはInvensense社製 [MPU-9250](http://invensense.com/jp/mems/gyro/mpu9250.html) (ver.2)
  1. 3軸の地磁気センサのFreescale社製[MAG3110](http://www.freescale.com/webapp/sps/site/prod_summary.jsp?code=MAG3110)、またはInvensense社製 [MPU-9250](http://invensense.com/jp/mems/gyro/mpu9250.html) (ver.2)
  1. 大気圧および温度センサのMeasurement specialties社製[MS5611](http://www.meas-spec.com/product/t_product.aspx?id=8503)
  1. Li-Ion電池の充電機能を備えたLinear Technology社製パワー管理ICの [LTC3550](http://www.linear.com/product/LTC3550)、
  1. MicroSDHC、およびFAT32をサポートするMicroSDソケット

_ちょっとすごいロガー_ は上に挙げたデータをMicroSD上の`log.dat`というファイルに保管します。そのファイルの内容は[[LogFile]]のページを参照してください。



# 現在の進捗
  * 2015/10/30 ちょっとすごいロガーが非公式ですが [スイッチサイエンス](https://www.switch-science.com/catalog/2364/)から買えるようになりました([本体のみ](https://www.switch-science.com/catalog/2550/)もあります)。
  * 2015/3/27 Google Codeが閉鎖される予定とのことで、githubへの引っ越しをしました。
  * 2015/1/10 _ちょっとすごいロガー2_ (別名 _NinjaScan-Light2_ 、 _NinjaScan-Light_ ver.2)をリリースしました。_ちょっとすごいロガー2_ は、これまでの _ちょっとすごいロガー_ のMPU-6000とMAG3110の組み合わせを、MPU-9250単体に置き換えたものです。_ちょっとすごいロガー2_ の使い方は完全に _ちょっとすごいロガー_ と同じです。
  * 2014/8/26 ~~弟分の[[もうちょっとすごいロガー|NinjaScanSlim]]が非公式ですが [@ina111](http://ina111.github.io/NinjaScan_GUI/index_ja.html)から買えるようになりました。~~ (2015/7/3)販売休止
  * 2014/4/29 [Raspberry Pi用ツール](https://drive.google.com/?usp=folder&authuser=0#folders/0ByrAl6X3Khv2MldDeXVFdTZaTGs)を追加しました。
  * 2014/4/19 ちょっとすごいロガーの弟分である、[[もうちょっとすごいロガー|NinjaScanSlim]]を公開しました。
  * 2014/4/3 ちょっとすごいロガーを無線と組み合わせて使えるようにしました。下の大まかな使い方の8番目を見てみてください。
  * 2014/3/26 ~~ちょっとすごいロガーが非公式ですが [@ina111](http://www.ina111.org/ninjascan-light)から買えるようになりました。~~ (2015/7/3)販売休止
  * 2014/3/7 [github](https://github.com/fenrir-naru/ninja-scan-light)でも公開をはじめました。githubのmasterブランチのHEADは ~~r135に対応します~~ 自動更新で最新版に対応します。
  * 2014/3/3 [upverter](https://upverter.com/fenrir-naru/f4fda479aaf5f178/ninja-scan-light/)というサービスで回路図やレイアウトを見れるようにしてみました。
  * 2013/11/1 完成しました!
  * 2013/10/25 Silicon Laboratoriesによって、USBのProduct ID (PID)が _ちょっとすごいロガー_ 用に割り当てられました。r106の変更で反映しています。

# おおまかな使い方
  1. FAT16/32でフォーマットしたMicroSD(HC)を _ちょっとすごいロガー_のMicroSDソケットに挿入してください。
  1. _ちょっとすごいロガー_の電源を入れましょう。2通りの電源をサポートしています。1つはJST-ZH (CON1)に接続した1セルのLi-Ion電池です。もう一方はUSB micro-B (CON2)によるUSB電源ケーブルを使った給電です。USBケーブルを使ってPCと接続する場合、電源のみを供給し、データ通信を行わないケーブルを使用してください。そのようなケーブルがなくとも、USBケーブルで接続するタイプのバッテリを使うのが簡単です。
  1. ログを自動的に取り出します。LED3で動作状態をチェックできます。正常に動作していれば、LED3が3度チカチカ点滅する動作を約10秒おきに繰り返します。
  1. _ちょっとすごいロガー_の電源を切ってください。MicroSD(HC)には`log.dat`というファイルができているはずです。
  1. MicroSD(HC)リーダーがない場合も大丈夫です。MicroSD(HC)を _ちょっとすごいロガー_ に挿入したまま _ちょっとすごいロガー_ をUSBケーブル(データ通信も行うもの)でPCと繋いでみてください。 _ちょっとすごいロガー_ がディスクとして認識され、MicroSD(HC)の中の`log.dat`が読み込めます。
  1. Li-Ionバッテリの充電器をわざわざ用意する必要はありません。Li-Ionバッテリを _ちょっとすごいロガー_につないだまま、USBケーブルからも _ちょっとすごいロガー_ に給電することでLi-Ionバッテリが充電されます。バッテリが完全に充電されるとLED2が消えます。
  1. _ちょっとすごいロガー_ をPCのセンサユニットとして使うこともできます。MicroSD(HC)を挿入しないで _ちょっとすごいロガー_をPCとUSBケーブル(データ通信もできるもの)で接続してみてください _ちょっとすごいロガー_ が[ドライバファイル(inf)](https://raw.githubusercontent.com/fenrir-naru/ninja-scan-light/master/firmware/inf/NinjaScanLight_CDC.inf)を使うことでシリアルポートとして認識されます。そこには[[USBSerialDumpFormat|USBSerialDumpFormat]]で定義されたセンサデータがリアルタイムでPCに送られます。
  1. _ちょっとすごいロガー_ をXBeeなどの無線でモニタすることもできます。テレメトリ用のデータがCON3の9番ピンに引き出されたMCUのUART1 TXから送信されています。送信されるデータは[[USBSerialDumpFormat|USBSerialDumpFormat]]のフォーマットに準じ、その内容は間引きされたA, P, Mページ、およびNAV-SOLのみで構成されたGページです。UART1のスペックは 9600 bps(変更可, [ファームウェア 1.0 参考](https://github.com/fenrir-naru/ninja-scan-light/releases/tag/v1.0%2BFirmware))), 8-bit, no parity, 1 stop bitであり、信号のH/Lレベルは 3.3V / 0Vです。CON3の2番ピン、および4番ピンは、9番ピンに引き出されたUART1 TXと組み合わせて使うことができるGNDです。 CON3の3番ピンは無線のVCC(+3.3V)として使うことができます。

[[動作モード|OperationModes]]も参考にしてみてください。

# 基板
## ハード
<a href='https://github.com/fenrir-naru/ninja-scan-light/blob/master/board/NinjaScanLight-board_impl.jpg'><img src='https://raw.githubusercontent.com/fenrir-naru/ninja-scan-light/master/board/NinjaScanLight-board_impl-thumb.jpg' width='400px' /></a>
Ver.1 Rev.A基板の写真

<img src='https://raw.githubusercontent.com/fenrir-naru/ninja-scan-light/master/board/NinjaScanLight-layout.png' width='400px' />
Ver.1 Rev.B基板のアートワーク

基板をデザインしたソフトである[EagleCAD](http://www.cadsoftusa.com/)のデータファイルとして、ver.1 [回路図](https://github.com/fenrir-naru/ninja-scan-light/blob/master/board/NinjaScanLight.sch) ならびに [レイアウト](https://github.com/fenrir-naru/ninja-scan-light/blob/master/board/NinjaScanLight.brd)、およびver.2 [回路図](https://github.com/fenrir-naru/ninja-scan-light/blob/master/board/NinjaScanLight2.sch) ならびに [レイアウト](https://github.com/fenrir-naru/ninja-scan-light/blob/master/board/NinjaScanLight2.brd)を公開しています。必要となる部品は[[BOM|BOM]]にまとめてあります。基板のデータは[Creative Commons 3.0 BY-SA](http://creativecommons.org/licenses/by-sa/3.0/)のライセンスで公開します。

## ソフト
ハード上で動くソフトをビルドするには[sdcc](http://sdcc.sourceforge.net/) (テストは[sdcc ver 3.3.0 #8604](http://sourceforge.net/projects/sdcc/files/sdcc/3.3.0/)にパッチをあてたものを使っています、[ビルドスクリプト参照](https://github.com/fenrir-naru/ninja-scan-light/blob/master/scripts/build-sdcc.sh))をインストールして、ダウンロードした[コード](https://github.com/fenrir-naru/ninja-scan-light/tree/master/firmware)の"firmware/ver1"、または"firmware/ver2"(ver.2のとき)、ディレクトリで"make"してください。`NinjaScanLight.hex`または`NinjaScanLight2.hex`というファイルが生成されます。これらのコードは[ChanさんのFatfs FATファイルシステムのコード](http://elm-chan.org/fsw/ff/00index_e.html)を除いて、[New BSD License](http://opensource.org/licenses/BSD-3-Clause)で公開します。公式のビルド済みバイナリは[githubのrelease](https://github.com/fenrir-naru/ninja-scan-light/releases)にあります。

## ソフトをハードに焼きこむ方法
_ちょっとすごいロガー_ のハードをPCと[USB debug adapter (UDA)](http://www.silabs.com/products/mcu/pages/usbdebug.aspx)、またはその互換品を使って接続してください。最低限、以下の表にあげた接続をしてください。その後、[Flash Programming Utilities](http://www.silabs.com/products/mcu/Pages/8-bit-microcontroller-software.aspx#flash)を使って書き込んでください。UDAはUSBハブを介さず、直接PCと接続することをお勧めします。

| **信号名** | **UDA側** | **_ちょっとすごいロガー_ 側** |
|:--------------|:-----------|:-----------------------------------------|
| C2D           | 4番ピン | CON3 5番ピン                          |
| C2CK          | 7番ピン | CON3 6番ピン                          |
| GND           | 3番ピン | CON3 4番ピン                          |

# おまけツール

_ちょっとすごいロガー_ によって記録された`log.dat`を解析するためのおまけツールを2つほどつけておきます。1つは _log\_CSV_ で、可読性のあるCSVテキストフォーマットにログデータを変換するものです。もう一つは _log2ubx_ でGPS受信機からのデータに関連する部分のみを読み出し、UBXバイナリフォーマットに変換します。
[ツールのソースコード](https://github.com/fenrir-naru/ninja-scan-light/tree/master/tool)は[New BSD License](http://opensource.org/licenses/BSD-3-Clause)で公開します。

(17/Jun/2015 更新: 別のツールとして [_INS\_GPS_](https://github.com/fenrir-naru/ninja-scan-light/blob/master/tool/INS_GPS.cpp)がありますが、現在実験的に公開しています。上級者向けですが使い方は[INS\_GPS.cpp](https://github.com/fenrir-naru/ninja-scan-light/blob/master/tool/INS_GPS.cpp#L38)の中に書いてあります。 _INS\_GPS_ のコードの一部は [GPL ver.3](http://www.gnu.org/licenses/) で公開しています。)

Windows用バイナリは[リンク先のwindows.master.zip](https://bintray.com/fenrir-naru/github/ninja-scan-light/_latestVersion#files)に置いておきます。使い方は以下の例参照。

```
# Aページ情報をlog.datから標準出力にCSV形式で出力します
> log_CSV.exe log.dat --page=A 

# USBで接続されCOMxとして認識されたNinjaScan-Lightから、Aページ情報を標準出力にCSV形式で出力します
> log_CSV.exe COMx --in_sylphide=on --page=A

> log2ubx.exe log.dat # log.ubxファイルをlod.datから生成します。

# USBで接続されCOMxとして認識されたNinjaScan-Lightから、ubx情報をCOMyに出力します
> log2ubx.exe COMx --in_sylphide=on --out=COMy
```

最後の例では、ソフトウェアnull-modem(たとえば[com0com](http://sourceforge.net/projects/com0com/))と組み合わせて使用すると便利です。

[RaspberryPi](http://www.raspberrypi.org/)用のバイナリは[リンク先のraspi.master.tar.gz](https://bintray.com/fenrir-naru/github/ninja-scan-light/_latestVersion#files)です。使い方はWindows版とほぼ同じですが、以下の点が異なります。1) 拡張子は.exeではなく.out、2) COMxではなく/dev/ttyACM0、3) /dev/ttyACM0を引数に伴うときはsudoでの実行が必要です。
