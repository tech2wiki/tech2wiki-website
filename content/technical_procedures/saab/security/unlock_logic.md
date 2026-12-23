---
sort: 540
---
# Unlock logic

You can choose what happens when you press the unlock button on the key once: open all doors, or only the door of the driver.

Read [Before you start](/content/technical_procedures/#before-you-start) first.

## Requirements

*   SAAB 9-3 Sport (9440), model year 2003 or newer
*   Tech2 with a [CANdi module](/content/tech2/tech2_using/connecting_to_vehicle.html#candi)
*   A card with [SAAB software](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_saab.html), for example version 148.000
*   [Security access](/content/technical_procedures/saab/security_access.html), which you get with TIS2000 or GlobalTIS

## Procedure

1.  Connect the Tech2 to the car and switch on the ignition.
2.  Select `F0`: Diagnostics.
3.  Select the model year.
4.  Select `Saab 9-3 Sport (9440)`.
5.  Select `F4`: All.
6.  Select `F5`: Most Common Adjustments.
7.  Select `Unlock Logic`.
8.  Look at `Current Setting` and write it down.
9.  Press `Change/Scroll` to choose the setting you want:

| Setting | One press on the unlock button opens |
| --- | --- |
| `All at First Press` | All doors |
| `Driver Door and Fuel Lid at First Press` | Only the driver's door and the fuel flap |

Then finish the change:

1.  Press `ENTER` when the setting you want is shown.
2.  Press `OK` to program it.

## Checking the result

1.  Lock the car with the key and check that all doors are locked.
2.  Press the unlock button once.
3.  Try the driver's door and a passenger door.

## Undoing the change

Follow the same steps and choose the setting you wrote down. You may need security access again.

## It doesn't work

| Problem | What to check |
| --- | --- |
| The Tech2 asks for security access | Get it first, see [Security access](/content/technical_procedures/saab/security_access.html). If you already had it, it may have expired. |
| The Tech2 can't communicate with the car | Is the CANdi module connected, and is the ignition on? See [No communication with the car](/content/tech2/tech2_using/connecting_to_vehicle.html#no-communication-with-the-car). |
| A menu item is missing | Did you choose the right model year and type? The software on the card may also be too old for your car. |
| The setting is saved, but nothing changes | Turn the ignition off, take out the key and wait a moment. Then switch the ignition on again. Read the trouble codes if it still does not work. |

## Which one should you choose?

*   __Driver's door first__ is safer if you often park in quiet places alone. Nobody can get in on the other side.
*   __All doors__ is easier if you often have passengers or children with you.
