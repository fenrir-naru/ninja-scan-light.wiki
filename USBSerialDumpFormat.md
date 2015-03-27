This page describes format of data stream via USB virtual serial port of _NinjaScan-Light_.

_NinjaScan-Light_ provides USB connectability with a PC, and one of its functions is to dump data to a PC via virtual serial port. The dumped data is the almost same as that will be recorded into a micro SD card when you use _NinjaScan-Light_ without a PC.

This function enables you to use _NinjaScan-Light_ as an external sensor of a PC. Moreover, the data is approximately simultaneously obtained from sensors and dumped to a PC. Thus, you can make an interactive application easily by using this function.

The dumped data almost follows the format of the data recorded into a micro SD card, however, there is little difference; the dumped data has header and footer in addition to the recorded data. This is helpful to separate the dumped data into _pages_, which mean units of information and whose definitions are indicated in [the log file format](LogFile.md). The structure of the dumped data is listed in the following.

| **Byte offset** | **Content** | **Description** |
|:----------------|:------------|:----------------|
| [0-1]           | 0xF7, 0xE0  | Header          |
| [2-3]           | (Count up sequence number) |  Unsigned, little endian |
| [4-35]          | _Page_      | see [the log file format](LogFile.md) |
| [36-37]         | CRC-16 calculated with byte offset [2-35] data | Footer          |

Note: This format is subset of [Sylphide Protocol](http://fenrir.naruoka.org/archives/000853.html).

Note2: This format can be parsed with the optional tool _log\_CSV_. For example,
```
log_CSV.exe COMn --direct_sylphide=on --page=A
```
will parse data transmitted via COMn from _NinjaScan-Light_, and display A page information CSV to console.