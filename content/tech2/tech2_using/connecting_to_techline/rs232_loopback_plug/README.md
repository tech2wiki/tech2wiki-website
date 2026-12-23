---
sort: 400
---
# RS-232 Loopback plug

A loopback plug is a small plug that sends a signal straight back to where it came from. With it you can check whether the serial port of the Tech2 works, before you look for a problem in the cable or the computer.

[![RJ45 loopback plug](/content/media_archive/image_gallery/overview/tech2_overview_11_t.jpg)](/content/media_archive/image_gallery/overview/tech2_overview_11.jpg)

{% include list.liquid all=true %}

## When do you use it?

*   The computer doesn't find the Tech2.
*   Writing a memory card doesn't start or stops halfway.
*   You are buying a used Tech2 and want to check it.
*   You want to know if your USB-to-serial adapter works.

## How does it work?

Normally the Tech2 sends data to the computer and waits for an answer. With the plug in the port, the Tech2 receives its own data back. If that is the same as what it sent, the port works.

The plug connects these pins:

| Pins | Signal |
| --- | --- |
| 4 and 5 | Sending and receiving data |
| 1 and 3 | Control signals |
| 6 and 8 | Control signals |
| 2 and 7 | Ground and carrier detect |

There are no electronics in the plug, only wires. It therefore doesn't need a driver or power of its own.

## Which port?

The Tech2 has two ports on the left side that look the same. Use the one closest to the keypad:

| Port | Position | Use |
| --- | --- | --- |
| RS-232 | Closest to the keypad | Connection to the computer. The loopback plug goes here. |
| RS-485 | Closest to the memory card slots | Not used |

The plug also looks like a network plug. Never put it in a network port or a telephone socket.

## Getting a plug

*   __Original__: GM number 3000112 or Vetronix number 02001606. It is part of the base kit and is often still in the storage case.
*   __Homemade__: you can make one from an old network cable, see [Creating a loopback plug](/content/tech2/tech2_using/connecting_to_techline/rs232_loopback_plug/creating_loopback_plug.html).

A homemade plug works just as well, as long as the wires are connected correctly.

## Finding the faulty part

The connection between the Tech2 and the computer has several parts. Test both ends with the plug, as described in [Testing the RS232 loopback plug](/content/tech2/tech2_using/connecting_to_techline/rs232_loopback_plug/testing_loopback_plug.html). The results show where to look:

| Test on the Tech2 | Test on the computer | Look at |
| --- | --- | --- |
| Passes | Passes | The RS-232 cable, the COM port in the software, or the software itself |
| Passes | Fails | The USB-to-serial adapter, its driver, or the DB9 adapter |
| Fails | Passes | The serial port of the Tech2 |
| Fails | Fails | The loopback plug itself. Measure it with a multimeter first. |

See [Connecting to Techline](/content/tech2/tech2_using/connecting_to_techline/#it-doesnt-work) for the other steps.

## What the plug doesn't test

*   __The RS-232 cable.__ The plug doesn't fit on it. Try another cable or measure it.
*   __The connection with the car.__ For this you need the DLC loopback adapter (3000109), see [Loopback adapters](/content/tech2/tech2_kit/tech2_subcomponents.html#loopback-adapters).
*   __The memory card.__ A faulty card or a card with write protection also stops you from writing it, even if the serial port works.

Sources: [GM Tech2 user guide](/content/media_archive/pdf/gm_tech2_user_guide.pdf) and [Vetronix Tech2 user's guide](/content/media_archive/pdf/vetronix_tech2_users_guide.pdf)
