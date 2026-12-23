---
sort: 150
---
# Computer requirements

You don't need a new or fast computer for the Tech2. The version of Windows and the connection to the Tech2 matter most. A fast internet connection isn't necessary for the software in the first table.

## Which Windows version?

| Software | Windows | Connection |
| --- | --- | --- |
| [GlobalTIS](/content/techline/installing_globaltis.html) | Windows XP or 7, 32-bit | Serial port to the Tech2 |
| [TIS2000](/content/techline/installing_tis2000.html) | An older 32-bit version, such as Windows XP | Serial port to the Tech2 |
| [Tech2Win](/content/tech2win/tech2win_installing/) | Windows XP or later. Also tested on Windows 10, 64-bit. | An interface such as the GM MDI, connected to the car |

Tech2Win takes the place of the Tech2. You don't need a Tech2 for it, but you do need an interface.

## What else do you need?

*   __A serial port or a USB-to-serial adapter__, to connect the Tech2. Not every adapter works, see the [compatibility list](/content/tech2/tech2_using/connecting_to_techline/usb-to-serial/).
*   __Administrator rights__, to install the software and drivers.
*   __Power__: connect a laptop to its power supply while you write a memory card, and switch off sleep mode.
*   __A PCMCIA slot__, only if you want to write memory cards directly in the computer. See [PCMCIA slot compatibility](/content/tech2_pcmcia/pcmcia_slot_compatibility/).

## No old computer?

You can install an older Windows version in a virtual machine on a newer computer. Connect the USB-to-serial adapter to the virtual machine and install its driver there. Two adapters in the [compatibility list](/content/tech2/tech2_using/connecting_to_techline/usb-to-serial/usb2serial_working.html) were tested this way.

A second-hand laptop with its own serial port and a PCMCIA slot is also a good choice, because you then don't need any adapters.

## Using an old Windows version safely

Windows XP, 7 and 10 no longer get regular security updates.

*   Use the computer or virtual machine only for the Tech2.
*   Disconnect it from the internet when you don't need it.
*   Don't use it for e-mail or banking.
*   Make a copy of the hard disk or virtual machine when everything works. You can then go back to it if something goes wrong.

## GM online services

Garages that use the current online software of GM, such as Techline Connect, have to meet stricter requirements. GM asks for Windows 11 Professional, 64-bit, and no longer supports Windows 10 for this.

You don't need this if you only use a Tech2 with the software on this wiki. The full requirements are in these documents:

*   [Current GM guidelines (PDF)](https://gsi.ext.gm.com/userguides/Aftermarket%20Infrastructure%20Guideline%20v1.0.pdf), on the website of GM
*   [Guidelines from January 2021 (PDF)](aftermarket_infrastructure_guideline_v1.0.pdf), for older software
