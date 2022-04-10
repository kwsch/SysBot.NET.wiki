USB-Botbase can be used instead of sys-botbase if you are having trouble maintaining a stable Wi-Fi connection. Keep in mind that Wi-Fi can be unstable even if your internet speed is excellent.

## Setup  
To use USB-Botbase:

1. Download [usb-botbase.zip](https://github.com/Koi-3088/USB-Botbase/releases/tag/v2.2-usb) from Koi-3088's fork.
1. Download and use [Zadig](http://www.unitrunker.com/zadig.html) to install the libusbK driver for your Switch.
1. Download and install [libusb filters](http://www.mediafire.com/file/wdx5lu4c37sm1cv/libusb-win32-devel-filter-1.2.6.0.exe/file).
1. Copy the contents of the extracted `usb-botbase.7z` file to the root of your SD card. The `atmosphere` folder should be copied to where you see an existing `atmosphere` folder in root. Look in your SD card at the `atmosphere/contents/430000000000000B` directory to check that you did it correctly.  
    ![image](https://user-images.githubusercontent.com/30205550/125879551-974decdd-1670-4827-b5ae-6d77ab3ff0d1.png)  
    ![image](https://user-images.githubusercontent.com/30205550/125879574-afff72ae-0046-42de-b7fc-4cb47f09e4e7.png)  
1. Reboot to payload, boot back into Atmosphere, then connect your Switch via a USB cable to your computer.
1. Open Zadig, click on "Options" -> "List all devices".
1. Select "Nintendo Switch", choose libusbK, click "Replace/Reinstall". Your driver should now be libusbK instead of WinUSB.
1. Open the libusb filter wizard, click "Install a device filter", select your Nintendo Switch.
1. On your computer, go to ``Start > Device Manager``, scroll down until you see ``libusbK Devices``, right click your device, select ``Properties``, and make note of your USB port without the leading zeroes. This should be added to the configuration when setting up a bot.

Note: If you are only using USB-Botbase instead of sys-botbase, it is recommended to remove ldn_mitm. This sys-module is unnecessary since it is for Wi-Fi communications.

If you are having connection errors, it may be necessary to disconnect the USB cable from your Switch, reboot your Switch entirely, and then reconnect the cable.