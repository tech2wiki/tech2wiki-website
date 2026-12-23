---
sort: 100
---
# Creating a loopback plug

You can make a loopback plug from an old network cable. You don't need the original GM part.

## What you need

*   A network cable with an RJ45 plug that you can cut. All eight wires must be connected.
*   A wire stripper and a sharp knife
*   Solder and heat-shrink tubing, or small wire connectors
*   A multimeter to check the result

## Connections

| Pin | Connect to pin |
| --- | --- |
| 1 | 3 |
| 2 | 7 |
| 4 | 5 |
| 6 | 8 |

[![RJ45 loopback plug with its pin pairs](../../tech2_rs232loopbackplug_01_thumb.jpg)](../../tech2_rs232loopbackplug_01.jpg)

You can number the pins from either side. The pairs stay the same: 1-3 becomes 8-6, 2-7 becomes 7-2 and 4-5 becomes 5-4.

## Making the plug

1.  Cut the cable about 8 cm (3 inches) from the plug.
2.  Remove the outer sleeve from the loose end.
3.  Number the wires 1 to 8 in the order in which they enter the plug. Don't go by the colours in the cable, because the twisted pairs aren't the pairs you need here.
4.  Strip the ends of the wires.
5.  Connect the wires in the pairs from the table.
6.  Insulate each connection, so that the pairs can't touch each other.

## Checking the plug

Measure the contacts of the plug with the multimeter on the continuity setting:

*   There must be a connection within each pair.
*   There must be no connection between different pairs.

Mark the plug clearly as a loopback plug and never plug it into a network port. Then [test the Tech2 with it](/content/tech2/tech2_using/connecting_to_techline/rs232_loopback_plug/testing_loopback_plug.html).
