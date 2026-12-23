---
sort: 210
---
# Speedometer

The car calculates its speed from the number of turns of the wheels. With other tyres, this is no longer correct. With the Tech2 you can enter the size of your tyres in the MIU (Main Instrument Unit), so that the speedometer is accurate again.

Read [Before you start](/content/technical_procedures/#before-you-start) first.

## Requirements

*   SAAB 9-3 (9400), model year 1998 to 2002, or the convertible of 2003, or SAAB 9-5 (9600), model year 1998 to 2010
*   Tech2. For a 9-5 of model year 2006 or newer you also need a [CANdi module](/content/tech2/tech2_using/connecting_to_vehicle.html#candi).
*   A card with [SAAB software](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_saab.html), for example version 148.000
*   The size of your tyres, for example 215/55 R16. You can find it on the side of the tyre.

## Which value do you enter?

The Tech2 has a list of common tyre sizes. If yours is in it, you don't have to calculate anything.

Otherwise you enter the dynamic circumference: the distance the car travels in one turn of the wheel. The best way is to measure it:

1.  Check the tyre pressure.
2.  Put a chalk mark on the tyre and on the ground, exactly below each other.
3.  Let someone sit in the driver's seat, and roll the car straight ahead for exactly five turns of the wheel.
4.  Measure the distance and divide it by five.

You can also calculate an approximate value: (rim in inches x 25.4 + 2 x width x height / 100) x 3.14. In reality the value is a little smaller, because the tyre is pressed in by the weight of the car.

| Tyre | Calculated circumference |
| --- | --- |
| 195/65 R15 | 1993 mm |
| 205/55 R16 | 1985 mm |
| 215/55 R16 | 2020 mm |
| 225/45 R17 | 1993 mm |
| 235/45 R17 | 2021 mm |
| 225/45 R18 | 2073 mm |

## Procedure

1.  Connect the Tech2 to the car and switch on the ignition.
2.  Select `F0`: Diagnostics.
3.  Select the model year.
4.  Select `Saab 9-3` or `Saab 9-5`.
5.  Select `F3`: Body.
6.  Select `MIU` (Main Instrument Unit).
7.  Select `Speedometer`.
8.  Write down the current value.
9.  Choose your tyre size from the list, or press `Manual` to enter the circumference yourself. Check which unit the Tech2 asks for.
10. Select `OK` to program the new value.

## Checking the result

Drive at a constant speed on a quiet road and let a passenger compare the speedometer with a navigation app.

The speedometer may show a little more than the real speed, but never less. If it shows less, you drive faster than you think. Check the value you entered in that case.

The odometer uses the same signal. After the change it counts the new kilometres correctly, but the total up to now stays the same.

## Good to know

*   Change the value again when you switch between summer and winter tyres of a different size.
*   Check whether the tyre size is allowed on your car. You can find the sizes in the owner's manual or on the sticker in the door opening.
