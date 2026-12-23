---
sort: 600
---
# Tech2 PCMCIA kit

The programs and vehicle data of the Tech2 are on a removable memory card. PCMCIA stands for Personal Computer Memory Card International Association, the organisation that made the standard for this type of card.

| Part number | Tool number | Description |
| --- | --- | --- |
| 3000118 | J-45080 | 32 MB PCMCIA card |

The original kit contains the card and user documentation.

## Which card fits?

*   The Tech2 only works with __linear flash__ cards. ATA flash cards look the same, but don't work.
*   It has to be a __5 volt__ card. GM warns that a 3.3 volt card can cause permanent damage to the Tech2.
*   Choose __32 MB__. A [10 MB card](#the-10-mb-card) only works with a few older software versions.

See [Linear flash cards](/content/tech2_pcmcia/linear_flash_compatibility/linear_flash_cards.html) for more about buying a card.

### The 10 MB card

The first Tech2 units, from 1996, came with a 10 MB card. The software for newer cars no longer fitted on it, so GM replaced it with the 32 MB card.

| | 10 MB card | 32 MB card |
| --- | --- | --- |
| Size of the .bin file | 10,485,760 bytes | 33,554,432 bytes |
| CANdi module | No | Yes |
| Software in this wiki | Three versions, see below | All other versions |

These .bin files are for a 10 MB card:

| Brand | Version | Cars |
| --- | --- | --- |
| [Isuzu](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_isuzu.html) | v11.230 | 1996-2007 |
| [SAAB](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_saab.html) | v44.000 | 900 1990-1998 and 9000 1988-1998 |
| [Suzuki](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_suzuki.html) | 01.240.022 | 1996-2008 |

Do you have an old Tech2 with a 10 MB card? You can keep using the card for the cars its software covers. For other software, or if you need the CANdi module, get a 32 MB card. A 32 MB .bin file doesn't fit on a 10 MB card.

## Two slots

[![Top end of the Tech2 with the memory card slot open](/content/media_archive/image_gallery/overview/tech2_overview_07_t.jpg)](/content/media_archive/image_gallery/overview/tech2_overview_07.jpg)

There are two slots behind the door at the top. According to GM, the card belongs in the upper slot (slot 1, closest to the screen), and the lower slot was meant for future use. In practice you can put a card in each slot and choose which one the Tech2 uses. See [Switching between cards](/content/tech2/tech2_using/switching_between_cards.html).

## Inserting a card

1.  Switch off the Tech2.
2.  Open the door at the top.
3.  Hold the card the right way. It has two notches on one side and one on the other, so it only fits one way.
4.  Slide it in slowly until it clicks into place. Don't use force.
5.  Close the door and switch on the Tech2.

## Removing a card

1.  Switch off the Tech2.
2.  Press the button next to the slot. The card comes out.

Don't change cards more often than necessary, because the connectors wear.

## Write protection

The card has a small slide on its top edge that protects it against changes. On new cards it can be hidden under a piece of white plastic. If it is locked, the Tech2 can't save snapshots and programming a car doesn't work. Move the slide to the middle of the card to unlock it. Check this first if saving or writing fails.

## Changing the software

You can write another version, brand or language to the card. The Tech2 can do this through a computer, or you can use a computer with a suitable card slot. See [Writing PCMCIA cards](/content/tech2_pcmcia/writing_pcmcia_cards/) and the [available .bin files](/content/tech2_pcmcia/available_tech2_.bin-files/).

Source: [GM Tech2 user guide](/content/media_archive/pdf/gm_tech2_user_guide.pdf)
