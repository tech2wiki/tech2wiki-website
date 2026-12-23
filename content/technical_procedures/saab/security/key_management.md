---
sort: 520
---
# Key management

Do you only have one key for your 9-3 Sport? Then have a second one made in good time. If you lose your last key, the CIM (the module at the steering wheel) and the locks have to be replaced.

For the first 9-3, see [Adding a key](/content/technical_procedures/saab/security/adding_a_key.html). Read [Before you start](/content/technical_procedures/#before-you-start) first.

## Requirements

*   SAAB 9-3 Sport (9440), model year 2003 or newer
*   At least one key that works
*   A new or cleared key. A key that has been programmed to another car can't be used.
*   All other keys that you want to use. They must be present as well.
*   Tech2 with a [CANdi module](/content/tech2/tech2_using/connecting_to_vehicle.html#candi)
*   A card with [SAAB software](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_saab.html), for example version 148.000
*   [Security access](/content/technical_procedures/saab/security_access.html), which you get with TIS2000 or GlobalTIS

## Before you start

*   Ask the seller explicitly whether the key is new or cleared. This is the most common reason why it doesn't work.
*   Have the metal emergency key cut for your car, so that you can still open the door with an empty battery.
*   Put a new battery in the key.
*   Put the keys next to each other and decide on the order. The key that already works comes first.

## Procedure

Get security access first, so that you can work without interruption.

1.  Connect the Tech2 to the car and switch on the ignition.
2.  Select `F0`: Diagnostics.
3.  Select the model year.
4.  Select `Saab 9-3 Sport (9440)`.
5.  Select `F4`: All.
6.  Select `F7`: Add/Remove.
7.  Select `F2`: Add Keys.
8.  Read the message about security access and the keys, and press `ENTER`.

From here you follow the instructions of the Tech2:

1.  Turn the key to `LOCK` and take it out.
2.  Insert the key that already works, and press `OK`.
3.  The Tech2 asks if you want to program another key. Press `YES`.
4.  Take out the key, insert the new key and press `OK`.
5.  Do you have more keys? Press `YES` again and repeat the previous step. Also do this for old keys that you want to keep.
6.  Press `NO` when all keys are done.
7.  Take out the key and insert it again when the Tech2 asks for it.
8.  Turn the key to `ON`. The Tech2 now clears the trouble codes.
9.  Turn the key to `LOCK` when the Tech2 asks for it.

Don't disconnect the Tech2 before it reports that the procedure is finished.

## Checking the result

Test every key separately: lock and unlock the car, and start the engine.

## It doesn't work

| Problem | What to check |
| --- | --- |
| The Tech2 asks for security access | Get it first, see [Security access](/content/technical_procedures/saab/security_access.html). If you already had it, it may have expired. |
| The new key isn't accepted | It is probably still programmed to another car. You then need another key. |
| An old key no longer works | It wasn't programmed again. Repeat the procedure with all keys. |
| The key starts the car, but the remote doesn't work | Check the battery of the key |
| The Tech2 can't communicate with the car | Is the CANdi module connected, and is the ignition on? See [No communication with the car](/content/tech2/tech2_using/connecting_to_vehicle.html#no-communication-with-the-car). |
