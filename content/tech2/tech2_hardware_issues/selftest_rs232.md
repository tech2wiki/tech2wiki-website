---
sort: 300
---
# RS232 self test

This test checks the serial port, which connects the Tech2 to the computer. Do this if the computer doesn't find the Tech2, or if writing a memory card fails.

You need the [RS-232 loopback plug](/content/tech2/tech2_using/connecting_to_techline/rs232_loopback_plug/) (3000112). You can also [make one yourself](/content/tech2/tech2_using/connecting_to_techline/rs232_loopback_plug/creating_loopback_plug.html).

## Running the test

Insert the loopback plug into the RS-232 port. This is the port on the left side, closest to the keypad.

1.  Switch on the Tech2 and press `ENTER` on the title screen.
2.  `F4`: Tool Options (`F3` in some versions)
3.  `F3`: Self Test
4.  Read the instructions on the screen and press `EXIT`.
5.  `F3`: Selectable Main PCB
6.  `F2`: RS-232 LoopBack

The Tech2 shows `RS-232 Test: Passed` if the port works.

## The test fails

1.  Check that the plug is in the right port.
2.  Measure the plug with a multimeter, or try another one.
3.  Switch the Tech2 off and on, and repeat the test.

If it still fails, the RS-232 chip of the Tech2 is probably faulty.

## The test passes, but there is still no connection

Then the problem is in the cable, the adapter or the computer. See [Testing the RS232 loopback plug](/content/tech2/tech2_using/connecting_to_techline/rs232_loopback_plug/testing_loopback_plug.html#testing-the-computer) for the next step. That page also has the menu steps for SAAB software.

Sources: [GM Tech2 user guide](/content/media_archive/pdf/gm_tech2_user_guide.pdf) and [photo instructions (PDF)](odb2_gm_tech2_rs232_self_test.pdf) by UOBD2
