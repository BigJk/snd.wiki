# [Zjiang ZJ-5890K Thermal Printer](http://www.zjiang.com/en/init.php/product/index?id=29)

<img src="https://i.ebayimg.com/images/g/TCgAAOSwf9RcpFRR/s-l400.jpg" width="200">

* **Printer Width:** 384
* **Printer Type:**
  * **Raw USB Printing:** Endpoint=``0416:5011:01``
  * **Windows Direct Printing:** Select Printer Name ([Setup](https://github.com/BigJk/snd/wiki/Printer-Setup#windows-generic-driver) or install Chinese Driver)
  * **CUPS:** Select Printer Name ([Setup](https://github.com/BigJk/snd/wiki/Printer-Setup#cups-for-linux-mac))
* **Explicit Initialization:** Off (or On when Direct USB Printing is used)
* **Force Standard Mode:** Off
* **Cut After Printing:** Off

## Notes

A lot of cheap 58mm printers you will find on Amazon and other shops are rebranded versions of this Printer. If your printer looks the same or is a generic 58mm printer try the above settings.

# [Zjiang ZJ-8330 Thermal Printer](http://www.zjiang.com/en/init.php/product/index?id=42)

<img src="https://www.bdstall.com/asset/product-image/giant_65476.jpg" width="220">

* **Printer Width:** 576
* **Printer Type:**
  * **Raw USB Printing:** Endpoint=``0416:5011:03``
  * **Windows Direct Printing:** Select Printer Name ([Setup](https://github.com/BigJk/snd/wiki/Printer-Setup#windows-generic-driver) or install Chinese Driver)
  * **CUPS:** Select Printer Name ([Setup](https://github.com/BigJk/snd/wiki/Printer-Setup#cups-for-linux-mac))
* **Explicit Initialization:** Off (or On when Raw USB Printing is used)
* **Force Standard Mode:** On
* **Cut After Printing:** On / Off

# Metapace T-1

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

## Notes

A cheap **DE-9 RS232-to-USB**, **DB-25 to DE-9 Adapter** and **DE-9 Null-Modem** will be needed to connect this serial printer to your PC.

**Connection:** Printer → DB-25 to DE-9 → DE-9 Null-Modem → DE-9 RS232-to-USB → PC

- https://en.wikipedia.org/wiki/RS-232
- https://en.wikipedia.org/wiki/Serial_cable
- https://en.wikipedia.org/wiki/Null_modem

# [BIXOLON SRP-350plusIII](https://bixoloneu.com/product/srp-350plusiii/)

<img src="https://bixolon.com/_upload/product/1562848974545471.png" width="220">

* **Printer Width:** 504
* **Printer Type:** Serial
* **Printer Type:**
  * **Windows Direct Printing:** Select Printer Name ([Setup](https://github.com/BigJk/snd/wiki/Printer-Setup#windows-generic-driver))
  * **Serial:** Follow ``Serial Windows`` notes below
* **Explicit Initialization:** On
* **Force Standard Mode:** On
* **Cut After Printing:** On / Off

## Notes

### Instructions: Serial Windows

**Attention:** **Windows Direct Printing** via the generic driver setup works on this printer, which means that this printer works without downloading any extra drivers. For completion sake the following instructions show how to use the BIXOLON COM 4 USB driver.

1. Download ``Software_BXLVCOM4USB_Driver_V2.5.5_EN`` from https://bixolon.com/download_view.php?idx=23
2. Install
3. Attach Printer to PC
4. Open the ``BIXOLON Virtual COM for USB Configuration Tool`` and assign the Printer a Port
5. Use the ``Assigned Port`` in S&D as Endpoint like ``COM3:57600_N81_0``