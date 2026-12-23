---
sort: 200
---
# Welcome message

The SAAB 9-3 Turbo X can show a personal text on the display when you start the car, for example your name. The text can have up to 30 characters.

This only works on the Turbo X. Other models don't have this menu item. Read [Before you start](/content/technical_procedures/#before-you-start) first.

## Requirements

*   SAAB 9-3 Turbo X, model year 2008
*   Tech2 with a [CANdi module](/content/tech2/tech2_using/connecting_to_vehicle.html#candi)
*   A card with [SAAB software](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_saab.html), for example version 148.000
*   [Security access](/content/technical_procedures/saab/security_access.html), which you get with TIS2000 or GlobalTIS

## Procedure

Think of your text first and count the characters. Spaces count too.

1.  Connect the Tech2 to the car and switch on the ignition.
2.  Select `F0`: Diagnostics.
3.  Select `2008`.
4.  Select `Saab 9-3 Sport (9440)`.
5.  Select `F3`: Body.
6.  Select `F7`: Add/Remove.
7.  Select `Driver Information`.
8.  Select `SID and Controls`.
9.  Select `Adjustments`.
10. Select `Turbo X Welcome Text`.
11. Write down the current text, if you may want to have it back later.
12. Change the text. The screen explains which keys to use.
13. Press `Program` when you are done.

## Checking the result

Switch off the ignition, wait a moment and start the car. Your text appears on the display.

## It doesn't work

| Problem | What to check |
| --- | --- |
| `Turbo X Welcome Text` isn't in the menu | Your car isn't a Turbo X, or you chose another model year than 2008 |
| The text is cut off | It is longer than 30 characters |
| The Tech2 asks for security access | Get it first, see [Security access](/content/technical_procedures/saab/security_access.html). If you already had it, it may have expired. |
| The Tech2 can't communicate with the car | Is the CANdi module connected, and is the ignition on? See [No communication with the car](/content/tech2/tech2_using/connecting_to_vehicle.html#no-communication-with-the-car). |

You can change the text as often as you like by repeating the steps. Remember this when you sell the car.
