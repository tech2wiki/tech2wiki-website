---
sort: 320
---
# DRL (Daytime Running Lights)

On many 9-3 Sport cars the headlights are always on, whatever the position of the light switch. With the Tech2 you can choose when the lights come on.

You can't find this under the common adjustments, as on some other models. You have to add two control modules to the car again, and choose the setting while doing so:

| Module | For |
| --- | --- |
| UEC, Underhood Electrical Center | The lights at the front |
| REC, Rear Electrical Center | The lights at the rear |

Read [Before you start](/content/technical_procedures/#before-you-start) first.

## Requirements

*   SAAB 9-3 Sport (9440), model year 2003 or newer
*   Tech2 with a [CANdi module](/content/tech2/tech2_using/connecting_to_vehicle.html#candi)
*   A card with [SAAB software](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_saab.html), for example version 148.000
*   [Security access](/content/technical_procedures/saab/security_access.html), which you get with TIS2000 or GlobalTIS

## Before you start

*   __Check the rules.__ In some countries daytime running lights are compulsory. Switching them off can then lead to a fine or a problem at the inspection.
*   __Know the equipment of your car.__ The Tech2 also asks about other things while adding the modules, for example the type of headlights. A wrong answer can switch off something else.
*   __Connect a battery charger.__ Don't stop halfway, because the module is then not set up properly.

## The settings

The Tech2 uses the positions of the light switch:

| Option | When the lights are on |
| --- | --- |
| `ROW POS 0` | Always, so in every position of the switch |
| `ROW POS 2` | Only when you turn the switch to the headlights |

## Step 1: the front lights (UEC)

1.  Connect the Tech2 to the car and switch on the ignition.
2.  Select `F0`: Diagnostics.
3.  Select the model year.
4.  Select `Saab 9-3 Sport (9440)`.
5.  Select `F4`: All.
6.  Select `F7`: Add/Remove.
7.  Select `F1`: Control Modules.
8.  Select `UEC` and then `Add`.
9.  Follow the instructions on the screen. Write down each choice you make.
10. At the headlights, choose `ROW POS 2` for lights that you switch on yourself, or `ROW POS 0` for lights that are always on.

## Step 2: the rear lights (REC)

1.  Go back to the list of control modules.
2.  Select `REC` and then `Add`.
3.  Follow the instructions and choose the same setting as for the front.

Don't skip this step. Otherwise the front and rear lights come on at different times.

## Step 3: the fog lights (optional)

1.  Go back to the Diagnostics menu.
2.  Select `F3`: Body.
3.  Select `Exterior Lighting and Horn`.
4.  Select `Fog Lights Front`.
5.  Choose one of the three settings. With `ROW POS 1` & `ROW POS 2` you can use the fog lights together with the headlights, also when the high beam is on.
6.  Repeat this for `Fog Lights Rear`.

## Checking the result

1.  Switch the ignition off and on.
2.  Go through all positions of the light switch.
3.  Walk around the car in each position and check the front, the rear and the number plate light.
4.  Also check the high beam, indicators, brake lights and reversing light.
5.  Read the trouble codes.

From now on you have to switch on the lights yourself if you chose `ROW POS 2`. Remember this in rain and in tunnels.

## Undoing the change

Repeat steps 1 and 2 with `ROW POS 0`.

## It doesn't work

| Problem | What to check |
| --- | --- |
| The Tech2 asks for security access | Get it first, see [Security access](/content/technical_procedures/saab/security_access.html). If you already had it, it may have expired. |
| Something else no longer works | Add the module again and check your answers about the equipment |
| Front and rear differ | Repeat step 2 for the REC |
| The Tech2 can't communicate with the car | Is the CANdi module connected, and is the ignition on? See [No communication with the car](/content/tech2/tech2_using/connecting_to_vehicle.html#no-communication-with-the-car). |
