---
sort: 330
---
# AHL (Automatic Headlamp Leveling)

Xenon headlights adjust their height by themselves, so that they don't dazzle others when the car is loaded. The system uses load angle sensors at the front and rear of the car. After replacing a sensor, you have to tell the system again what the normal position is. This is called calibrating.

Read [Before you start](/content/technical_procedures/#before-you-start) first.

## When do you need this?

*   After replacing the front or rear load angle sensor
*   If the headlights are clearly too high or too low after work on the suspension

## Requirements

*   SAAB 9-5 (9600) with xenon headlights
*   Tech2. For model year 2006 or newer you also need a [CANdi module](/content/tech2/tech2_using/connecting_to_vehicle.html#candi).
*   A card with [SAAB software](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_saab.html), for example version 148.000

## Preparation

The calibration is only correct if the car is in its normal position:

1.  Park the car on a flat and level surface.
2.  Remove all luggage. Nobody may sit in the car during the calibration.
3.  Check the tyre pressure.
4.  Set the wheels and steering wheel straight ahead.
5.  Release the handbrake. Use wheel chocks so that the car can't roll away.
6.  Push the car up and down a few times at the front and rear, so that the suspension settles.
7.  Switch on the ignition and the headlights.
8.  Make sure that the battery voltage is higher than 10.5 volts. Connect a charger if you aren't sure.

## Procedure

There is a control module for the left and one for the right. You calibrate them one after the other.

1.  Connect the Tech2 to the car.
2.  Select `F0`: Diagnostics.
3.  Select the model year.
4.  Select `Saab 9-5`.
5.  Select `F3`: Body.
6.  Select `AHL (Xenon)`.
7.  Select `F2`: Programming.
8.  Select `2. AHL Left`.
9.  Select `Calibration`.
10. Read the conditions on the screen: the car is on level ground and has no load. Press `YES`.
11. Press `YES` when the Tech2 asks `Are you sure?`
12. Wait until the Tech2 reports that the calibration was successful, and go back to the programming menu.
13. Select `3. AHL Right` and repeat steps 9 to 12.

Don't lean on the car and don't open the doors while the Tech2 is calibrating.

## Checking the result

1.  Switch the headlights off and on. They move briefly.
2.  Park in front of a wall in the dark. Both beams must be equally high.
3.  Have the headlights checked with a headlight tester, for example at a garage. The calibration doesn't replace the normal adjustment.

## It doesn't work

| Problem | What to check |
| --- | --- |
| The calibration fails | Go through the preparation again, especially the battery voltage and the handbrake |
| Only one side fails | The control module, the connector and the motor of that headlight |
| The warning stays on | Read the trouble codes. A sensor or its linkage can be broken or fitted incorrectly. |
