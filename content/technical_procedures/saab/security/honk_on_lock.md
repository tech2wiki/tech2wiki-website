---
sort: 500
---
# Honk on lock

The car can sound the horn briefly when it is locked with the deadlock. You then know for sure that the car is locked and that the alarm is on. You also choose how long the horn sounds.

Read [Before you start](/content/technical_procedures/#before-you-start) first.

## When do you hear it?

| You press the lock button | What happens |
| --- | --- |
| Once | The car is locked. The doors can still be opened from the inside. |
| Twice | The car is in TSL (Theft Security Lock) and sounds the horn. The doors can't be opened from the inside either. |

__Never use TSL when there is a person or an animal in the car.__ They can't get out.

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
8.  Select `Central Locking`.
9.  Select `Sound Indication At TSL`.
10. Write down the current value.
11. Choose the time with the buttons. It changes in steps of 5 milliseconds.
12. Press `OK` to confirm the value.

Start with a small value. With a very short time you hardly hear the horn, and with a longer time it sounds louder.

## Checking the result

1.  Get out, take the key with you and close all doors.
2.  Press the lock button twice.
3.  Is it too soft or too loud? Repeat the steps with another value.

Think of your neighbours, especially in the evening. In some countries you may only use the horn in case of danger.

## Undoing the change

Follow the same steps and enter the value you wrote down.
