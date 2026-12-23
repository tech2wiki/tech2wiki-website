---
sort: 300
---
# Writing PCMCIA cards

You can write a .bin file to a memory card yourself, to get another version, brand or language. There are four methods.

## Which method?

| Method | Where is the card? | Time for 32 MB | Use it for |
| --- | --- | --- | --- |
| [TIS2000](/content/tech2_pcmcia/writing_pcmcia_cards/writing_pcmcia_using_tis2000.html) | In the Tech2 | About 15 minutes | Versions that are part of TIS2000 |
| [GlobalTIS](/content/tech2_pcmcia/writing_pcmcia_cards/writing_pcmcia_using_globaltis.html) | In the Tech2 | About 15 minutes | Versions that are part of GlobalTIS |
| [Memory Card Explorer](/content/tech2_pcmcia/writing_pcmcia_cards/writing_pcmcia_using_mce.html) | In the computer | About 5 minutes | Any .bin file. Can also make a copy of a card. |
| [Card Writer](/content/tech2_pcmcia/writing_pcmcia_cards/writing_pcmcia_using_tech2_card_writer.html) | In the Tech2 | About 15 minutes | Any .bin file, without a card slot in the computer |

Do you want to use a .bin file from this wiki? Then choose Memory Card Explorer if you have a [suitable card slot](/content/tech2_pcmcia/pcmcia_slot_compatibility/), and otherwise Card Writer.

## What you need

*   A [linear flash card](/content/tech2_pcmcia/linear_flash_compatibility/linear_flash_cards.html) that is large enough
*   A [.bin file](/content/tech2_pcmcia/available_tech2_.bin-files/) for your car, unless you use TIS2000 or GlobalTIS
*   For the methods with the card in the Tech2: a [serial connection](/content/tech2/tech2_using/connecting_to_techline/) and a power supply

## Before you start

1.  __Check the file.__ Compare the [SHA-256 checksum](#checking-the-file) with the one on the download page.
2.  __Extract the zip file.__ You need the `.bin` file that is in it.
3.  __Compare the sizes.__ A 32 MB file doesn't fit on a 10 MB card.
4.  __Make a copy__ of the current content, if you can.
5.  __Switch off the write protection__ of the card.

Writing erases everything on the card, including saved snapshots. Make sure that the power stays on and that the computer doesn't go to sleep.

## Checking the file

The checksum shows whether the download is complete and unchanged. It belongs to the zip file.

In Windows 10 and later, open Command Prompt in the folder with the file and enter:

`certutil -hashfile name-of-the-file.zip SHA256`

On Linux:

`sha256sum name-of-the-file.zip`

The result must be exactly the same as the text behind the download link. If it isn't, download the file again.

## It doesn't work

| Problem | What to check |
| --- | --- |
| The computer doesn't find the Tech2 | [Connecting to Techline](/content/tech2/tech2_using/connecting_to_techline/#it-doesnt-work) |
| Erasing or writing fails | The write protection, and whether it is a linear flash card |
| Writing stops halfway | The power supply, sleep mode and the USB-to-serial adapter |
| The Tech2 doesn't start with the new card | The checksum of the file. Then write the card again. |

A card that was only partly written isn't lost. You can simply write it again.

{% include list.liquid all=true %}
