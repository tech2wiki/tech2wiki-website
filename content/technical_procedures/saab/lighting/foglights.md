---
sort: 100
---
# Foglights

Does your 9-3 Sport have no fog lights at the front? You can add them. After you have installed the lights and the switch, you switch on the function with the Tech2.

Read [Before you start](/content/technical_procedures/#before-you-start) first.

## Requirements

*   SAAB 9-3 Sport (9440), model year 2003 or newer
*   SAAB fog light kit, original part number 12787092 or 32026003
*   A light switch with a button for the front fog lights, if your car doesn't have one yet
*   Tech2 with a [CANdi module](/content/tech2/tech2_using/connecting_to_vehicle.html#candi)
*   A card with [SAAB software](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_saab.html), for example version 148.000
*   [Security access](/content/technical_procedures/saab/security_access.html), which you get with TIS2000 or GlobalTIS

## Preparation

1.  Check which kit belongs to your car. The installation instructions for model year 2003 to 2007 differ from those for 2008 and newer.
2.  Check the light switch. Cars with xenon headlights have a different one than cars with halogen headlights.
3.  Install the lights, the wiring and the switch, following the instructions in the kit.

## Activating with the Tech2

1.  Connect the Tech2 to the car and switch on the ignition.
2.  Select `F0`: Diagnostics.
3.  Select the model year.
4.  Select `Saab 9-3 Sport (9440)`.
5.  Select `F4`: All.
6.  Select `F7`: Add/Remove.
7.  Select `F3`: Accessories.
8.  Select `Fog Lights`.
9.  Select `Add`. The Tech2 may ask for security access here.
10. Go back to the main menu with `EXIT` and switch off the Tech2.
11. Switch the ignition off and on.

## Checking the result

1.  Switch on the headlights and then the front fog lights.
2.  Check both lights and the indicator on the dashboard.
3.  Park in front of a wall in the dark and check that both lights are equally high. Fog lights that are set too high dazzle others.

## It doesn't work

| Problem | What to check |
| --- | --- |
| The lights stay off | Switch the ignition off and on. Then check the bulbs, the connectors and whether the accessory has been added. |
| Only one light works | The bulb and connector on that side |
| The button does nothing | Whether the switch is the right one for halogen or xenon |
| The Tech2 asks for security access | Get it first, see [Security access](/content/technical_procedures/saab/security_access.html). If you already had it, it may have expired. |
| The Tech2 can't communicate with the car | Is the CANdi module connected, and is the ignition on? See [No communication with the car](/content/tech2/tech2_using/connecting_to_vehicle.html#no-communication-with-the-car). |

## Good to know

*   In most countries you may only use front fog lights when visibility is poor.
*   With the [DRL settings](/content/technical_procedures/saab/lighting/drl.html) you choose with which position of the light switch the fog lights work.
