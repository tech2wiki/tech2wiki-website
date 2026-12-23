---
sort: 510
---
# Adding a key

Do you only have one key for your SAAB? Then have a second one made in good time. Without a working key you can't program a new one. You then need another TWICE module with a matching key, and maybe also new locks.

These instructions are for the first 9-3. For the 9-3 Sport, see [Key management](/content/technical_procedures/saab/security/key_management.html). Read [Before you start](/content/technical_procedures/#before-you-start) first.

## How does it work?

You don't add one key to a list, but you make a completely new list. Every key that isn't present during programming is forgotten. It may still open the door, but it no longer starts the car, and opening the door with it sets off the alarm.

This is also useful if you have lost a key. After programming, the lost key can't start the car any more.

## Requirements

*   SAAB 9-3 (9400), model year 1998 to 2002, or the convertible of 2003
*   At least one key that already works with the car
*   All other keys that you want to use, old and new
*   Tech2. You don't need a CANdi module.
*   A card with [SAAB software](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_saab.html), for example version 148.000

## Preparing a new key

A key consists of two parts:

| Part | Where do you get it? |
| --- | --- |
| The electronics: remote and transponder | A used "remote key" of the same generation, for example from eBay |
| The housing with the metal blade | A parts supplier can cut it to the code that belongs to your VIN |

1.  Put the electronics into the new housing.
2.  Open the battery cover at the back of the key with a strong pin.
3.  Insert a new battery, type CR1632. An empty battery is a common reason for a key that can't be programmed.
4.  Check that the blade fits the door and the ignition lock.

## Procedure

Find the unlock button on the key by feel first, because you need it while the key is in the ignition.

1.  Connect the Tech2 to the car and switch off the headlights.
2.  Switch on the ignition with a key that already works.
3.  Switch on the Tech2 and press `ENTER` on the title screen.
4.  Select `Diagnostics`, the model year, `Saab 9-3`, `Body` and then `TWICE`. Wait until the Tech2 has contact.
5.  Select `Marry new keys`, or an item with a similar name.
6.  Follow the instructions on the screen. Read them carefully: on one of the pages, `EXIT` is the default choice.
7.  Look at the red seat belt light on the dashboard.
8.  Press the unlock button of the key in the ignition once per second, until the seat belt light flashes. This can take up to eight presses.
9.  Switch off the ignition.
10. Do you have another key? Insert it, switch on the ignition and go back to step 7.
11. Confirm with `OK` when all keys are done.
12. Switch off the Tech2 and disconnect it.

## Checking the result

Test every key separately:

1.  Lock and unlock the car with the remote.
2.  Open the driver's door with the metal blade.
3.  Start the engine.

## It doesn't work

| Problem | What to check |
| --- | --- |
| The seat belt light doesn't flash | Replace the battery of that key and start again |
| The remote works, but the engine doesn't start | The transponder is missing or doesn't work. It is a small separate part in the key. |
| An old key no longer works | It wasn't present during programming. Repeat the procedure with all keys. |
| The SID shows `Key not accepted` for every key | The TWICE may be faulty, see [Replacing TWICE](/content/technical_procedures/saab/security/replacing_twice.html) |
