## I'm getting 'RAW USB Printing' errors, what to do?

If you get errors like ``Error: printer wasn't able to print: libusb: bad access [code -3]`` or ``Error: printer wasn't able to print: not supported [code -12]`` this can be related to other drivers interfering or S&D not having enough privilege's. You can try:

- Running S&D as Admin (Windows) or ``sudo`` (Mac, Linux)
- Switching the USB port and re-selecting it on the Device page
- Try using Direct Printing (Windows) or CUPS (Mac, Linux)
