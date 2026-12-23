---
sort: 570
---
# Unlock at key out

With this function the car unlocks the doors and the boot when you take the key out of the ignition. This is useful for passengers in the back, and if you use [locking at drive off](/content/technical_procedures/saab/security/anti_carjacking.html).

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
7.  Select `Doors & Trunk Unlock at Key out`.
8.  Look at `Current Setting` and write it down.
9.  Press `Change/Scroll` until the desired setting is `Yes`. If the current setting is already `Yes`, the function is on.
10. Press `OK` to program the new setting.

## Checking the result

1.  Sit in the car, close the doors and lock them with the button in the car.
2.  Switch on the ignition, switch it off again and take out the key.
3.  All doors and the boot are now unlocked.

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

The doors are unlocked as soon as you take out the key, even if you want to stay in the car for a while. Lock them with the button if you don't want that.
