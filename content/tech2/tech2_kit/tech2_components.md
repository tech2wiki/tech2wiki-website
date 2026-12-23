---
sort: 200
---
# Tech2 components

This page describes the Tech2 itself: the outside, the electronics inside and what each part does.

## Outside

[![Tech2 lying flat, with the vehicle cable connector facing the camera](/content/media_archive/image_gallery/overview/tech2_overview_06_t.jpg)](/content/media_archive/image_gallery/overview/tech2_overview_06.jpg)

| Part | Where | What it is for |
| --- | --- | --- |
| Screen | Front | Shows menus and data |
| Soft keys | Directly below the screen | Four keys for the choices at the bottom of the screen |
| Keypad | Front | See [Keypad](#keypad) |
| Memory card slots | Behind the door at the top | The memory card goes into the upper slot |
| RS-232 port | Left side | Connection to a computer |
| RS-485 port | Next to the RS-232 port | Not used |
| VCI module | Bottom | Handles the communication with the car. The DLC cable is attached here. |
| Power connector | Bottom, next to the DLC cable | For a power supply |
| Tilt stand and hand straps | Back and sides | To put the Tech2 down at an angle, or to hold it |

## Keypad

| Keys | What they do |
| --- | --- |
| `PWR` | Switches the Tech2 on and off. The light above it is green when the Tech2 is on. |
| `SHIFT` | Gives the arrow keys another function. The light above it is amber when it is active. |
| Arrow keys | Move through menus and lists |
| `ENTER`, `EXIT` | Choose an item, or go back to the previous screen. There are two of each and they do the same. |
| `YES`, `NO` | Answer a question on the screen |
| `F0` to `F9` | Choose a menu item directly, or enter a number |
| `?` | Shows help about the current screen |

To change the brightness and contrast, press `SHIFT` once, use the up and down arrows, and press `SHIFT` again when you are done.

## Inside

The electronics are on two circuit boards: the main board and the board in the VCI module.

[![Tech2 main circuit board with card slot and RJ45 ports](/content/media_archive/image_gallery/pcb/tech2_pcb_01_t.jpg)](/content/media_archive/image_gallery/pcb/tech2_pcb_01.png)
[![Tech2 VCI circuit board](/content/media_archive/image_gallery/pcb/tech2_pcb_02_t.jpg)](/content/media_archive/image_gallery/pcb/tech2_pcb_02.png)

The main board has these parts:

| Part | What it does |
| --- | --- |
| MC68332 processor | Runs the software. It is a Motorola processor with a small memory of its own. |
| External RAM | Working memory, is empty again after switching off |
| Flash memory | Keeps its content without power |
| Display controller and display | Show the image on the screen |
| Sound transducer | Makes the beeps |
| Real-time clock | Keeps the date and time |
| Keypad controller and keypad | Read the keys |
| Main UART (Universal Asynchronous Receiver/Transmitter) | Handles the serial connection with the computer |

The programs and vehicle data are on the memory card. See [Inside a .bin file](/content/tech2_pcmcia/bin_file_format/) for what is on such a card.

## Power-on self test

The Tech2 checks the parts of the main board each time you switch it on. It shows the result on the screen, and you can hear it too:

| Sound | Meaning |
| --- | --- |
| One beep | Everything works |
| No beep | The sound transducer is faulty |
| Three short beeps | The test failed |

The [Tech2 self test](/content/tech2/tech2_hardware_issues/selftest_tech_2.html) in the menu checks more, including the VCI module.

## VCI module

VCI stands for Vehicle Communications Interface. This module can be removed, so that you can replace it when it is faulty.

1.  Switch off the Tech2 and disconnect the DLC cable.
2.  Move the lever at the bottom all the way to the right side of the Tech2.
3.  Take out the module.

Only do this if it is necessary. See [VCI module malfunctioning](/content/tech2/tech2_hardware_issues/faulty_vci.html) for problems with this module.

## Specifications

| | |
| --- | --- |
| Size | 155 x 300 x 55 mm |
| Weight | 1.0 kg |
| Temperature when used | 0 to 40 °C |
| Temperature when stored | -40 to 70 °C |

## Cleaning and storage

*   Disconnect the Tech2 from the car and from the power before you clean it.
*   Use a soft cloth with a little mild soap. Don't spray or pour anything on the Tech2, and don't use solvents.
*   The Tech2 is water resistant, but not waterproof. Dry it well before you use it or put it away.
*   Keep it in its case and out of direct sunlight, which darkens the screen.

Source: [GM Tech2 user guide](/content/media_archive/pdf/gm_tech2_user_guide.pdf)
