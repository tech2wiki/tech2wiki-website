---
sort: 100
---
# Adding parking assistance (SPA)

SPA stands for SAAB Parking Assistance: sensors in the rear bumper that warn you with tones when you reverse. You can add this to a SAAB 9-3 Sport. After the installation you switch on the function with the Tech2.

Read [Before you start](/content/technical_procedures/#before-you-start) first.

## Requirements

*   SAAB 9-3 Sport (9440), model year 2003 or newer
*   SAAB Parking Assistance kit. The SAAB instructions mention part numbers 32025902, 32025903, 32025904 and 32026045. Check which one belongs to your car.
*   For model year 2008 you also need separate sensors, holders and a tool to make the holes in the bumper
*   Tech2 with a [CANdi module](/content/tech2/tech2_using/connecting_to_vehicle.html#candi)
*   A card with [SAAB software](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_saab.html), for example version 148.000
*   [Security access](/content/technical_procedures/saab/security_access.html), which you get with TIS2000 or GlobalTIS

## Preparation

Follow the [installation instructions of SAAB (PDF)](32026045gb.pdf). They contain a separate chapter for each body style:

| Body style | Pages |
| --- | --- |
| Sedan (4D) | 2 to 13 |
| SportCombi (5D) | 14 to 30 |
| Convertible (CV) | 31 to 42 |

This is a big job, because the rear bumper has to be removed. Keep these points in mind:

*   Up to model year 2007, the sensors go into a new decor strip. For 2008 you make holes in the bumper itself. That can't be undone.
*   Make sure that the wiring isn't pinched anywhere. SAAB warns that this can cause a short circuit and fire.
*   Some cars have optical fibres in the boot. Never look directly into them, because the light can damage your eyes.

## Activating with the Tech2

1.  Connect the Tech2 to the car and switch on the ignition.
2.  Select `F0`: Diagnostics.
3.  Select the model year.
4.  Select `Saab 9-3 Sport (9440)`.
5.  Select `F4`: All.
6.  Select `F7`: Add/Remove.
7.  Select `F3`: Accessories.
8.  Select `SPA`.
9.  Select `Add`. The Tech2 may ask for security access here.
10. Go back to the main menu with `EXIT` and switch off the Tech2.
11. Switch the ignition off and on.

## Checking the result

Do this test with someone next to the car:

1.  Turn the key to `ON`, without starting the engine. Put on the handbrake.
2.  Engage reverse gear.
3.  Let the other person walk slowly towards the rear bumper.

According to SAAB, you must hear this:

| Distance | Signal |
| --- | --- |
| 1.8 to 1.3 m | 2 tones per second |
| 1.3 to 0.9 m | 3 tones per second |
| 0.9 to 0.3 m | 5 to 12 tones per second |
| Less than 0.3 m | One continuous tone |

Repeat this behind each of the four sensors.

## It doesn't work

| Problem | What to check |
| --- | --- |
| No sound at all | Switch the ignition off and on. Then check the connector of the SPA module and whether the accessory has been added. |
| A tone while there is nothing behind the car | Clean the sensors. Check that they are straight and that nothing sticks out, such as a tow bar or bicycle carrier. |
| One spot isn't detected | The sensor and connector at that place |
| The Tech2 asks for security access | Get it first, see [Security access](/content/technical_procedures/saab/security_access.html). If you already had it, it may have expired. |
| The Tech2 can't communicate with the car | Is the CANdi module connected, and is the ignition on? See [No communication with the car](/content/tech2/tech2_using/connecting_to_vehicle.html#no-communication-with-the-car). |

## Good to know

The system is only an aid. It can miss low, thin or soft objects, so always look behind you yourself.
