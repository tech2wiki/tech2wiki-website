---
sort: 400
---
# Tech2 adapters and accessories

The DLC cable of the Tech2 has a 19-pin connector that doesn't fit on any car directly. You always need an adapter between the cable and the car. Which one depends on the connector in your car.

[![Front and back of five Tech2 vehicle adapters](/content/media_archive/image_gallery/connectors/tech2_connectors_02_t.jpg)](/content/media_archive/image_gallery/connectors/tech2_connectors_02.png)

## Which adapter do you need?

The first number in the name is the number of pins on the side of the car. The second number, 19, is the side of the DLC cable.

| Connector in the car | Adapter | Part number |
| --- | --- | --- |
| 16 pins (OBD-II) | SAE 16/19 adapter | 3000098 |
| 12 pins (ALDL), North American cars | NAO 12/19 adapter | 3000099 |
| 10 pins, Opel | Opel 10/19 adapter | 3000100 |
| 10 pins, SAAB | SAAB 10/19 adapter | 3000101 |
| 3 pins, Opel, Isuzu or Geo | Opel/Isuzu/Geo 3/19 adapter | 3000102 |

According to Vetronix, all North American models from 1996 have the 16-pin connector. Models up to 1993 use the 12-pin adapter. For 1994 and 1995 it can be either of the two, so look at the connector in the car.

The 16-pin adapter is part of the base kit. Which of the others are included differs for each kit.

With most 16-pin connectors the Tech2 gets its power from the car. With older connectors you usually need an [external power source](/content/tech2/tech2_kit/tech2_power_supplies_and_cables.html).

## CANdi module

[![CANdi module with close-ups of its two connectors](/content/media_archive/image_gallery/overview/tech2_overview_09_t.jpg)](/content/media_archive/image_gallery/overview/tech2_overview_09.jpg)

CANdi stands for Controller Area Network diagnostic interface. You need it for cars that use a CAN bus for diagnostics. It goes between the DLC cable and the adapter. See [Connecting to a vehicle](/content/tech2/tech2_using/connecting_to_vehicle.html) for the SAAB models that need it.

| Brand | Part number |
| --- | --- |
| GM | 3000164 |
| SPX | J-45289 |
| Bosch Diagnostics/Vetronix | 02003039 |

Keep this in mind when you use it:

*   The Tech2 needs a [32 MB memory card](/content/tech2/tech2_kit/tech2_pcmcia.html).
*   Update the memory card before you connect the CANdi module, and disconnect the module while you write a card. The module is updated automatically the next time you use it.
*   Remove the module before you run the self tests of the Tech2 and the VCI module.
*   The light on the module flashes when it works. If it is on without flashing, there may be a bad ground connection.
*   The module has its own self test under `Tool Options` > `CANdi Diagnostics`.

## Special accessories

These parts were made for specific jobs and are rarely found in a kit:

| Part number | Description |
| --- | --- |
| J-45211 | Control module stand-alone programming adapter, for Cadillac |
| J-42236-A | Serial data link tester, for Corvette (Star Tool) |
| J-42598-20 | 90-degree adapter kit, with the connectors J-42598-21 and J-42598-22 |

Sources: [GM Tech2 user guide](/content/media_archive/pdf/gm_tech2_user_guide.pdf) and [Vetronix Tech2 user's guide](/content/media_archive/pdf/vetronix_tech2_users_guide.pdf)
