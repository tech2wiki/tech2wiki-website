---
sort: 561
---
# Anti carjacking (9-3, 1998-2002)

With this function the car locks the doors and the boot by itself when you drive off. Nobody can then open a door from the outside while you are waiting at a traffic light.

For the 9-3 Sport, see [Anti carjacking (9-3, 2003 and newer)](/content/technical_procedures/saab/security/anti_carjacking.html). Read [Before you start](/content/technical_procedures/#before-you-start) first.

## Requirements

*   SAAB 9-3 (9400), model year 1998 to 2002, or the convertible of model year 2003
*   Tech2. You don't need a CANdi module or security access.
*   A card with [SAAB software](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_saab.html), for example version 148.000

## Procedure

1.  Connect the Tech2 to the car and switch on the ignition.
2.  Select `F0`: Diagnostics.
3.  Select the model year.
4.  Select `Saab 9-3`.
5.  Select `F4`: Body. In some versions this is `F3`.
6.  Select `TWICE (Electronics with antitheft)`.
7.  Select `F3`: Settings.
8.  Select `Centralized locking`.
9.  Write down the current setting.
10. Press `Change/Scroll` until the desired setting is `Yes`. If the current setting is already `Yes`, the function is on.
11. Press `OK` to program the new setting.

## Checking the result

1.  Close all doors and the boot.
2.  Drive off in a quiet place and listen. You hear the locks close.
3.  Stop, and check that you can still open the doors from the inside.

## Undoing the change

Follow the same steps and choose the setting you wrote down.

## It doesn't work

| Problem | What to check |
| --- | --- |
| The Tech2 can't find the TWICE | Is the ignition on? Does the central locking still work normally? A faulty TWICE also gives other problems, see [Replacing TWICE](/content/technical_procedures/saab/security/replacing_twice.html). |
| A menu item is missing | Did you choose the right model year and type? The software on the card may also be too old for your car. |
| Not all doors lock | Lock the car with the key. If the same door stays open then, the lock of that door is probably faulty. |
