---
sort: 1
---
# What is a Tech2?

The Tech2 is a handheld diagnostic scanner for cars of General Motors brands: Buick, Cadillac, Chevrolet, Daewoo, Geo, GMC, Holden, HSV, Hummer, Isuzu, Oldsmobile, Opel, Pontiac, SAAB, Saturn, Suzuki and Vauxhall. Garages of these brands used it for years as their standard tool.

## What can it do?

A simple OBD-II scanner reads trouble codes of the engine. The Tech2 goes much further:

*   __Read trouble codes__ of almost all control modules, not only the engine
*   __Show live data__, also as a graph, and save it to look at later
*   __Test parts__, for example by switching on a fan, lamp or valve
*   __Change settings__, such as the central locking, the lights or the tyre size
*   __Program__ keys and, together with a computer, control modules

This is useful for a second-hand part too. The radio of a SAAB, for example, is linked to the car. The Tech2 can release it before you remove it, so that it works in another car.

## What can't it do?

*   It isn't a tuning tool. You can't use it to give the engine more power.
*   It doesn't work with every car. The brand and model must be on the memory card.
*   It doesn't work with the newest models. For these, GM uses a computer with GDS2 and an MDI interface.
*   It shows where a problem is, but not always which part is faulty. You still have to look for the cause.

## Which cars?

The available software covers cars from the late 1980s to about 2014, depending on the brand. These brands are in the .bin files:

| Brand | File |
| --- | --- |
| Buick, GMC, Hummer, Oldsmobile and Pontiac | [GM](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_gm.html) or [GM NAO](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_gm_nao.html) |
| Cadillac | [GM](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_gm.html) or [GM NAO](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_gm_nao.html). The European BLS has [its own file](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_cadillac_.html). |
| Chevrolet and Geo | [GM](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_gm.html) or [GM NAO](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_gm_nao.html). There is also [a file for the Chevrolet HHR](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_opel_gt_chevrolet_hhr.html). |
| Daewoo | Some models are named in the files of [GM NAO](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_gm_nao.html), [Opel / Vauxhall](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_opel_vauxhall.html) and [Holden](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_holden.html) |
| Holden and HSV | [Holden](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_holden.html) |
| Isuzu | [Isuzu](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_isuzu.html) |
| Opel and Vauxhall | [Opel / Vauxhall](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_opel_vauxhall.html). The Opel GT has [its own file](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_opel_gt_chevrolet_hhr.html). |
| SAAB | [SAAB](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_saab.html), or [SAAB NAO](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_saab_nao.html) for North America |
| Saturn | [GM](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_gm.html) or [GM NAO](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_gm_nao.html). The Saturn Astra has [a file for Tech2Win](/content/tech2_pcmcia/available_tech2win_.bin-files/tech2win_saturn_astra.html). |
| Suzuki | [Suzuki](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_suzuki.html) |

"NAO" stands for North American Operations, the cars for North America. We found the names in the files themselves. This doesn't mean that every model and year of a brand is supported, so also look at the years on the page of the file.

Newer cars with a CAN bus also need a [CANdi module](/content/tech2/tech2_using/connecting_to_vehicle.html#candi).

## How does it work?

You connect the Tech2 with a cable to the diagnostic connector of the car. The software is on a removable [memory card](/content/tech2_pcmcia/), so you can use the same Tech2 for several brands by changing the card.

For some jobs you also need a computer with the [Techline software](/content/techline/), for example to put other software on the card or to get [security access](/content/technical_procedures/saab/security_access.html) for a SAAB.

## Tech2 or Tech2Win?

There are two versions:

| | What is it? | What do you need? |
| --- | --- | --- |
| [Tech2](/content/tech2/) | The handheld scanner | The Tech2 with a cable, adapter and memory card |
| [Tech2Win](/content/tech2win/) | The same software on a Windows computer | A laptop and an interface, such as the GM MDI |

## History

*   __1996__: GM introduces the Tech2 as the successor to the Tech 1 of Vetronix. The first units are made by Hewlett Packard, with software from Vetronix. Vetronix later takes over the production.
*   __2003__: Vetronix becomes part of ETAS, a supplier of tools for electronic control units.
*   __2006__: the Vetronix division for garages merges with Bosch. Later units therefore have the name Bosch.

You will still find all three names on devices and in manuals. For the user there is hardly any difference.

## Where to start?

*   Do you have a Tech2? Go to [Using the Tech2](/content/tech2/tech2_using/).
*   Do you want to buy one? Read the [buyer's guide](/content/tech2_buyers-guide/).
*   Do you want to change something on your car? Look at the [technical procedures](/content/technical_procedures/).

Further reading: [SeriousSAAB about special SAAB tools](http://www.serioussaab.co.uk/articles_pages/special.html)
