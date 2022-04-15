## [Zjiang ZJ-5890K Thermal Printer](http://www.zjiang.com/en/init.php/product/index?id=29)

<img src="https://i.ebayimg.com/images/g/TCgAAOSwf9RcpFRR/s-l400.jpg" width="200">

* **Printer Width:** 384
* **Explicit Initialization:** Off (or On when Direct USB Printing is used)
* **Force Standard Mode:** Off
* **Cut After Printing:** Off
* **Direct USB Printing Endpoint**: 0416:5011:01

### Notes

A lot of cheap 58mm printers you will find on Amazon and other shops are rebranded versions of this Printer. If your printer looks the same or is a generic 58mm printer try the above settings.

## [Zjiang ZJ-8330 Thermal Printer](http://www.zjiang.com/en/init.php/product/index?id=42)

<img src="https://www.bdstall.com/asset/product-image/giant_65476.jpg" width="220">

* **Printer Width:** 576
* **Explicit Initialization:** On
* **Force Standard Mode:** On
* **Cut After Printing:** On / Off
* **Direct USB Printing Endpoint**: 0416:5011:03

## Metapace T-1

<img src="https://kassen.net/images/product_images/original_images/Metapace_T-3.jpg" width="220">

* **Printer Width:** 504
* **Printer Type:** Serial
* **Endpoint**: ``COM3:57600_N81_2``
  * On Windows: ``COM3`` needs to be changed to the COM port that the printer is registered
  * On Unix: ``COM3`` should be replaced with ``/dev/tty.XXXXXX`` or something similar of the device
  * **Warning:** Old serial printer tend to have small buffer. The ``_2`` indicates that a wait of 2 seconds will occur before each data chunk will be sent to the printer. If the printer doesn't finish printing try to increase this value! It seems on Windows a 0 works but on Unix systems a 2 second delay is needed.
* **Explicit Initialization:** On
* **Force Standard Mode:** On
* **Cut After Printing:** On / Off

### Notes

A cheap **DE-9 RS232-to-USB**, **DB-25 to DE-9 Adapter** and **DE-9 Null-Modem** will be needed to connect this serial printer to your PC.

**Connection:** Printer → DB-25 to DE-9 → DE-9 Null-Modem → DE-9 RS232-to-USB → PC

- https://en.wikipedia.org/wiki/RS-232
- https://en.wikipedia.org/wiki/Serial_cable
- https://en.wikipedia.org/wiki/Null_modem
