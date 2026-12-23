---
sort: 100
---
# Default folders

Tech2Win looks for its files in fixed folders:

| What | Folder |
| --- | --- |
| Configuration files (`.conf`) | `C:\Users\Public\General Motors\Tech2Win\config\` |
| Card images (`.bin`) | `C:\Users\Public\General Motors\Tech2Win\pcmcia\` |
| The program | `C:\Program Files (x86)\General Motors\Tech2Win\` |

On a 32-bit Windows version the program is in `C:\Program Files\General Motors\Tech2Win\`.

## Finding the folders

Copy the path from the table and paste it into the address bar of Windows Explorer.

In Explorer the folder `C:\Users\Public` can have a translated name, such as "Public Documents" in your own language. The path from the table works anyway.

## Tech2Win can't find the .bin file

*   Is the file extracted? Tech2Win can't read a zip file.
*   Is it in the `pcmcia` folder, and not in a subfolder?
*   Is the name exactly the same as in the configuration file? See [Configuration details](/content/tech2win/tech2win_configuring/configuration_details.html).
*   Does Windows hide the extension? The file can then be called `name.bin.bin` without you seeing it.
