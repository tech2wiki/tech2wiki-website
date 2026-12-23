---
sort: 500
---
# USB-to-serial compatibility list

![USB to serial adapter with a DB9 connector](usb2serial_01.png)

A USB-to-serial adapter gives your computer the serial port that the Tech2 needs. Not every adapter works. These lists show which ones other users have tested.

{% include list.liquid all=true %}

## Choosing an adapter

*   Choose a model from the list of working adapters, if you can still get it.
*   GM recommends the brand Keyspan. This is the USA-19HS, now sold by Tripp Lite.
*   Adapters with an FTDI chip are listed several times as working without problems.
*   The connector must be a male DB9 with nine pins. The DB9 adapter of the Tech2 fits on that.
*   The chip is more important than the brand. Manufacturers sometimes change the chip without changing the model name.

## Installing the adapter

1.  Check first whether there is a driver for your Windows version. Older chips are sometimes no longer supported.
2.  Install the driver from the manufacturer of the adapter or the chip.
3.  Plug in the adapter.
4.  Open Device Manager in Windows and look under `Ports (COM & LPT)`. The adapter must be there without a warning sign. Remember the number of the COM port.
5.  Choose the same COM port in the software.

Use the same USB port each time. In another USB port, Windows can give the adapter a different COM number.

### Changing the COM number

Does the software not show your COM port? Older programs sometimes only know the lower numbers.

1.  Right-click the adapter in Device Manager and choose `Properties`.
2.  Open the `Port Settings` tab and click `Advanced`.
3.  Choose a low number that isn't in use, and restart the software.

Not every driver has this setting.

### Using a virtual machine

Connect the USB adapter itself to the virtual machine, and install the driver there. Two adapters in the list were tested this way with VMware.

## Adding your adapter

Help other Tech2 owners and share whether your adapter works. [Report it on GitHub]({{ site.repo }}issues) with:

*   the brand and model
*   the chip, the driver version and your Windows version
*   the software you used, and what worked: writing cards, TIS or SPS

Don't know which chip is in your adapter? You can look it up with [USBDeview](/assets/tools/usb_deview_v2.52.zip) from [Nirsoft](https://www.nirsoft.net/utils/usb_devices_view.html). The columns `VendorID` and `ProductID` identify it:

| VendorID | Chip manufacturer |
| --- | --- |
| 0403 | FTDI |
| 067b | Prolific (PL-2303) |
| 1a86 | WCH (CH340) |

Some brands use a number of their own, so your adapter can show something else.
