---
sort: 100
---
# AUX adapter

With an AUX input you can play music from a phone or music player through the radio. You can add this to a SAAB 9-3 Sport of model year 2003 to 2006. After you have installed the adapter, you switch on the function with the Tech2.

Read [Before you start](/content/technical_procedures/#before-you-start) first.

## Requirements

*   SAAB 9-3 Sport (9440), model year 2003 to 2006, with an ICM1, ICM2 or ICM3 radio unit
*   SAAB AUX adapter kit, original part number 32000102
*   Tech2 with a [CANdi module](/content/tech2/tech2_using/connecting_to_vehicle.html#candi)
*   A card with [SAAB software](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_saab.html), for example version 148.000
*   [Security access](/content/technical_procedures/saab/security_access.html), which you get with TIS2000 or GlobalTIS

## Preparation

Install the adapter first, following the instructions in the kit. You can then test it straight away. The other order is possible too.

## Activating with the Tech2

1.  Connect the Tech2 to the car and switch on the ignition.
2.  Select `F0`: Diagnostics.
3.  Select the model year.
4.  Select `Saab 9-3 Sport (9440)`.
5.  Select `F4`: All.
6.  Select `F7`: Add/Remove.
7.  Select `F3`: Accessories.
8.  Select `AUX-Input`.
9.  Select `Add`. The Tech2 may ask for security access here.
10. Go back to the main menu with `EXIT` and switch off the Tech2.
11. Switch the ignition off and on.

## Checking the result

1.  Connect a phone or music player to the AUX input, start the music and turn up the volume of the player.
2.  Switch on the radio.
3.  Choose AUX with the `SRC` button on the steering wheel, or press the CD/Disc button of the radio twice.

## It doesn't work

| Problem | What to check |
| --- | --- |
| AUX isn't in the list of sources | Switch the ignition off and on. Then check with the Tech2 whether the accessory has been added. |
| You choose AUX, but hear nothing | The volume of the player, the plug, and whether the adapter is connected properly |
| You hear a hum or buzz | Disconnect the charger of the phone. If the noise stops, it comes from the charger. |
| The Tech2 asks for security access | Get it first, see [Security access](/content/technical_procedures/saab/security_access.html). If you already had it, it may have expired. |
| The Tech2 can't communicate with the car | Is the CANdi module connected, and is the ignition on? See [No communication with the car](/content/tech2/tech2_using/connecting_to_vehicle.html#no-communication-with-the-car). |

## Removing it

Follow the same steps and select `Remove` instead of `Add`, before you take out the adapter.
