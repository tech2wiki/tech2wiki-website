---
sort: 100
---
# Basics

Tech2Win runs the Tech2 software on a Windows computer. An interface between the computer and the car takes the place of the Tech2 hardware.

## Requirements

*   A Windows computer with [Tech2Win installed](/content/tech2win/tech2win_installing/)
*   A vehicle communication interface (VCI): a GM MDI, or another device that supports the ISO 22900 PDU API
*   A vehicle with a 16-pin diagnostic connector
*   A [.bin file](/content/tech2_pcmcia/available_tech2win_.bin-files/) for your brand, with a matching [configuration file](/content/tech2win/tech2win_configuring/configuration_files.html)

## Starting Tech2Win

*   Connect the interface to the car and to the computer.
*   Start Tech2Win from the desktop icon, or from the Start menu under `General Motors` > `Tech2Win`.
*   Select your interface when Tech2Win asks for it and click `OK`.

Click `Cancel` in that window to use Tech2Win without a connection to a car. This is a good way to get to know the menus.

## Creating a configuration

You can create several configurations, each with its own .bin file and interface.

*   Click `Create new...`, enter a name and click `Copy`.
*   On the `Vehicle Communication / VCI` tab, select a COM port that isn't in use yet. The `show com ports` script in the Tech2Win folder of the Start menu lists the ports that are taken.
*   Optionally, enter the serial number of your interface. Tech2Win then no longer has to ask which one to use.
*   On the `Path` tab, click `Copy memory card` and then `Copy` to accept the default values.
*   Click `Save`.

## Finding your way around

The menus are the same as on the Tech2, so the [Tech2 shortcuts](/content/tech2/tech2_using/tech2_shortcuts/) can be used here as well.

## Limitations

*   Vehicles without a 16-pin diagnostic connector are not supported.
*   Pass-thru programming (SPS) does not work with Tech2Win.
*   Some vehicle systems that work with the Tech2 are not supported by Tech2Win. This differs per brand.

The Tech2Win help, in the same Start menu folder, describes the program in more detail.

Source: [GM Tech2Win User Guide (PDF)](https://aviondemand.com/wp-content/uploads/2022/10/GM_Tech2Win_User_Guide.pdf)
