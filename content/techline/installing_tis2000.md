---
sort: 300
---
# Installing TIS2000

This page describes how to install TIS2000 for SAAB, version 2.2008. Other versions work in a similar way.

## What you need

*   The TIS2000 installation files
*   A computer with an older Windows version, see [Computer requirements](/content/techline/aftermarket_infrastructure_guidelines.html)
*   Administrator rights
*   The hardware key (dongle) of TIS2000, a plug that shows that you have a licence. The older type goes into the parallel port (LPT).
*   The [USB-to-serial adapter](/content/tech2/tech2_using/connecting_to_techline/usb-to-serial/), if the computer has no serial port. Install it first, so that you know the COM port.

## Installing

1.  Open the folder `\TIS2000\Saab TIS2000 2.2008\cosids`.
2.  Run `SETUP.EXE`.
3.  Choose your language.
4.  Choose the folder. The default is `C:\Program Files\cosids`.
5.  Choose the serial port that you use for the Tech2. The default is `COM1`. With a USB-to-serial adapter it is usually a different number.
6.  Choose the port of the hardware key, for example `LPT`.
7.  Choose `Standalone` as the installation mode. This means that everything is on this computer.
8.  Wait until the installation is finished.
9.  Open `ReadMe!.TXT` and carry out the steps in it.

## Testing

1.  [Connect the Tech2 to the computer](/content/tech2/tech2_using/connecting_to_techline/) and switch it on.
2.  Start TIS2000 and check that it finds the Tech2.
3.  Do you have a SAAB? Then also test [security access](/content/technical_procedures/saab/security_access.html).

## It doesn't work

| Problem | What to check |
| --- | --- |
| The installation doesn't start | The Windows version. TIS2000 needs an older 32-bit version. |
| TIS2000 doesn't find the Tech2 | Whether you chose the right COM port. Then follow [these steps](/content/tech2/tech2_using/connecting_to_techline/#it-doesnt-work). |
| TIS2000 asks for the hardware key | Whether the key is plugged in, and whether you chose the right port |

When everything works, you can [write a memory card with TIS2000](/content/tech2_pcmcia/writing_pcmcia_cards/writing_pcmcia_using_tis2000.html).
