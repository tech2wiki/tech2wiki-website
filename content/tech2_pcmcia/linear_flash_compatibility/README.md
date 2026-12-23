---
sort: 100
---
# Card compatibility

The Tech2 only works with PCMCIA cards that have __linear flash__ memory. This page explains what that means and how to recognise such a card.

{% include list.liquid all=true %}

## What is linear flash?

There are several kinds of memory cards with the same shape:

| Kind | Used for | Works in the Tech2 |
| --- | --- | --- |
| Linear flash | Routers, industrial equipment and the Tech2 | Yes |
| ATA flash | Storage for laptops and cameras | No |
| CompactFlash in a PCMCIA adapter | The same as ATA flash | No |
| SRAM | Older equipment. Has a battery that keeps the data. | No |

The Tech2 reads its program directly from the card, as if it were its own memory. Linear flash makes this possible. An ATA card behaves like a small hard disk, and the Tech2 can't handle that.

## Recognising a linear flash card

*   The label or description says "linear flash" or "flash memory card", and not "ATA".
*   The size is small. Most cards are 40 MB or less. A card of 128 MB or more is almost certainly not linear flash.
*   Windows doesn't show it as a drive with files. You need special software to read or write it.
*   The type number is the most reliable. Look it up on the website of the maker.

## Before you buy

*   Choose a card of 32 MB and 5 volts. See [Linear flash cards](/content/tech2_pcmcia/linear_flash_compatibility/linear_flash_cards.html).
*   These cards are hardly made any more, so most of them are used. They can be rewritten many times, but not endlessly.
*   Cards for Cisco routers are often linear flash too. Whether a particular one works in the Tech2 differs, so ask the seller if you can return it.

Some cards contain information about themselves, the Card Information Structure (CIS). Many linear flash cards don't have this. The computer then doesn't recognise the card by itself, but that doesn't mean it is faulty.

More information: [Linear Flash on Wikipedia](https://en.wikipedia.org/wiki/Linear_Flash)
