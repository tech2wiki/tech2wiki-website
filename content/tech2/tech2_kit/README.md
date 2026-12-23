---
sort: 100
---
# Tech2 kit

A Tech2 is more than the handheld device. To connect it to a car or a computer you also need cables, adapters and a power supply. Together these are the Tech2 kit.

![Vetronix Tech2 kit with storage case, cables, adapters, power supplies and CDs](vetronix_tech2_kit_01.png)

There isn't one standard kit. Every kit has the same basic parts, and the adapters depend on the version, such as North America (NAO), International, SAAB or Opel. Use this page to see whether your kit is complete.

## Base kit

These parts belong to every GM base kit, next to the Tech2 itself:

| Part | Part number | What it is for |
| --- | --- | --- |
| DLC cable | 3000095 | Connects the Tech2 to the car. One end has 26 pins and fits on the Tech2, the other end has 19 pins and takes an adapter. |
| SAE 16/19 pin adapter | 3000098 | Fits the 16-pin OBD-II connector that most cars have |
| Cigarette lighter power cable | 3000096 | Power from the cigarette lighter, has one fuse of 3 A |
| Battery power cable | 3000097 | Power directly from the car battery, has two fuses of 3 A |
| RS-232 cable | 3000110 | Connects the Tech2 to a computer |
| RS-232 DB9 adapter | 3000111 | Fits the RS-232 cable to a 9-pin serial port |
| RS-232 loopback adapter | 3000112 | Tests the serial port of the Tech2 |
| DLC loopback adapter | 3000109 | Tests the DLC cable and the VCI module |
| Storage case | 3000116 | Keeps everything together |

You also need a power supply for your region and a memory card with the software for your car. Vetronix sold the same kind of kit with its own part numbers.

## Extra parts

You may need these as well, depending on your car. Not every kit includes them.

| Part | When you need it |
| --- | --- |
| CANdi module | For newer cars with a CAN bus, see [Connecting to a vehicle](/content/tech2/tech2_using/connecting_to_vehicle.html). It only works with a 32 MB memory card. |
| NAO 12/19 adapter | For older North American cars with a 12-pin connector |
| Opel 10/19 and SAAB 10/19 adapters | For older Opel and SAAB cars with a 10-pin connector |
| Opel/Isuzu/Geo 3/19 adapter | For older cars of these brands with a 3-pin connector |

The part numbers are on the page [Tech2 adapters and accessories](/content/tech2/tech2_kit/tech2_adapters_and_accessories.html).

## Powering the Tech2

The Tech2 has no battery that lets it run by itself. It can get its power from:

*   The diagnostic connector of the car, which is enough for most cars
*   The cigarette lighter power cable
*   The battery power cable
*   The power supply, for example when you write a memory card at your desk

The power supply gives 12 volts. The NAO version is only for 110 volts. Use the universal version outside North America, and use it indoors with a grounded socket only.

If the Tech2 gets no power through one of the power cables, check the fuses first. Disconnect the cable from the car and the Tech2 before you do this, and always use the same type of 3 A fuse.

## Checking a kit

You can check a new or used kit without a car:

1.  Plug the RS-232 loopback adapter into the RS-232 port.
2.  Attach the DLC cable to the Tech2.
3.  Attach the DLC loopback adapter to the other end of the DLC cable.
4.  Connect the power supply to the DLC cable or to the bottom of the Tech2.
5.  Press `PWR`. The Tech2 tests itself when it starts and shows the result.
6.  Run the [Tech2 self test](/content/tech2/tech2_hardware_issues/selftest_tech_2.html) for a more complete check.
7.  Remove the loopback adapters and the power supply when you are done.

## Original or copy?

The kit in the picture has a CANdi module, several adapters and two CDs. Many copies are sold as such a complete set. That can be practical, but it doesn't tell you anything about the quality. See the [Buyer's guide](/content/tech2_buyers-guide/) before you buy one.

## All parts in detail

{% include list.liquid all=true %}

Sources: [GM Tech2 user guide](/content/media_archive/pdf/gm_tech2_user_guide.pdf) and [Vetronix Tech2 user's guide](/content/media_archive/pdf/vetronix_tech2_users_guide.pdf)
