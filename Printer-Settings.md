## [Zjiang ZJ-5890K Thermal Printer](http://www.zjiang.com/en/init.php/product/index?id=29)
* **Printer Width:** 384
* **Explicit Initialization:** Off (or On when Direct USB Printing is used)
* **Force Standard Mode:** Off
* **Cut After Printing:** Off
* **Direct USB Printing Endpoint**: 0416:5011:01

### Notes

A lot of cheap 58mm printers you will find on Amazon and other shops are rebranded versions of this Printer. If your printer looks the same or is a generic 58mm printer try the above settings.

## [Zjiang ZJ-8330 Thermal Printer](http://www.zjiang.com/en/init.php/product/index?id=42)
* **Printer Width:** 576
* **Explicit Initialization:** On
* **Force Standard Mode:** On
* **Cut After Printing:** On / Off
* **Direct USB Printing Endpoint**: 0416:5011:03

## Metaspace T-1
* **Printer Width:** 512
* **Printer Type:** Serial
* **Endpoint**: COM3:57600_N81
  * On Windows: COM3 needs to be changed to the COM port that the printer is registered
  * On Unix: COM3 should be replaced with /dev/cu.XXXXXX or something similar of the device
* **Explicit Initialization:** On
* **Force Standard Mode:** On
* **Cut After Printing:** On / Off