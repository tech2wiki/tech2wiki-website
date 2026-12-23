---
sort: 500
---
# Working hardware configurations

With the card slot of these laptops, users have written linear flash cards successfully. They are all older models that you can often find second-hand.

| Manufacturer | Model | Chipset | Status |
| --- | --- | --- | --- |
| Acer | AS5050 |  | Working 100% |
| Acer | AS3680 |  | Working 100% |
| Dell | D430 | O2Micro OZ77Cxx | Working 100% |
| Dell | D620 | O2Micro OZ77Cxx | Working 100% |
| Dell | D630 | O2Micro OZ77Cxx | Working 100% |
| Dell | D820 | O2Micro OZ711EZ1 | Working 100% |
| Dell | D830 | O2Micro OZ77Cxx | Working 100% |
| HP | nc6320 | Intel Chipset | Working 100% |
| HP | nx7400 | Intel Chipset | Working 100% |
| HP | nc8430 | Intel Chipset | Working 100% |

The chipset is the chip that controls the card slot. A laptop with the same chipset probably works too, but this isn't certain. You can look it up in Device Manager under `PCMCIA adapters`.

You need the address of the slot for the software. [Writing PCMCIA using MCE](/content/tech2_pcmcia/writing_pcmcia_cards/writing_pcmcia_using_mce.html) explains how to find it.

## Adding your computer

Have you written a card with another computer, or did it not work? [Report it on GitHub]({{ site.repo }}issues) with the brand, the model, the chipset and your Windows version.
