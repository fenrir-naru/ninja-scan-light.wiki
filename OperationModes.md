There are three operation modes for _NinjaScanLight_.

<img src='https://raw.githubusercontent.com/fenrir-naru/ninja-scan-light/master/firmware/misc/ninja-scan-modes.png' width='400px' />

  * If USB is inactive, **_logging mode_** is invoked. In this mode, data is recoded for `log.dat` file when a MicroSD is inserted.
  * If USB is active and a MicroSD is inserted, **_USB MSC mode_** is invoked. In this mode, you can access `log.dat` from a device connecting to _NinjaScanLight_ via USB.
  * If USB is active and a MicroSD is not inserted, **_USB CDC mode_** is invoked. In this mode, data is dumped to device connecting to _NinjaScanLight_ via USB.

In every mode truncated data can be obtained from MCU UART1 TX pin for telemetry, which will be transmitted via wireless device such as XBee.