---
sort: 200
---
# PCMCIA slot compatibility

With a suitable card slot in your computer, you can write a memory card without the Tech2. This is the fastest method: about 5 minutes for a 32 MB card, instead of 15 minutes through the Tech2.

{% include list.liquid all=true %}

## What do you need?

*   A computer with a built-in PCMCIA or CardBus slot. You mainly find these in older laptops.
*   Windows XP or older, 32-bit
*   [Memory Card Explorer](/content/tech2_pcmcia/writing_pcmcia_cards/writing_pcmcia_using_mce.html)

## What doesn't work?

*   __An ExpressCard slot.__ This looks similar, but is a different and smaller type. The card doesn't fit.
*   __Most USB card readers.__ They usually only support ATA and CompactFlash cards.
*   __A virtual machine.__ The software needs direct access to the slot.

## No suitable computer?

You can also write the card in the Tech2 itself, through a serial cable. This takes longer, but works with almost any computer. See [Writing PCMCIA cards](/content/tech2_pcmcia/writing_pcmcia_cards/).
