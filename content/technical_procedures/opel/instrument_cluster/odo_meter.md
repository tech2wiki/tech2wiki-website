---
sort: 100
---
# Odo-meter

The mileage of an Opel or Vauxhall is stored in more than one control module. With the Tech2 you can compare the values. This is useful when you buy a used car.

## Requirements

*   Tech2 with a [CANdi module](/content/tech2/tech2_using/connecting_to_vehicle.html#candi)
*   A card with [Opel / Vauxhall software](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_opel_vauxhall.html)

## Procedure

1.  Select `F0`: Diagnostics.
2.  Select the year and the model.
3.  Select `F1`: Engine.
4.  Choose the engine from the list. You can find the engine code in the registration papers or on the engine.
5.  Turn the ignition on and confirm the message about trouble codes.
6.  Select `F5`: Additional Functions.
7.  Select `F3`: Check Odometer value.

The Tech2 looks up the value in the instrument panel (IPC) and in the engine control unit (ECU), and shows both.

## What do the values tell you?

| Result | Possible explanation |
| --- | --- |
| Both values are about the same | No sign of a change |
| The values differ a lot | The instrument panel or ECU was replaced, or the mileage was changed |

A difference is therefore not proof of fraud. Ask the seller for invoices, and compare the value with the service book and inspection reports. Two equal values aren't proof either, because both can be changed.
