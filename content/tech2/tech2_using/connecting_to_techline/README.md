---
sort: 300
---
# Connecting to Techline

Techline is the GM software for the computer, such as [TIS2000](/content/techline/installing_tis2000.html) and [GlobalTIS](/content/techline/installing_globaltis.html). You connect the Tech2 to the computer to:

*   put other software on the memory card, see [Writing PCMCIA cards](/content/tech2_pcmcia/writing_pcmcia_cards/)
*   load saved data from the Tech2 onto the computer
*   transfer data to program control modules in the car

## What you need

*   A serial (RS-232) port on the computer. Most modern computers don't have one. You can use a USB-to-serial adapter instead, or an expansion card with a serial port.
*   The RS-232 cable (3000110) and the DB9 adapter (3000111) of the Tech2.
*   A [power source](/content/tech2/tech2_kit/tech2_power_supplies_and_cables.html) for the Tech2. It doesn't get power from the computer.

Not every USB-to-serial adapter works with the Tech2. Check the [USB-to-serial compatibility list](/content/tech2/tech2_using/connecting_to_techline/usb-to-serial/) before you buy one.

## Connecting

1.  Disconnect the CANdi module, if there is one on the cable.
2.  Check that the memory card is in the upper slot.
3.  Plug the DB9 adapter into the serial port or the USB-to-serial adapter.
4.  Plug the RS-232 cable into the DB9 adapter and into the RS-232 port on the left side of the Tech2.
5.  Connect the power source. If the Tech2 isn't connected to a car, you can use the power connector at the bottom.
6.  Press `PWR` and wait for the title screen.
7.  Choose the right COM port in the software on the computer.

The connectors look like network connectors, but this isn't a network. Never plug the cable into a network port or router.

Make sure that the power stays on while you write a card. Don't let the computer go to sleep.

## Settings

| Tech2 RS-232 | Setting |
| --- | --- |
| Speed | 115200 bit/s |
| Data bits | 8 |
| Parity | None |
| Stop bits | 1 |
| Flow control | None |

The Techline software chooses these settings itself. You only need them for a terminal program.

## External power supply

| Power supply | Setting |
| --- | --- |
| Voltage | 12 V |
| Current | 1.5 to 3.0 A (the battery cable has 3 A fuses) |
| Polarity | Plus (+) in the centre |
| Plug | 2.5 x 5.5 mm |

## It doesn't work

Test the parts one at a time. Then you know where the problem is.

1.  __COM port.__ Open Device Manager in Windows and look under `Ports (COM & LPT)`. Unplug the USB-to-serial adapter and plug it in again to see which port it is. Choose the same port in the software.
2.  __Other programs.__ Only one program at a time can use a COM port. Close all others, including a terminal program.
3.  __Tech2.__ [Test the RS-232 port](/content/tech2/tech2_using/connecting_to_techline/rs232_loopback_plug/testing_loopback_plug.html) of the Tech2 with a loopback plug.
4.  __Computer and adapters.__ [Test the computer](/content/tech2/tech2_using/connecting_to_techline/rs232_loopback_plug/testing_loopback_plug.html#testing-the-computer) with the same plug.
5.  __Cable.__ Do both tests pass? Then the cable is the most likely cause. Try another one or measure it, see [Wiring](#wiring).
6.  __USB-to-serial adapter.__ Some adapters pass the test and still don't work with the Techline software. Try a type from the [compatibility list](/content/tech2/tech2_using/connecting_to_techline/usb-to-serial/).

## Wiring

You only need this to make or check a cable.

[![Pin numbering of the RJ45 and DB9 female connectors](../pinout_rj45-to-db9_01_thumb.png)](../pinout_rj45-to-db9_01.png)

The image shows the numbers of the female RJ45 and the female DB9 connector.

Internal wire colours refers to most adapters and moulded cables, but doesn't apply to RJ45 TP Ethernet cables.

The male RJ45 is numbered 8-1 when the lock tab is facing down.

The DB9 connector is marked 1 and 9 at the terminal surface.

There are two ways to make the connection. The pin numbers of the RJ45 connector are in the opposite order in the two tables, so don't mix them up.

Measure the connections with a multimeter before you use a cable you made yourself. The cable between the Tech2 and the adapter can be wired straight through or reversed, and that changes which table applies.

### Cable: DB9 female to RJ45 male

| DB9 | RJ45 | Colour |
| --- | --- | --- |
| 1 | 2 | Orange |
| 2 | 4 | Red |
| 3 | 5 | Green |
| 4 | 8 | White |
| 5 | 7 | Brown |
| 6 | 1 | Blue |
| 7 | 3 | Black |
| 8 | 6 | Yellow |
| 9 | NC | n/a |

### Adapter: DB9 female to RJ45 female

| DB9 | RJ45 | Colour |
| --- | --- | --- |
| 1 | 7 | Orange |
| 2 | 5 | Red |
| 3 | 4 | Green |
| 4 | 1 | White |
| 5 | 2 | Brown |
| 6 | 8 | Blue |
| 7 | 6 | Black |
| 8 | 3 | Yellow |
| 9 | NC | n/a |

NC means not connected.

Source: [GM Tech2 user guide](/content/media_archive/pdf/gm_tech2_user_guide.pdf)
