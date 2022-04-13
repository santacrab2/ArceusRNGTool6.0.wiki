****How to use USB mode****
- Download the "hybrid" USB-Botbase. This "hybrid" version comes with a config file which is set to "wifi" by default. Just change it to "USB".
- Download and use [Zadig](http://www.unitrunker.com/zadig.html) to install the libusbK driver for your Switch.
- Download and install the [libusb filters](http://www.mediafire.com/file/wdx5lu4c37sm1cv/libusb-win32-devel-filter-1.2.6.0.exe/file).
- Copy the contents of the extracted USB-Botbase folder to the root of your SD card.
- Reboot to payload, boot back into Atmosphere. After a short while, the right JoyCon should blink blue. Once it does, connect your Switch via a USB cable to your computer. If there's no blinking light, go back to step #4.
- Open Zadig, click on "Options" -> "List all devices".
- Select "Nintendo Switch", choose libusbK, click "Replace/Reinstall". Your driver should now be libusbK instead of WinUSB.
- Open the libusb filter wizard, click "Install a device filter", select your Switch.
- Start Pokémon Legends Arceus.
- On your computer open Device Manager, scroll down until you see "libusbK Devices", right click your device, select "Properties", make note of your USB port (without the leading zeroes).

![](https://camo.githubusercontent.com/1737b56cfea86bbd2dbb4b448aa6178ded94b7b98fc78bb1a173e96bf52c7741/68747470733a2f2f692e696d6775722e636f6d2f415762347462512e706e67)

- Start the ArceusRNGTool exe, change the drop down menu to USB and type your port number(without the leading zeroes) into the IP box and press connect.