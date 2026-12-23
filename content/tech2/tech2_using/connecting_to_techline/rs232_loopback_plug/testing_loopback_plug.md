---
sort: 200
---
# Testing the RS232 loopback plug

With the loopback plug you can test the serial port of the Tech2 and the serial port of the computer. If both work, only the cable is left.

## Testing the Tech2

The plug goes into the RS-232 port on the left side of the Tech2. This is the port closest to the keypad. The port next to it looks the same, but is the RS-485 port, which the Tech2 doesn't use.

Remove the CANdi module first, if there is one on the cable.

The path to the test depends on the software version. The Tech2 needs a [power source](/content/tech2/tech2_kit/tech2_power_supplies_and_cables.html), but doesn't have to be connected to a car.

### SAAB 148.000

With the [SAAB 148.000 .bin file](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_saab.html):

1.  Insert the loopback plug into the RS-232 port.
2.  Press `PWR` to switch on the Tech2.
3.  Press `ENTER` on the title screen.
4.  `F2`: Tool Options
5.  `F0`: Tech2 Self Test
6.  Press `EXIT` on the notification screen.
7.  `F3`: Selectable Main PCB
8.  `F2`: RS-232 LoopBack

### SAAB 44.000

With the [SAAB 44.000 .bin file](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_saab.html):

1.  Insert the loopback plug into the RS-232 port.
2.  Press `PWR` to switch on the Tech2.
3.  Press `ENTER` on the title screen.
4.  `F2`: Tools Options
5.  `F3`: Field Services Diagnostics
6.  `F3`: Selectable Main PCB
7.  `F2`: RS-232 LoopBack

### GM

With GM software that has these menus:

1.  Insert the loopback plug into the RS-232 port.
2.  Press `PWR` to switch on the Tech2.
3.  Press `ENTER` on the title screen.
4.  `F4`: Tool Options (`F3` in some versions)
5.  `F3`: Self Test
6.  Press `EXIT` on the notification screen.
7.  `F3`: Selectable Main PCB
8.  `F2`: RS-232 LoopBack

The [RS232 self test](/content/tech2/tech2_hardware_issues/selftest_rs232.html) shows these steps with photos.

With other software, look for the self test under `Tool Options`.

### Results

| Message | Meaning |
| --- | --- |
| `RS-232 Test: Passed` | The serial port of the Tech2 works |
| `LoopBack Not Connected` | The Tech2 doesn't receive what it sends |
| `ADDRESS ERROR - PROCESSOR HALT` | The test stopped with an error |

Does the test fail? First check the plug with a multimeter and make sure that it is in the right port. Try another loopback plug if you have one.

If it still fails, the RS-232 chip of the Tech2 is probably faulty. This is a MAX202 or MAX232 in an SOIC housing, marked U202 on the main circuit board. It can be replaced, but you need experience with soldering small parts.

## Testing the computer

This tests the serial port of the computer, the USB-to-serial adapter and the DB9 adapter of the Tech2 together.

1.  Plug the DB9 adapter into the serial port or the USB-to-serial adapter.
2.  Plug the loopback plug into the DB9 adapter.
3.  Open a terminal program, for example [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) or RealTerm.
4.  Choose a serial connection, the right COM port and a speed of 115200. Switch off flow control.
5.  Type a few letters.

The letters appear on the screen if everything works. Remove the plug and type again. Now nothing should appear. If you still see the letters, the program shows them itself. Switch off local echo and repeat the test.

Nothing appears with the plug? Check the COM port and the driver of the USB-to-serial adapter. Close the terminal program when you are done, because the Techline software can't use the port otherwise.

## Testing the Tech2 and the VCI module together

With both loopback adapters you can test the serial port, the DLC cable and the VCI module in one go.

1.  Insert the RS-232 loopback plug (3000112) into the RS-232 port on the left side.
2.  Attach the DLC cable (3000095) to the bottom of the Tech2.
3.  Attach the DLC loopback adapter (3000109) to the other end of the cable.
4.  Remove the CANdi module, if there is one on the cable.
5.  Connect a 12 volt power source and switch on the Tech2.
6.  Press `ENTER` on the title screen.
7.  Choose `Tool Options` and then `Tech2 Self Test`.
8.  Read the screen and press `EXIT`.
9.  Choose `Automated Main and VCI`.
10. Read the results.

The list also has a test of the RS-485 port, which needs a loopback plug of its own. You can ignore that result, because the Tech2 doesn't use this port.

If a VCI test fails, repeat it with the DLC loopback adapter directly on the Tech2, without the cable. If it passes now, the cable is the problem.

Remove both adapters when you are done, and switch the Tech2 off and on.
