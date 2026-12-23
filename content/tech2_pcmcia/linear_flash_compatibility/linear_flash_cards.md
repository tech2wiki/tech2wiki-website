---
sort: 100
---
# Linear flash cards

This page shows memory cards that are used in the Tech2, and what to look for when you buy one.

## 10 MB or 32 MB

There are cards of 10 MB and of 32 MB. A 32 MB card is the best choice:

*   Most [.bin files](/content/tech2_pcmcia/available_tech2_.bin-files/) in this wiki are for 32 MB cards and don't fit on a 10 MB card.
*   According to the [GM Tech2 user guide](https://www.manualslib.com/manual/1426362/Gmc-Tech2.html?page=83), the CANdi module needs a 32 MB card.

The Size column in the lists of .bin files shows which card you need.

## GM 'clone' - 32 MB

![Front and back of a GM Tech2 32 MB memory card](tech2_pcmcia_card_01.png)

This is a copy of the original GM card. The label shows the same numbers as the original:

| On the label | Meaning |
| --- | --- |
| `J-45080` | GM tool number of the 32 MB card |
| `3000118` | Part number, see [Tech2 PCMCIA kit](/content/tech2/tech2_kit/tech2_pcmcia.html) |
| Triangle | The side that goes into the Tech2 first |
| `Write Protect` | Direction in which the write protection is switched on |

The label alone therefore doesn't tell you whether a card is original.

## Buying a card

*   Look for "linear flash". ATA flash, CompactFlash in an adapter and SRAM cards look similar, but don't work in the Tech2.
*   Make sure that it is a 5 volt card. GM warns that a 3.3 volt card can permanently damage the Tech2.
*   Ask for a photo of the Tech2 start screen with the card inserted. It shows the size of the card and the software version.
*   Check which software is on the card. You can also [write the card yourself](/content/tech2_pcmcia/writing_pcmcia_cards/).

## Before you write a card

*   Switch off the write protection, if the card has a switch for it. Not every card has one.
*   Make a copy of the current content first, if your software can read cards. [Memory Card Explorer](/content/tech2_pcmcia/writing_pcmcia_cards/writing_pcmcia_using_mce.html) can do this.
*   Don't remove the card or switch off the power while writing.

Afterwards you can switch the write protection on again, but the Tech2 can then no longer save data on the card.

## Do you have another card?

Help other Tech2 owners and share which card works for you. [Report it on GitHub]({{ site.repo }}issues) with the brand, type number and size, a photo of both sides, and the method you used to write it.
