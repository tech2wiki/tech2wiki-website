---
sort: 300
---
# Configuration details

A configuration is a small text file with the extension `.conf`. You can open and change it with Notepad. This page shows what is in it.

## Example

    @ 1.1
    ;
    ; Tech2Win Configuration
    ;
    -B0 128
    -P0 %Tech2WinUserData%\General Motors\Tech2Win\pcmcia\quickstart.bin
    -PC
    ;-C 9
    -WR 253558
    -ATA
    -W pfrc
    -Pp
    ;-L en_GB
    -CB 0000FF
    -CT FFFFFF
    -S
    -KP R
    -KPBKC FFFFFF

## What the lines mean

GM doesn't explain these settings in the user guide. The explanations below are based on the names, the values and a comparison of the files on this wiki. Settings that aren't in the table are the same in all these files, and we don't know what they do.

| Line | Probable meaning |
| --- | --- |
| `;` at the beginning | The line is a comment or is switched off |
| `-P0` | The .bin file for the first card slot |
| `-C` | Number of the COM port, switched off in the example |
| `-L` | Language, switched off in the example |
| `-CB` | Background colour of the screen, here blue |
| `-CT` | Colour of the text, here white |
| `-KPBKC` | Background colour of the keypad, here white |

The colours are hexadecimal, with two characters each for red, green and blue. `0000FF` is blue and `FFFFFF` is white.

`%Tech2WinUserData%` is a variable of Tech2Win for the folder `C:\Users\Public`.

## Using another .bin file

In the files on this wiki, only the `-P0` line differs. To use another .bin file:

1.  Copy an existing `.conf` file in the `config` folder and give the copy a clear name.
2.  Open the copy with Notepad.
3.  Change the file name at the end of the `-P0` line.
4.  Save the file and start Tech2Win.

Leave the other lines as they are. If Tech2Win doesn't start, delete the copy and use one of the original configurations.

Do you know what one of the other settings does? [Tell us on GitHub]({{ site.repo }}issues).
