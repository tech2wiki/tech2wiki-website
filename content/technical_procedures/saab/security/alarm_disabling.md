---
sort: 550
---
# Alarm disabling

Does the alarm go off for no reason, or does the SID show `Service Theft Alarm`? Then you can switch off the alarm temporarily. The car then behaves as if no alarm is installed.

This doesn't solve the cause. Have the alarm repaired as soon as possible and switch it on again. Read [Before you start](/content/technical_procedures/#before-you-start) first.

## Before you switch it off

*   __Look for the cause first.__ The batteries in the alarm siren are often empty. The siren is then faulty, and the rest of the alarm usually still works.
*   __Read the trouble codes__ in the `TWICE`. They often show which part it is.
*   __Think of your insurance.__ An alarm can be a condition of your policy. Ask your insurer if you aren't sure.

The immobiliser is a separate function. With this procedure you only switch off the alarm.

## Requirements

*   SAAB 9-5 (9600), model year 1998 to 2010, or SAAB 9-3 (9400), model year 1998 to 2002, or the convertible of 2003
*   Tech2. For a 9-5 of model year 2006 or newer you also need a [CANdi module](/content/tech2/tech2_using/connecting_to_vehicle.html#candi).
*   A card with [SAAB software](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_saab.html), for example version 148.000

## Procedure

1.  Connect the Tech2 to the car and switch on the ignition.
2.  Select `F0`: Diagnostics.
3.  Select the model year.
4.  Select `Saab 9-5` or `Saab 9-3`.
5.  Select `F3`: Body.
6.  Select `TWICE` (Theft Warning ICE).
7.  Select `F3`: Adjustment.
8.  Select `Anti Theft Installation`.
9.  Write down the current setting. You need it to switch the alarm on again.
10. Press `Change/Scroll` until `Without Alarm` is shown.
11. Press `OK` to switch off the alarm.

## Checking the result

1.  Clear the trouble codes and switch the ignition off and on.
2.  The message in the SID must stay away.
3.  Lock the car with the key. The central locking must still work normally.

## Switching the alarm on again

Follow the same steps after the repair and choose the setting you wrote down. Lock the car and test whether the alarm works.
