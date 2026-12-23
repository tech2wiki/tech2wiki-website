---
sort: 560
---
# Anti carjacking (9-3, 2003 and newer)

With this function the car locks the doors and the boot by itself when you drive off. Nobody can then open a door from the outside while you are waiting at a traffic light.

For the first 9-3, see [Anti carjacking (9-3, 1998-2002)](/content/technical_procedures/saab/security/anti_carjacking_og.html).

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
7.  Select `Doors & Trunk Lock at Drive off`.
8.  Look at `Current Setting` and write it down.
9.  Press `Change/Scroll` until the desired setting is `Yes`. If the current setting is already `Yes`, the function is on.
10. Press `OK` to program the new setting.

## Checking the result

1.  Close all doors and the boot.
2.  Drive off in a quiet place and listen. You hear the locks close.
3.  Stop, and check that you can still open the doors from the inside.

## Undoing the change

Follow the same steps and choose the setting you wrote down. You may need security access again.

## It doesn't work

| Problem | What to check |
| --- | --- |
| The Tech2 asks for security access | Get it first, see [Security access](/content/technical_procedures/saab/security_access.html). If you already had it, it may have expired. |
| The Tech2 can't communicate with the car | Is the CANdi module connected, and is the ignition on? See [No communication with the car](/content/tech2/tech2_using/connecting_to_vehicle.html#no-communication-with-the-car). |
| A menu item is missing | Did you choose the right model year and type? The software on the card may also be too old for your car. |
| The setting is saved, but nothing changes | Turn the ignition off, take out the key and wait a moment. Then switch the ignition on again. Read the trouble codes if it still does not work. |

## Good to know

*   After an accident, helpers can't open a locked door from the outside if the car doesn't unlock it. Think about whether you want this function.
*   You can combine it with [Unlock at key out](/content/technical_procedures/saab/security/unlock_at_key_out.html), so that the doors are open again when you arrive.
